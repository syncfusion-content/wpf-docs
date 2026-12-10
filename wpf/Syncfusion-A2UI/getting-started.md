---
layout: post
title: Getting Started with Syncfusion® A2UI for WPF | Syncfusion®
description: Step-by-step guide to install Syncfusion® A2UI for WPF and render an A2UI v0.9 surface using Syncfusion® WPF controls.
control: A2UI Getting Started
platform: wpf
documentation: ug
---

# Getting Started with Syncfusion® A2UI for WPF

This section explains how to add and configure [Syncfusion® A2UI for WPF](https://a2ui.org/specification/v0.9-a2ui/) in a WPF application. Core processes A2UI v0.9 messages into a `SurfaceModel`, and the WPF `A2uiSurface` renders that model using registered component renderers.

The WPF renderer package is `Syncfusion.A2UI.WPF` version `100.2.1` and targets **.NET 8**, **.NET 10**, and **.NET 11**. Its project declares `Syncfusion.A2UI.Core` and Syncfusion® WPF controls as assembly references, not NuGet `PackageReference` dependencies. The package nuspec does not declare dependency packages. Ensure that the referenced assemblies are available to MSBuild and the application.

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure that you have:

1. The **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. A Visual Studio version that supports the selected .NET SDK, with the .NET desktop development workload and WPF targeting pack.
3. The Core and Syncfusion® WPF assemblies required by the renderers.

## Step 1: Create a new WPF project

1. Select **File > New > Project**.
2. Choose the **WPF Application** template.
3. Enter a project name and location.
4. Select .NET 8, .NET 10, or .NET 11 and create the project.

## Step 2: Install the Syncfusion® WPF A2UI package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.A2UI.WPF` and install version `100.2.1` from your configured package source.
3. Ensure the Core and Syncfusion® WPF assemblies used by the package can be resolved, then restore and build the project.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure that you have:

1. The **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Visual Studio Code and C# Dev Kit.
3. Windows and the WPF desktop targeting pack.
4. The Core and Syncfusion® WPF assemblies required by the renderers.

## Step 1: Create a new WPF project

Open the Command Palette, select **.NET: New Project**, choose the **WPF Application** template, and create the project.

## Step 2: Install the Syncfusion® WPF A2UI package

Open the integrated terminal in the project directory and run:

{% tabs %}
{% highlight powershell %}
dotnet add package Syncfusion.A2UI.WPF --version 100.2.1
dotnet restore
dotnet build
{% endhighlight %}
{% endtabs %}

Ensure that the Core and Syncfusion® WPF assembly references are available to MSBuild. They are not restored as package dependencies by the WPF source project.

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure that you have:

1. The **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. A Rider version that supports the selected .NET target and WPF.
3. Windows, the .NET desktop development workload, and the WPF targeting pack.
4. The Core and Syncfusion® WPF assemblies required by the renderers.

## Step 1: Create a new WPF project

Create a new **WPF Application** project and select .NET 8, .NET 10, or .NET 11 as its target framework.

## Step 2: Install the Syncfusion® WPF A2UI package

1. Open **Manage NuGet Packages** for the project.
2. Search for `Syncfusion.A2UI.WPF` and install version `100.2.1`.
3. Ensure the required Core and Syncfusion® WPF assemblies can be resolved, then restore and build the project.

{% endtabcontent %}
{% endtabcontents %}

> The WPF project does not declare its Core or Syncfusion® WPF dependencies as NuGet package references. Make the required assemblies available to the application. See [Supported Components](./supported-components) for the renderer catalog.

## Register the A2UI catalog

Create a Core catalog containing the schemas required by the message stream. The complete example below combines Core Basic schemas and the Syncfusion® schema catalog so that one surface can use both component sets.

`WpfCatalogRegistryFactory.CreateDefault()` builds a WPF renderer registry containing the Basic, Extras, and Syncfusion® renderers. Core schemas and WPF renderers are registered separately: add the schemas accepted by the message stream to the Core `Catalog`, and assign the renderer registry to `A2uiSurface`.

`SyncfusionCatalogFactory.Create()` returns a Core catalog containing only the Syncfusion® schemas. `SyncfusionWpfCatalogBuilder.BuildRegistry()` returns the Syncfusion® renderer registry, while `Syncfusion.A2UI.WPF.Catalog.BasicCatalogFactory.Create()` returns a Basic renderer registry. These WPF renderer factories do not replace Core schema registration.

The WPF project provides five Extras renderers but no separate Core schema classes for them. Before processing Extras component IDs, ensure that the Core catalog used by the application contains matching schemas.

`SurfaceHost` is an optional WPF helper that stores a renderer registry, supports `SynchronizationContext`-based invocation, and exposes surface event hooks for the host to dispatch. It does not process messages and is not required for the direct `MessageProcessor` and `A2uiSurface` flow below.

## Register the Syncfusion® license key

Register a valid Syncfusion® license key before initializing licensed Syncfusion® controls when required by the controls used in the application.

For instructions, see [Register License Key in a WPF application](https://help.syncfusion.com/wpf/licensing/how-to-register-in-an-application).

{% tabs %}
{% highlight C# %}
using Syncfusion.Licensing;

SyncfusionLicenseProvider.RegisterLicense("YOUR LICENSE KEY");
{% endhighlight %}
{% endtabs %}

The WPF renderer project does not declare a `Syncfusion.Licensing` NuGet dependency. Ensure the licensing assembly is available to the application when using this API.

## Import the A2UI namespace

Use the WPF renderer namespace in XAML and C#:

{% tabs %}
{% highlight XAML %}
xmlns:a2ui="clr-namespace:Syncfusion.A2UI.WPF;assembly=Syncfusion.A2UI.WPF"
{% endhighlight %}
{% highlight C# %}
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.Core.Serialization;
using Syncfusion.A2UI.WPF;
using Syncfusion.A2UI.WPF.Catalog;
{% endhighlight %}
{% endtabs %}

## Render your first WPF A2UI surface

Add an `A2uiSurface` control to **MainWindow.xaml**:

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

The example processes a JSON array containing `createSurface`, `updateDataModel`, and `updateComponents` messages, then assigns the resulting `SurfaceModel` to `A2uiSurface`. The `SyncfusionDataGrid` schema and renderer use `itemsSource` for row data; `dataSource` is not the supported property for this renderer. This example uses static messages and does not require an AI agent.

> In production, replace the embedded JSON with messages from an [A2UI v0.9-compatible agent](https://a2ui.org/specification/v0.9-a2ui/).

## See also

- [Overview](./overview)
- [Supported Components](./supported-components)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
