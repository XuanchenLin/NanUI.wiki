# 创建 NanUI 应用程序

[[返回目录](README.md)]

NanUI 基于 Chromium 浏览器核心，因此您可以使用您所熟悉的任何前端技术来打造您的桌面应用程序。您还可以向 Javascript 环境中注入 .NET 对象或方法；另外使用资源处理器，您还可以方便地向 Web 环境提供文件、多媒体和数据等内容。

您可以把 NanUI 看作一个嵌入到 WinForm 中的、精简化的 Chromium 浏览器，这个浏览器替代了传统 WinForm 界面的画布，因此您可以发挥想象力，使用任何 Web 前端技术来设计您的窗体界面。

不仅如此，您还能保留 .NET 框架的所有特性，能够使用 EntityFramework，能够使用多线程、甚至能通过任何方式与您的硬件设备进行交互并把相关的信息反馈给 Web 环境。既满足了设计漂亮用户界面的需求，也能发挥 .NET 强大的功能。

阅读以下步骤，创建您的第一个 NanUI 应用程序。

- [创建 NanUI 应用程序](#创建-nanui-应用程序)
  - [选择 .NET 框架](#选择-net-框架)
  - [安装 NanUI](#安装-nanui)
  - [创建简易的窗体](#创建简易的窗体)
  - [可能遇到的问题](#可能遇到的问题)

## 选择 .NET 框架

您可以根据实际项目的需求，选择使用针对于.NET Framework 或者.NET Core 框架的的 Windows 窗体（WinForm）应用程序。对于两种类型的窗体应用程序来说，所有的 API 接口都是相同的，您可以方便的从一种框架迁移到另外一种。

![创建Windows Forms应用程序](../../images/create_new_project.png)

## 安装 NanUI

现在，您需要安装 NanUI 以及 NanUI 的依赖项。推荐您使用 NuGet 包管理起来安装他们。在包管理器中运行如下命令来安装：

**安装 NanUI**

```
PM> Install-Package NetDimension.NanUI
```

**安装 NanUI 运行时依赖项**

```
PM> Install-Package NetDimension.NanUI.Runtime
```

或者您也可以按照上一章节介绍的方法来手动布局依赖项文件结构。

## 创建简易的窗体

**第一步：创建主窗体**

NanUI 使用了新的工厂来创建浏览器承载窗口`Formium`，因此我们并不需要像往常一样通过窗体设计器来设计窗体和控件。因此我们可以直接删除项目模板中为我们自动创建的 Form1.cs 窗体。

新建 MainWindow.cs，并让他继承 NetDimension.NanUI.Formium 基类，并实现该类的所有抽象接口：

```C#
using NetDimension.NanUI;
using NetDimension.NanUI.HostWindow;

class MainWindow : Formium
{
  // 设置窗体样式类型
  public override HostWindowType WindowType => HostWindowType.System;
  // 指定启动 Url
  public override string StartUrl => "https://www.formium.net";

  public MainWindow()
  {
    // 在此处设置窗口样式
    Size = new System.Drawing.Size(1024, 768);
  }

  protected override void OnReady()
  {
    // 在此处进行浏览器相关操作

    //ShowDevTools();
    //ExecuteJavaScript("alert('Hello NanUI')");
  }
}
```

修改 StartUrl 属性，指定启动时访问的 Url 地址。

```C#
public override string StartUrl => "https://www.formium.net";
```

指定 WindowType 属性，选择窗体的呈现样式，目前 NanUI 提供了多种窗口样式可供选择，在后面的章节中将详细介绍。

下面代码中将选用 Windows 窗体的原生样式。

```C#
public override HostWindowType WindowType => HostWindowType.System;
```

使用 OnReady 重载方法，在此处设置与浏览器相关的实际、执行初始化 JavaScript 代码等。以此来实现对浏览器的各项行为的处理，例如：选择何种方式处理新开窗口、如何处理下载请求、如何通知应用程序网页标题的改变等等行为。

这个方法通常在 Chromium 浏览器核心初始化完成之后执行。

如果不需要处理特定浏览器行为，那么留空即可。 NanUI 已经为您处理了大多数的浏览器行为。

通过以上简单的编码您已经完成了您的第一个 NanUI 窗口的设置，该窗口将使用 https://www.formium.net 的内容作为您窗体的界面。

但是到目前为止，应用程序还不能正常运行，因为我们还需要初始化 NanUI 和 CEF 环境。

**第二步：编写初始化代码**

初始化 NanUI 和 CEF 的操作我们需要放到应用程序的 Main 方法中。

```C#
using NetDimension.NanUI;

class Program
{
  static void Main()
  {
    // ...
    WinFormium.CreateRuntime(env => {

      env.CustomCefSettings(settings =>
      {
        // 在此处设置 CEF 的相关参数
      });

      env.CustomCefCommandLineArguments(commandLine =>
      {
        // 在此处指定 CEF 命令行参数
      });

    }, builder =>
    {

      builder.ConfigureAppConfiguration(app =>
      {
        // 指定启动窗体
        app.UseMainWindow(context => new MainWindow());
      });

    }).Run();
  }
}
```

`WinFormium`类是 NanUI 的初始化启动器，使用`CreateRuntime`方法来启动运行时初始化过程，第一个委托参数可以设置与 CEF 环境相关的设置和 CEF 进程启动时的命令行参数；第二个委托参数主要用于设置于 NanUI 相关的一些选项，例如后面会用到的资源控制器注入、注册 JavaScript 扩展等。

**进一步定制窗体**

如果您还想进一步定制您的窗体，和 WinForm 开发类似的，在窗体构造函数中可以设置窗口大小，指定启动是窗口的位置，为窗口设置图标等。

这里需要指出的是，选择不同的`WindowType`后，还可以为当前指定的`WindowType`设置特有的窗体样式属性，例如，如果您为窗体设置了`Borderless`样式，那么可以在构造函数中使用`BorderlessWindowProperties`来为当前窗体指定更多的行为和样式，例如`ShadowEffect`既是`Borderless`样式窗口的特有样式属性，用来设置窗体投影的大小。

**第三步：运行**

至此，您的第一个 NanUI 应用程序已经能够正常运行了。按下 F5 键，即可打开以网页为界面的窗口。

如果一切正常，那么您的第一个 NanUI 应用程序就应该如下图所示，成功运行了。

![运行结果](../../images/first-app.png)

## 可能遇到的问题

**1. Windows 在高 DPI 显示器下启用了自定义缩放级别**

当您成功运行 NanUI 应用程序后，如果看到的画面与下图所示一样，有大小两个相同界面且不停闪烁。

**注意**： NanUI 0.8 版因添加了特定的处理过程，已不会发生此问题。您会看到的可能是现图像模糊，要处理图像模糊的问题，方法跟下述一致。

![HiDPI Bug](../../images/high-dpi-bug.png)

那么，您需要手动添加应用程序清单文件 app.manifest，并且在项目属性的页面的 Application 选项卡中选择您手动添加的这个清单文件。

![添加应用程序清单](../../images/add-app-manifest.png)

![指定应用程序清单](../../images/target-app-manifest.png)

取消 app.manifest 文件中关于 HighDPI 支持段落的注释。

```xml
<application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
        <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true</dpiAware>
    </windowsSettings>
</application>
```

如果您想启用多显示器不同 DPI 级别的缩放（Windows 8.1 或更高版本系统支持），您还需要加上以下代码。

```xml
<application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
        ...
        <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitor</dpiAwareness>
    </windowsSettings>
</application>
```

如果您想启用多显示器不同 DPI 级别的拖动缩放特性（Windows 10 创意者更新或更高版本），那么请把上面的代码更改为下面的参数。

```xml
<application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
        <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true</dpiAware>
        <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitorV2</dpiAwareness>
    </windowsSettings>
</application>
```

如果您的应用程序基于 .NET CORE 3.1 框架，那么您还需要在 Main 方法种添加下述代码。

```C#
static void Main()
{
    Application.SetHighDpiMode(HighDpiMode.SystemAware);
    // ...
}
```

**2. 页面中的工具提示（Tooltips）不显示**

如果遇到此问题，同样在应用程序清单文件 app.manifest 中，取消下面所示内容的注释即可。

```xml
<!-- Enable themes for Windows common controls and dialogs (Windows XP and later) -->

<dependency>
<dependentAssembly>
    <assemblyIdentity
        type="win32"
        name="Microsoft.Windows.Common-Controls"
        version="6.0.0.0"
        processorArchitecture="*"
        publicKeyToken="6595b64144ccf1df"
        language="*"
    />
</dependentAssembly>
</dependency>
```
