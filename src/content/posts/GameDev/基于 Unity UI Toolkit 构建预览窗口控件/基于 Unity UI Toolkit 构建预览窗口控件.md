---
title: 基于 Unity UI Toolkit 构建预览窗口控件
published: 2026-12-13
description: ''
image: ''
tags: [Unity]
category: 'Game Dev'
draft: false 
lang: ''
---
在 Unity Editor 工具开发中，有时需要在自定义编辑器窗口中展示 3D 对象。对于这类需求，最直接的方式是在当前 Scene 中创建 GameObject，然后通过 Scene View 观察和编辑。这种方式本身没有问题，也是 Unity 编辑器中最常见的 3D 内容编辑方式。不过，Scene View 主要面向场景编辑，当预览功能需要集成到某个具体工具的 UI 工作流中时，直接使用 Scene View 就不一定是最合适的选择。

例如，在地形生成工具中，我可能需要一边调整地形生成参数，一边观察生成结果。如果将预览对象直接放置在当前 Scene 中，虽然可以通过 Scene View 观察生成结果，但预览对象需要进入当前工作场景进行管理，而且预览区域与参数配置界面相互独立，无法形成统一的工具交互界面。

相比之下，将 3D 预览窗口直接集成到自定义 Editor UI 中，可以将预览区域与参数配置、操作按钮等 UI 元素组合在一起，同时通过独立的 Preview Scene 避免预览对象干扰当前工作场景。此外，预览相机、光照和渲染质量也可以独立控制，并且能够将整个预览功能封装成 VisualElement，在不同编辑器工具中复用。

基于这些需求，我决定使用 Unity UI Toolkit 构建一个通用的 3D 预览窗口控件。底层使用 Unity Editor 提供的 PreviewRenderUtility 实现独立预览场景及离屏渲染，并通过 UI Toolkit 完成预览图像显示和交互事件处理。最终实现的 Preview3DElement 支持以下功能：

- GameObject 的添加、移除和清空
- 鼠标右键拖动旋转、中键拖动平移、滚轮缩放
- 根据控件尺寸自动调整 RenderTexture 尺寸
- MSAA 抗锯齿

最终效果如下图所示：

![Preview3DElement 最终运行效果](/gifs/GameDev/Preview3DElement%20最终运行效果.gif)

本文将围绕该控件的实现过程，重点介绍 PreviewRenderUtility、预览窗口控件的封装、UI Toolkit 的交互与重绘机制，以及 RenderTexture 的 MSAA 配置与 GPU 资源管理。

