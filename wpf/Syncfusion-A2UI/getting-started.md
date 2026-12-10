---
layout: post
title: Getting Started with Syncfusion® A2UI for WPF | Syncfusion®
description: Step-by-step guide to install Syncfusion® A2UI for WPF and render your first A2UI v0.9 surface using Syncfusion® WPF controls.
control: A2UI Getting Started
platform: wpf
documentation: ug
---

# Getting Started with Syncfusion® A2UI for WPF

This section explains the steps to add and configure [Syncfusion® A2UI for WPF](https://a2ui.org/specification/v0.9-a2ui/) in a WPF application. Follow the steps below to integrate the A2UI renderer and render A2UI v0.9 content using Syncfusion® WPF controls.

The package converts streamed [A2UI v0.9](https://a2ui.org/specification/v0.9-a2ui/) messages into a `SurfaceModel` that is rendered as native WPF controls, including `DataGrid`, `Chart`, `Scheduler`, `Calendar`, `TreeView`, `RadialSlider`, and more.

The runtime is composed of two assemblies:

- [Syncfusion.A2UI.Core](https://www.nuget.org/packages/Syncfusion.A2UI.Core): The framework-independent A2UI v0.9 engine.
- `Syncfusion.A2UI.WPF`: The WPF renderer that adds 48 Syncfusion® WPF control adapters and 23 basic A2UI catalog primitives on top of the engine. Register the required Core schemas and create the WPF renderer registry using `WpfCatalogRegistryFactory.CreateDefault()` to render an A2UI surface through `A2uiSurface`.

> Syncfusion® A2UI for WPF is currently in **preview (beta)** and will be published on NuGet under the package `Syncfusion.A2UI.WPF`. The required Core and Syncfusion® WPF assemblies must be available to the application.

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio 2022 with the Windows desktop and platform tools required by the project.

## Step 1: Create a new WPF project

1. Select **File > New > Project**.
2. Choose the appropriate **WPF Application** template.
3. Enter the project name and location.
4. Select .NET 8, .NET 10, or .NET 11, and create the project.

## Step 2: Install the Syncfusion® WPF A2UI NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.A2UI.WPF` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio Code and C# Dev Kit.
3. Install the Windows desktop and platform tools required by the existing project.

## Step 1: Create a new WPF project

Open the Command Palette, select **.NET: New Project**, and choose the appropriate WPF template.

## Step 2: Install the Syncfusion® WPF A2UI NuGet package

Open the integrated terminal in the project directory and run:

{% tabs %}
{% highlight powershell %}
dotnet add package Syncfusion.A2UI.WPF
dotnet restore
dotnet build
{% endhighlight %}
{% endtabs %}

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install a Rider version that supports the selected target framework and Windows desktop project.
3. Install the Windows desktop and platform tools required by the project.

## Step 1: Create a new WPF project

Create or open the WPF solution and select .NET 8, .NET 10, or .NET 11 as the target framework.

## Step 2: Install the Syncfusion® WPF A2UI NuGet package

1. Open **Manage NuGet Packages** for the project.
2. Search for `Syncfusion.A2UI.WPF` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% endtabcontents %}

> > The required Syncfusion® WPF control packages are restored with or referenced by the A2UI package according to its package dependencies. See [Supported Components](./supported-components) for the complete component catalog.

## Register the A2UI service

Register the basic A2UI components and Syncfusion WPF component renderers. Combine their schemas into a catalog, and create a `MessageProcessor` to process A2UI messages.

{% tabs %}
{% highlight C# %}

using System.Collections.Generic;
using Syncfusion.A2UI.Core.BasicCatalog;
using Syncfusion.A2UI.Core.Catalog;
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.WPF.SyncfusionComponents.Schemas;

private static MessageProcessor CreateProcessor()
{
    var schemas = new List<IComponentSchema>(BasicComponents.All);

    schemas.AddRange(SyncfusionCatalog.All);

    var catalog = new Catalog("wpf-a2ui-app", schemas, BasicFunctions.All);

    return new MessageProcessor(new[] { catalog });
}

{% endhighlight %}
{% endtabs %}

## Register the Syncfusion® license key

The Syncfusion® WPF components require a valid license key to be registered before they render without a trial-license. The A2UI adapters call into the same components under the hood, so a registered key is required even when the UI is generated by an agent.

For instructions on generating and registering a license key, see [Register License Key in a WPF application](https://help.syncfusion.com/wpf/licensing/how-to-register-in-an-application).

{% tabs %}
{% highlight C# %}
using Syncfusion.Licensing;

SyncfusionLicenseProvider.RegisterLicense("YOUR LICENSE KEY");
{% endhighlight %}
{% endtabs %}

## Import the A2UI namespace

Use the WPF renderer namespace in XAML and C#:

{% tabs %}
{% highlight XAML %}
xmlns:a2ui="clr-namespace:Syncfusion.A2UI.WPF;assembly=Syncfusion.A2UI.WPF"
{% endhighlight %}
{% highlight C# %}
using Syncfusion.A2UI.Core.BasicCatalog;
using Syncfusion.A2UI.Core.Catalog;
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.Core.Serialization;
using Syncfusion.A2UI.WPF;
using Syncfusion.A2UI.WPF.Catalog;
using Syncfusion.A2UI.WPF.SyncfusionComponents.Schemas;
{% endhighlight %}
{% endtabs %}

## Render your first WPF A2UI surface

Open `MainWindow.xaml` and add an `A2uiSurface`. The surface hosts the WPF controls generated from the processed A2UI messages.
Open `MainWindow.xaml.cs`. Process the A2UI messages, and display the generated surface in `OrdersSurface`.

{% tabs %}
{% highlight XAML %}

<Window x:Class="WpfA2uiSample.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:a2ui="clr-namespace:Syncfusion.A2UI.WPF;assembly=Syncfusion.A2UI.WPF"
        Title="Syncfusion A2UI for WPF" Height="600" Width="900">
    <Grid>
        <a2ui:A2uiSurface x:Name="OrdersSurface" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight C# %}

using System;
using System.Linq;
using System.Text.Json;
using System.Windows;
using Syncfusion.A2UI.Core.BasicCatalog;
using Syncfusion.A2UI.Core.Catalog;
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.Core.Serialization;
using Syncfusion.A2UI.WPF;
using Syncfusion.A2UI.WPF.Catalog;
using Syncfusion.A2UI.WPF.SyncfusionComponents.Schemas;

namespace WpfA2uiSample;

public partial class MainWindow : Window
{
    private const string SurfaceId = "orders";
    private readonly MessageProcessor _processor;

    public MainWindow()
    {
        InitializeComponent();

        var schemas = BasicComponents.All.Concat(SyncfusionCatalog.All);
        var catalog = new Catalog("wpf-a2ui-app", schemas, BasicFunctions.All);
        _processor = new MessageProcessor(new[] { catalog });

        OrdersSurface.Components = WpfCatalogRegistryFactory.CreateDefault();
        Loaded += OnWindowLoaded;
    }

    private void OnWindowLoaded(object sender, RoutedEventArgs e)
    {
        using var document = JsonDocument.Parse(OrdersJson);
        var messages = A2uiJson.ParseMessages(document.RootElement);
        _processor.ProcessMessages(messages);

        OrdersSurface.Surface = _processor.Model.GetSurface(SurfaceId)
            ?? throw new InvalidOperationException($"Surface '{SurfaceId}' was not created.");
    }

    private const string OrdersJson = """
    [
      {
        "version": "v0.9",
        "createSurface": {
          "surfaceId": "orders",
          "catalogId": "wpf-a2ui-app",
          "sendDataModel": true
        }
      },
      {
        "version": "v0.9",
        "updateDataModel": {
          "surfaceId": "orders",
          "path": "/orders",
          "value": [
            { "orderId": 10248, "customer": "VINET", "freight": 32.38 },
            { "orderId": 10249, "customer": "TOMSP", "freight": 11.61 }
          ]
        }
      },
      {
        "version": "v0.9",
        "updateComponents": {
          "surfaceId": "orders",
          "components": [
            {
              "id": "root",
              "component": "Column",
              "children": ["title", "orders-grid"]
            },
            {
              "id": "title",
              "component": "Text",
              "text": "Orders",
              "variant": "h2"
            },
            {
              "id": "orders-grid",
              "component": "SyncfusionDataGrid",
              "itemsSource": { "path": "/orders" },
              "columns": [
                { "mappingName": "orderId", "headerText": "Order ID" },
                { "mappingName": "customer", "headerText": "Customer" },
                { "mappingName": "freight", "headerText": "Freight" }
              ],
              "allowSorting": true,
              "selectionMode": "single"
            }
          ]
        }
      }
    ]
    """;
}

{% endhighlight %}
{% endtabs %}

The page renders a Syncfusion® WPF `SfDataGrid` populated with sample order data. The interface is driven by an A2UI v0.9 message list. No agent is involved in this example.

> In production, replace the embedded JSON with messages streamed from an [A2UI v0.9-compatible agent](https://a2ui.org/specification/v0.9-a2ui/).

## See also

- [Overview](./overview)
- [Supported Components](./supported-components)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
