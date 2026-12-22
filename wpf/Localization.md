---
layout: post
title: Localization in WPF UI Controls | Syncfusion®
description: Learn about localization support in Syncfusion® WPF UI Controls using .RESX files and editing default strings of WPF controls.
platform: wpf
control: Localization
documentation: ug
---

# Localization in WPF UI Controls

Localization is the process of translating the application resources into different languages for specific cultures. You can localize the Syncfusion<sup>&reg;</sup> WPF controls by adding a resource file for each language.

## Changing application culture

When you change the application culture, you can localize the application based on application culture by creating .resx file.

{% tabs %}

{% highlight C# %}

public partial class MainWindow
{
    public MainWindow() 
    {     
        InitializeComponent();  
        System.Threading.Thread.CurrentThread.CurrentUICulture = new System.Globalization.CultureInfo("de");   
    }
} 
 
{%endhighlight%}

{% highlight VB %}

Partial Public Class MainWindow
    Public Sub New()
        InitializeComponent()
        System.Threading.Thread.CurrentThread.CurrentUICulture = new System.Globalization.CultureInfo("de")
    End Sub
End Class

{%endhighlight%}

{% endtabs %}


## Creating .resx files

You can create .resx files for any language by following these steps:

N> You can get the default resource files of all Syncfusion<sup>&reg;</sup> WPF libraries from [GitHub](https://github.com/syncfusion/wpf-controls-localization-resx-files).

1) Right-click your project and add a new folder named as `Resources`. 

2) Add the [default resource files](https://github.com/syncfusion/wpf-controls-localization-resx-files) to the libraries you are using to the `Resources` folder and ensure `AccessModifier` is specified as `Public`. 

N> Consider, you are using `SfDataGrid` and `Ribbon` in your application. Then, you need to copy and include `Syncfusion.SfGrid.WPF.resx` (since `SfDataGrid` present in `Syncfusion.SfGrid.WPF` library) and `Syncfusion.Tools.Wpf.resx` (since `Ribbon` present in `Syncfusion.Tools.WPF` library) files in your application under `Resources` folder. So, now you can know the key names and values of default strings used in `Syncfusion.Tools.WPF.dll` and `Syncfusion.SfGrid.WPF.dll` libraries.  

![WPF DataGrid Localization](localization-images/wpf-default-resx-file.png)

3) Now, right-click `Resources` folder and select `Add` and then `NewItem`. In the `Add New Item` wizard, select the Resource File option and name the filename as `Syncfusion.SfGrid.WPF.<culture name>.resx`. For example, you have to give name as `Syncfusion.SfGrid.WPF.de.resx` for `German` culture. In the same way, add new resource files for other libraries used in your application.

![WPF Control Localization](localization-images/wpf-adding-resource-file.png)

4) Now, select `Add` and add resource file for German culture in `Resources` folder and set `AccessModifier` property to `No code generation`.  

![WPF Control Localization using RESX file](localization-images/wpf-resx-file-to-localize.png)


5) Now, you can copy the key names from the default resource files and assign values based on the culture and the resource files' targets. 

![WPF DataGrid Localized RESX file](localization-images/wpf-localized-resx-file.png)

N> Download demo from the [GitHub](https://github.com/SyncfusionExamples/wpf-datagrid-localization).

## Localize when the resource file present in different assembly or different namespace?

By default, Syncfusion<sup>&reg;</sup> WPF controls read the localized resource file from the executing assembly and its default namespace. The control finds them with the [Assembly.GetExecutingAssembly](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.getexecutingassembly) method.

If you keep the resource file in a different assembly or namespace, tell the control where to find it. Do this before the control is created, so call it before `InitializeComponent()`.

N> Each Syncfusion<sup>&reg;</sup> library has its own resource wrapper class for this setting. For example, `SfSunburstChart` uses [SunburstChartResourceWrapper.SetResources](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.SunburstChart.SunburstChartResourceWrapper.html#Syncfusion_UI_Xaml_SunburstChart_SunburstChartResourceWrapper_SetResources_System_Reflection_Assembly_System_String_). The next example uses `SfSunburstChart`. For other controls, use the resource wrapper of the library that contains the control.

{% tabs %}

{% highlight c# %}

public MainWindow()
{
    System.Threading.Thread.CurrentThread.CurrentUICulture = new System.Globalization.CultureInfo("de-DE");            
    Syncfusion.UI.Xaml.SunburstChart.SunburstChartResourceWrapper.SetResources("Assembly_name", "namespace_name");
    InitializeComponent();
}

{% endhighlight %}

{% endtabs %}

## Editing default culture strings

You can change default strings of any control by adding the default .resx files ([from GitHub](https://github.com/syncfusion/wpf-controls-localization-resx-files)) to the `Resources` folder of your application. If added, Syncfusion<sup>&reg;</sup> WPF controls read the default strings from the .resx files of the application. 