- **项目仓库：**[EchoToolchain](https://github.com/Jerryym/EchoToolchain)
  > 📌 当前控件代码在仓库的dev分支

---

## PreviewRenderUtility：构建独立的预览渲染环境

### PreviewRenderUtility 是什么？

PreviewRenderUtility 是 Unity Editor 提供的预览渲染工具类，主要用于在编辑器环境中创建独立的预览场景，并完成场景内容的离屏渲染。与直接使用当前 Scene 中的 Camera 不同，PreviewRenderUtility 内部维护了独立的 Preview Scene，其中包含用于预览的 Camera、Light 等对象。预览对象可以被添加到这个独立场景中，而不需要直接进入当前打开的工作场景。

> PreviewRenderUtility 主要提供以下能力：
>
> - 创建和管理独立的 Preview Scene
> - 提供预览 Camera 和 Light
> - 向预览场景添加 GameObject
> - 将预览场景渲染到 RenderTexture
> - 管理预览渲染过程中的部分环境状态

因此我使用 PreviewRenderUtility 作为底层渲染工具，并在其上封装 PreviewRenderer 作为渲染器对外暴露相关渲染能力。

### 初始化预览环境

预览场景的初始化主要涉及 Camera 和 Light 两个方面：

- **Camera 初始化**
  PreviewRenderUtility 提供了用于预览的 Camera，可以通过其 camera 属性获取。本项目通过 PreviewCamera 对该 Camera 进行封装，统一管理相机位置、朝向及投影参数。主要设置初始参数有：相机位置、相机朝向、近平面、远平面、FOV、Clear Flags、背景色。
- **Light 初始化**
  除了 Camera，PreviewRenderUtility 还提供了默认的预览光源。从源码可以看到，其 lights 属性返回两个 Light 对象：

  ```csharp
  public Light[] lights => new Light[2] { Light0, Light1 };
  ```

  也就是说，PreviewRenderUtility 默认提供了两个独立的光源，而不是单一光源。因此，可以通过 lights 属性分别获取并配置这两个光源的朝向、颜色和光照强度等参数，以控制预览场景的整体光照效果。例如：

  ```csharp
  m_previewUtil = new PreviewRenderUtility();
  Light[] lights = m_previewUtil.lights;
  lights[0].intensity = 1.0f;
  lights[1].intensity = 0.5f;
  ```

  这里有一个值得注意的细节：lights 属性每次访问都会返回一个新的数组，但数组中的元素仍然是 PreviewRenderUtility 内部维护的 Light 对象引用。因此，修改数组中 Light 对象的属性，实际修改的是预览场景中的光源，而不是仅仅修改了数组本身。

### 预览对象管理

完成预览环境初始化后，接下来需要解决如何向预览场景添加对象。PreviewRenderUtility 提供了 `public void AddSingleGO(GameObject go)` 方法，用于将指定 GameObject 添加到预览场景。但对于一个通用预览控件而言，仅提供对象添加能力是不够的，还需要统一管理预览对象的生命周期。因此，PreviewRenderer 在此基础上维护了一个 GameObject 集合，并封装了添加、移除和清空接口：

```csharp
// 添加 GameObject
public void AddGameObject(GameObject go);
// 移除 GameObject
public void RemoveGameObject(GameObject go);
// 清空
public void Clear();
```

通过这层封装，可以统一管理当前预览场景中的对象，避免调用方直接操作 PreviewRenderUtility 内部的对象管理逻辑。

### PreviewRenderUtility 渲染流程

PreviewRenderUtility 的核心渲染流程由 `BeginPreview()`、`Render()` 和 `EndPreview()` 三个函数组成。其核心流程可以概括为：

```mermaid
flowchart TD
    A([开始渲染]) --> B["BeginPreview()"]
    B --> C["InitPreview()"]
    C --> D["初始化预览区域及 RenderTexture"]
    D --> E["Render()"]
    E --> F["Camera.Render()"]
    F --> G["EndPreview()"]
    G --> H["恢复渲染状态"]
    H --> I["返回 RenderTexture"]
    I --> J([结束])
```

其中涉及几个核心函数：

| 函数 | 主要职责 |
| --- | --- |
| `BeginPreview()` | 开始预览渲染，并初始化预览区域 |
| `InitPreview()` | 初始化预览区域及 RenderTexture |
| `Render()` | 执行预览渲染流程 |
| `Camera.Render()` | 实际执行相机渲染 |
| `EndPreview()` | 结束预览，恢复渲染状态并返回 RenderTexture |

对应的核心代码如下：

```csharp
m_previewUtil.BeginPreview(rect, GUIStyle.none);
m_previewUtil.Render(true, false);
Texture texture = m_previewUtil.EndPreview();
```

需要注意，`BeginPreview()` 和 `EndPreview()` 不仅负责标记渲染流程的开始和结束，还承担着渲染状态的管理，因此两者需要成对调用。

### 封装 PreviewRenderer

基于上述 API，可以将整个渲染流程封装成一个函数：

```csharp
/// <summary>
/// 渲染
/// </summary>
public Texture Render(Rect rect)
{
    m_previewUtil.BeginPreview(rect, GUIStyle.none);
    m_previewUtil.Render(true, false);
    return m_previewUtil.EndPreview();
}
```

这里 `Render()` 函数的两个参数分别表示：

- `allowScriptableRenderPipeline`：是否允许使用 Scriptable Render Pipeline（可编程渲染管线）
- `updatefov`：是否根据预览区域尺寸调整 Camera 的视野

由于本项目使用 URP，并通过 PreviewCamera 统一管理相机参数，因此将这两个参数分别设置为 true 和 false，即允许使用可编程渲染管线，同时禁用 PreviewRenderUtility 内部的自动 FOV 调整逻辑，避免渲染过程中额外修改相机的视野角度。

---

## 预览窗口控件封装

通过 PreviewRenderUtility 已经能够完成独立预览场景的构建及离屏渲染，但 PreviewRenderUtility 本身只是一个渲染工具类，并不是 UI Toolkit 中的可视化控件。为了将预览功能集成到不同的编辑器工具中，还需要在此基础上封装一个继承自 VisualElement 的控件，使其能够像 UI Toolkit 中的其他控件一样参与界面布局，同时具备预览对象管理、相机控制及渲染图像显示等能力。

### 控件的整体设计

从功能上来看，3D 预览窗口主要涉及三个方面：预览场景渲染、相机控制和 UI 交互。这三个部分具有不同的职责，因此，我分别封装了 PreviewRenderer、PreviewCamera 和 Preview3DElement 三个类，通过组合的方式构建完整的预览窗口控件。

- PreviewRenderer：封装 PreviewRenderUtility，负责预览对象管理、离屏渲染及渲染资源管理
- PreviewCamera：负责相机的控制，包括相机的位置、朝向和投影参数等
- Preview3DElement：继承 VisualElement，负责 UI 交互事件处理、渲染调度及预览图像显示，对外提供统一的控件接口

### PreviewCamera

PreviewCamera 并不会创建新的 Camera，而是通过 PreviewRenderer 获取 PreviewRenderUtility 内部的 Camera，并在此基础上实现相机控制功能。因此，PreviewRenderer 和 PreviewCamera 操作的是同一个 Camera 实例，前者负责使用 Camera 进行渲染，后者负责控制 Camera 的状态。在 PreviewCamera 中，我定义了以下参数：

```csharp
/// <summary>
/// 旋转中心
/// </summary>
private Vector3 m_pivot = Vector3.zero;
/// <summary>
/// 垂直旋转角度
/// </summary>
private float m_pitch;
/// <summary>
/// 旋转速度
/// </summary>
private const float RotationSpeed = 0.5f;
/// <summary>
/// 最小垂直旋转角度
/// </summary>
private const float MinPitch = -89f;
/// <summary>
/// 最大垂直旋转角度
/// </summary>
private const float MaxPitch = 89f;

/// <summary>
/// 缩放速度
/// </summary>
private const float ZoomSpeed = 0.03f;
/// <summary>
/// 最小缩放距离
/// </summary>
private const float MinZoom = 0.01f;
/// <summary>
/// 最大缩放距离
/// </summary>
private const float MaxZoom = 1000f;
```

同时定义了 **旋转（Rotate）、平移（Pan）和缩放（Zoom）** 三个基本的相机交互操作。这三个操作都是通过改变相机的位置、朝向或投影参数来改变用户观察预览场景的方式，而不需要修改预览对象自身的 Transform。并且 PreviewCamera 只负责相机控制算法，不直接处理鼠标事件，也不负责触发预览渲染。鼠标输入由 Preview3DElement 负责处理，并将相应的移动量传递给 PreviewCamera，在相机状态发生变化后重新渲染预览场景。

### 预览图像显示

PreviewRenderer 完成离屏渲染后，会返回一个 Texture。为了将离屏渲染结果集成到 UI Toolkit 中，我使用 Image 控件作为预览图像的显示载体。在设计上，Image 仅负责预览图像的显示，其显示区域与 Preview3DElement 保持一致，而预览区域内的交互事件则统一由 Preview3DElement 处理。

```csharp
m_previewImage = new Image();
m_previewImage.scaleMode = ScaleMode.StretchToFill;
m_previewImage.pickingMode = PickingMode.Ignore;
m_previewImage.style.position = Position.Absolute;
m_previewImage.style.left = 0;
m_previewImage.style.right = 0;
m_previewImage.style.top = 0;
m_previewImage.style.bottom = 0;
Add(m_previewImage);
```

由于 Preview3DElement 的尺寸由 UI Toolkit 布局系统决定，因此预览渲染区域也需要随控件尺寸的变化进行动态调整。通过监听**GeometryChangedEvent 事件**，可以感知控件布局的变化，获取最新的预览区域，并在尺寸发生有效变化时触发渲染调度，从而使离屏渲染区域与控件显示区域保持一致。

```csharp
// 注册事件
RegisterCallback<GeometryChangedEvent>(OnGeometryChanged);

private void OnGeometryChanged(GeometryChangedEvent evt)
{
    Debug.Log($"旧尺寸: {evt.oldRect}, 新尺寸: {evt.newRect}");

    m_previewRect = evt.newRect;
    if (m_previewRect.width <= 0 || m_previewRect.height <= 0)
        return;

    //尺寸相同时，不触发渲染
    if (evt.oldRect.width == m_previewRect.width && evt.oldRect.height == m_previewRect.height)
        return;

    ScheduleRender();
}
```

最后，在实际执行预览渲染时，由 Preview3DElement 将当前预览区域传递给 PreviewRenderer，并将返回的 Texture 交给 Image 进行显示。通过这种方式，预览图像的生成与显示相互分离，PreviewRenderer 无需关注具体的 UI 实现，而 Image 也无需参与预览场景的渲染过程。

```csharp
m_previewImage.image = m_renderer.Render(m_previewRect);
```

### 预览图像重绘

完成预览图像显示及相机控制功能后，在测试时我发现预览窗口在进行旋转、平移和缩放操作时，画面更新并不流畅，存在明显的卡顿现象。

![渲染交互卡顿](/gifs/GameDev/渲染交互卡顿.gif)

最初，我认为这是离屏渲染的性能问题，打印了相关日志：

![渲染交互卡顿日志](./res/渲染日志.png)

从测试结果来看，单次渲染执行耗时并不高，因此我进一步将排查方向转向 UI Toolkit 的重绘机制。发现 UI Toolkit 采用了**保留模式（Retained Mode）**，会维护可视化元素树及其相关状态，并根据元素的变化更新界面。在预览渲染过程中，PreviewRenderUtility 可以复用已有的 RenderTexture，将新的渲染结果写入同一个纹理对象。此时，虽然纹理中的图像内容已经发生变化，但 Image 持有的 Texture 引用并没有发生变化，仅通过重新设置 Image 的 image 属性，并不能保证触发预期的重绘。因此，我通过 `MarkDirtyRepaint()` 主动将 Image 标记为需要重绘，使 UI Toolkit 在后续的界面更新过程中重新绘制该元素。

```csharp
m_previewImage.image = m_renderer.Render(m_previewRect);
m_previewImage.MarkDirtyRepaint();
```

`MarkDirtyRepaint()` 并不会立即执行重绘，而是向 UI Toolkit 提交重绘请求。这与 Qt 中 `QWidget::update()` 的设计思路类似，即由控件主动请求更新，再由 UI 框架负责实际的绘制过程。在加入 `MarkDirtyRepaint()` 后，预览窗口的相机交互就变得流畅很多。

![渲染交互](/gifs/GameDev/渲染交互.gif)

因此，整个预览图像的生成及显示流程如下：

```mermaid
flowchart TD
    A["Preview3DElement"] --> B["PreviewRenderer.Render()"]
    B --> C["PreviewRenderUtility"]
    C --> D["RenderTexture"]
    D --> E["Image.image"]
    E --> F["Image.MarkDirtyRepaint()"]
    F --> G["UI Toolkit 重绘"]
```

### 资源生命周期管理

由于 Preview3DElement 不仅包含 UI 元素，还持有 PreviewRenderer、PreviewCamera 等对象，其中 PreviewRenderer 底层还维护着 PreviewRenderUtility 创建的独立预览场景及相关渲染资源，因此需要对整个控件的资源生命周期进行统一管理。

通过让 Preview3DElement 和 PreviewRenderer 都实现 IDisposable 接口，由控件统一负责内部资源的释放。其中，PreviewRenderer 负责管理预览场景及渲染资源，并通过 PreviewRenderUtility 提供的 `Cleanup()` 方法完成底层资源清理；PreviewCamera 仅负责控制 PreviewRenderer 提供的 Camera，不单独拥有 Camera 资源，因此不需要重复释放。

```csharp
// Preview3DElement
public void Dispose()
{
    if (m_isDisposed)
        return;

    m_isDisposed = true;

    //停止渲染任务
    m_renderSchedule?.Pause();

    //注销事件
    UnregisterCallback<GeometryChangedEvent>(OnGeometryChanged);
    UnregisterCallback<MouseDownEvent>(OnMouseDown);
    UnregisterCallback<MouseMoveEvent>(OnMouseMove);
    UnregisterCallback<MouseUpEvent>(OnMouseUp);
    UnregisterCallback<MouseCaptureOutEvent>(OnMouseCaptureOut);
    UnregisterCallback<WheelEvent>(OnWheel);

    //解除纹理引用
    m_previewImage.image = null;
    //清空渲染器
    m_renderer.Dispose();
}

// PreviewRenderer
public void Dispose()
{
    if (m_isDisposed)
        return;

    m_isDisposed = true;
    //清空预览渲染工具
    m_previewUtil.Cleanup();
}
```

---

## UI 交互与渲染调度

完成预览窗口控件的封装后，需要进一步处理鼠标输入与预览渲染之间的关联。于是，我在 Preview3DElement 中注册了鼠标交互事件，以及通过 UI Toolkit 的 Schedule 机制统一管理渲染请求。

### 鼠标交互事件

预览窗口主要支持鼠标旋转、平移和缩放三种交互操作。其中，鼠标右键拖动用于旋转相机，中键拖动用于平移相机，滚轮用于缩放相机。

在实现上，通过 UI Toolkit 提供的 MouseEvent 和 WheelEvent 接收鼠标输入，并根据鼠标按键状态调用 PreviewCamera 中对应的操作接口。Preview3DElement 只负责识别输入类型和传递鼠标移动量，具体的相机控制逻辑由 PreviewCamera 实现，从而保持 UI 交互与相机算法之间的职责分离。

另外，在鼠标拖动过程中，需要保证即使鼠标移出预览窗口，控件仍然能够持续接收鼠标移动和释放事件。因此，在鼠标按下时通过 Mouse Capture 捕获鼠标输入，并在鼠标释放时解除捕获，避免拖动操作因鼠标离开控件区域而中断。

```csharp
/// <summary>
/// 鼠标按下事件
/// </summary>
private void OnMouseDown(MouseDownEvent evt)
{
    Debug.Log("OnMouseDown");
    //获取焦点
    Focus();

    if (evt.button != (int)MouseButton.MiddleMouse && evt.button != (int)MouseButton.RightMouse)
        return;

    MouseCaptureController.CaptureMouse(this);
    evt.StopPropagation();
}

/// <summary>
/// 鼠标移动事件
/// </summary>
private void OnMouseMove(MouseMoveEvent evt)
{
    Debug.Log("OnMouseMove");
    if (!MouseCaptureController.HasMouseCapture(this))
        return;

    int rightMask = 1 << (int)MouseButton.RightMouse;
    int middleMask = 1 << (int)MouseButton.MiddleMouse;
    if ((evt.pressedButtons & rightMask) != 0)//旋转
    {
        m_camera.Rotate(evt.mouseDelta);
        ScheduleRender();
    }
    else if ((evt.pressedButtons & middleMask) != 0)//平移
    {
        m_camera.Pan(evt.mouseDelta, m_previewRect.height);
        ScheduleRender();
    }
}

/// <summary>
/// 鼠标释放事件
/// </summary>
private void OnMouseUp(MouseUpEvent evt)
{
    Debug.Log("OnMouseUp");
    if (!MouseCaptureController.HasMouseCapture(this))
        return;

    int rightMask = 1 << (int)MouseButton.RightMouse;
    int middleMask = 1 << (int)MouseButton.MiddleMouse;
    if (evt.button != (int)MouseButton.MiddleMouse && evt.button != (int)MouseButton.RightMouse)
        return;

    if ((evt.pressedButtons & (rightMask | middleMask)) != 0)
        return;

    MouseCaptureController.ReleaseMouse();
    evt.StopPropagation();
}

/// <summary>
/// 鼠标捕获丢失事件
/// </summary>
private void OnMouseCaptureOut(MouseCaptureOutEvent evt)
{
    Debug.Log("OnMouseCaptureOut");
}

/// <summary>
/// 滚轮事件
/// </summary>
private void OnWheel(WheelEvent evt)
{
    Debug.Log("OnWheel");
    if (Mathf.Approximately(evt.delta.y, 0f))
        return;

    //缩放
    m_camera.Zoom(evt.delta.y);
    ScheduleRender();
    evt.StopPropagation();
}
```

### 渲染调度

预览窗口的渲染请求来自多个不同的操作场景，例如预览对象的添加与移除、相机状态变化以及预览区域尺寸变化。如果每次操作都直接执行渲染，那么短时间内连续发生的多个操作可能导致不必要的重复渲染。因此，我使用 UI Toolkit 提供的 Schedule 机制，将渲染请求与实际渲染操作分离，并通过统一的调度任务执行预览渲染。

> Schedule 是 UI Toolkit 提供的一套任务调度机制，可以通过 VisualElement 的 schedule 属性访问，用于在 UI 更新周期中调度任务，主要支持以下操作：
>
> - **延迟执行**：在指定时间后执行任务
> - **周期执行**：按照指定的时间间隔重复执行任务
> - **条件执行**：根据指定条件控制任务的执行
> - **任务控制**：暂停、恢复或重新调度已有任务

在 Preview3DElement 中，我通过 IVisualElementScheduledItem 管理渲染任务。首次调用 ScheduleRender() 时，通过 schedule.Execute() 创建调度任务；后续调用则通过 ExecuteLater(0) 重新调度已有任务，使实际渲染延迟至后续的 UI 更新周期执行，从而减少短时间内连续产生的渲染请求所导致的重复渲染，核心实现如下：

```csharp
/// <summary>
/// 渲染任务
/// </summary>
private IVisualElementScheduledItem m_renderSchedule;

private void ScheduleRender()
{
    if (m_renderSchedule == null)
        m_renderSchedule = schedule.Execute(Render);
    else
        m_renderSchedule.ExecuteLater(0);
}

/// <summary>
/// 渲染
/// </summary>
private void Render()
{
    if (m_previewRect.width <= 0 || m_previewRect.height <= 0)
        return;

    m_previewImage.image = m_renderer.Render(m_previewRect);
    m_previewImage.MarkDirtyRepaint();
}
```

---

## MSAA 与 RenderTexture 资源管理

在完成预览窗口的基本功能后，我发现预览对象的边缘存在比较明显的锯齿。为了改善预览图像的显示质量，我采用 MSAA 对预览图像进行抗锯齿优化。

### MSAA 设置

MSAA 是一种常见的抗锯齿技术，其核心思路是在光栅化过程中通过多个采样点计算几何图形对像素的覆盖情况，从而改善物体边缘的锯齿现象。在 Unity 中，可以通过 Camera 的 allowMSAA 属性控制相机是否允许使用 MSAA。因此，在 PreviewRenderer 中初始化相机时，我将相机的 MSAA 打开了，即 `m_previewUtil.camera.allowMSAA = true;`。
但在实际测试过程中，我发现即使将 allowMSAA 设置为 true，预览图像**仍然存在明显的锯齿**。为此，我进一步检查了 PreviewRenderUtility 内部 Camera 及其 RenderTexture 的相关参数，得到以下结果：

```csharp
m_previewUtil.BeginPreview(rect, GUIStyle.none);
Camera camera = m_previewUtil.camera;
RenderTexture rt = camera.targetTexture;
Debug.Log($"AllowMSAA: {camera.allowMSAA} | " + $"MSAA: {rt.antiAliasing} | " + $"RT Size: {rt.width} x {rt.height}");
m_previewUtil.Render(true, false);
return m_previewUtil.EndPreview();

// 输出结果
// AllowMSAA: True | MSAA: 1 | RT Size: 398 x 244
```

从输出日志可以看到，虽然 Camera 已经允许使用 MSAA，但其对应的 RenderTexture 的采样数量仍然为 1，并没有实际启用多重采样抗锯齿。这是因为 Camera 的 allowMSAA 属性与 RenderTexture 的 antiAliasing 属性具有不同的作用：

| 属性 | 作用 |
| --- | --- |
| Camera.allowMSAA | 控制相机是否允许使用 MSAA |
| RenderTexture.antiAliasing | 指定渲染目标的多重采样数量 |

因此，对于使用 RenderTexture 作为渲染目标的 Camera，仅设置 allowMSAA 为 true 并不足以实现抗锯齿，还需要配置 RenderTexture 的采样数量，并确保当前渲染管线及硬件支持对应的采样级别。

在 Unity 中，RenderTexture 的 antiAliasing 属性支持 1、2、4 和 8 四种采样数量，其中 1 表示不使用 MSAA，2、4 和 8 分别对应 2x、4x 和 8x MSAA。随着采样数量的增加，物体边缘通常会更加平滑，但也会增加相应的显存占用及渲染开销。

为了统一管理预览窗口的抗锯齿配置，我在 PreviewRenderer 中封装了 `SetMSAA()` 函数，由 PreviewRenderer 负责管理 Camera 的 MSAA 状态及 RenderTexture 的采样数量。

```csharp
/// <summary>
/// MSAA采样数量
/// </summary>
private int m_msaaSamples = 4;

/// <summary>
/// 设置MSAA采样数量
/// </summary>
public void SetMSAA(int samples)
{
    if (samples != 1 && samples != 2 && samples != 4 && samples != 8)
        throw new ArgumentOutOfRangeException(nameof(samples));

    m_msaaSamples = samples;
    m_previewUtil.camera.allowMSAA = samples > 1;
}
```

在将 RenderTexture 的采样数量调整为 4 后，预览对象边缘的锯齿现象得到了明显改善。

![MSAA 关闭与 4x MSAA 的效果对比](./res/MSAA%20关闭与%204x%20MSAA%20的效果对比.jpg)

### RenderTexture 资源重建

RenderTexture 与普通的配置对象不同，其底层关联着实际的 GPU 渲染资源。因此，对于已经创建的 RenderTexture，修改 antiAliasing 属性时，需要对底层渲染资源进行重建，使其按照新的采样配置重新分配。

```csharp
renderTexture.Release();
renderTexture.antiAliasing = m_msaaSamples;
renderTexture.Create();
```

但在实际实现过程中，直接释放 RenderTexture 会产生以下警告：

```text
Releasing render texture that is set to be RenderTexture.active!
```

这是因为 PreviewRenderUtility 在调用 ·BeginPreview()· 后，会设置预览渲染所使用的渲染目标。此时，如果直接释放仍处于激活状态的 RenderTexture，就会产生渲染资源与渲染状态之间的冲突。这里需要区分 Camera.targetTexture 和 RenderTexture.active：前者用于指定 Camera 的渲染输出目标，后者表示当前激活的渲染目标。因此，仅解除 Camera 对 RenderTexture 的引用，并不能保证该纹理已经不再处于激活状态。

为了解决这一问题，我在检测到 RenderTexture 的采样数量与当前 MSAA 配置不一致时，先通过 `EndPreview()` 结束当前预览过程并恢复渲染状态，再对 RenderTexture 进行资源重建，最后重新调用 `BeginPreview()` 开始预览渲染。

```csharp
/// <summary>
/// 渲染
/// </summary>
public Texture Render(Rect rect)
{
    m_previewUtil.BeginPreview(rect, GUIStyle.none);

    RenderTexture rt = m_previewUtil.camera.targetTexture;
    Debug.Log($"RT: {rt}, Size: {rt.width}x{rt.height}, " + $"MSAA: {rt.antiAliasing}, Created: {rt.IsCreated()}");
    if (rt.antiAliasing != m_msaaSamples)
    {
        //结束当前预览
        m_previewUtil.EndPreview();
        //应用MSAA设置
        ApplyMSAA(rt);
        //重新开启预览，恢复渲染上下文
        m_previewUtil.BeginPreview(rect, GUIStyle.none);
    }

    m_previewUtil.Render(true, false);
    return m_previewUtil.EndPreview();
}

/// <summary>
/// 应用MSAA
/// </summary>
private void ApplyMSAA(RenderTexture rt)
{
    Camera camera = m_previewUtil.camera;
    camera.targetTexture = null;

    try
    {
        rt.Release();
        rt.antiAliasing = m_msaaSamples;
        rt.Create();
    }
    finally
    {
        camera.targetTexture = rt;
    }
}
```

通过这种方式，只有当 RenderTexture 的实际采样数量与当前 MSAA 配置不一致时，才会执行资源重建，避免每次预览渲染都重新分配 GPU 资源。同时，通过 PreviewRenderUtility 自身的 `BeginPreview()` 和 `EndPreview()` 管理渲染状态，避免直接释放仍处于激活状态的 RenderTexture。

---

## 总结

本文基于 Unity Editor 提供的 PreviewRenderUtility 和 UI Toolkit，实现了一个可复用的 3D 预览窗口控件 Preview3DElement。通过将预览渲染、相机控制和 UI 交互分别封装在 PreviewRenderer、PreviewCamera 和 Preview3DElement 中，实现了各模块之间的职责分离，并通过统一的渲染调度和资源生命周期管理机制完成整个控件的封装。在实现过程中，针对预览图像更新不流畅及物体边缘锯齿的问题，分别通过 UI Toolkit 的主动重绘机制和 RenderTexture 的 MSAA 配置进行了优化。最终，该控件能够作为独立控件集成到不同的 Unity Editor 工具中，为地形生成、模型预览等工具提供统一的 3D 预览能力。

---

## Reference

- [Unity UIElements 与 UIToolkit：从保留模式到运行时UI的演进与实践](https://blog.csdn.net/peace/article/details/153818537)
- [通过Unity编辑器类PreviewRenderUtility实现窗口内3D内容预览](https://www.cnblogs.com/hont/p/6618528.html)
- [Unity的PreviewRenderUtility类](https://blog.csdn.net/alexhu2010q/article/details/121354941)
- [Unity Render Texture 原理、配置、实践](https://blog.csdn.net/qq_40882017/article/details/154828988)
