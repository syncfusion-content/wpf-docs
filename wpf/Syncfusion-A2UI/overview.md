---
layout: post
title: About Syncfusion® A2UI for WPF | Syncfusion®
description: Learn about Syncfusion® A2UI for WPF and how it renders agent-driven user interfaces with Syncfusion® WPF controls.
platform: wpf
control: A2UI Overview
documentation: ug
---

# About Syncfusion® A2UI for WPF

The `Syncfusion® A2UI for WPF` package brings the [A2UI v0.9](https://a2ui.org/specification/v0.9-a2ui/) agent-to-UI protocol to WPF applications. It renders structured A2UI messages as native WPF and Syncfusion® controls, including DataGrid, charts, Scheduler, Diagram, Map, Gantt, editors, and navigation controls.

## Prerequisites

Before installing Syncfusion® A2UI for WPF, ensure you have:

- A Windows WPF application targeting **.NET 8**, **.NET 10**, or **.NET 11**.
- The `Syncfusion.A2UI.Core` protocol engine and the Core and Syncfusion® WPF assemblies required by the renderers. The WPF project declares these as assembly references, not NuGet `PackageReference` dependencies.
- An [A2UI v0.9-compatible agent](https://a2ui.org/specification/v0.9-a2ui/) or another source of A2UI messages, such as `createSurface`, `updateComponents`, `updateDataModel`, and `deleteSurface`.
- A registered Syncfusion® license key when required by the Syncfusion® controls used by the application.

The WPF source project targets `net8.0-windows`, `net10.0-windows`, and `net11.0-windows`; the package version is `100.2.1`. Its assembly references do not declare versions or `HintPath` values. See [Getting Started](./getting-started) for setup details.

## What problem does it solve?

Modern AI agents are expected to do more than return text. A user who asks "Show me last quarter's sales by region" expects an interactive chart, not a plain text table. A user who asks "Schedule a meeting with the design team next Tuesday" expects a calendar interface, not just a confirmation message.

A2UI is an open protocol that allows an agent to describe a user interface declaratively through structured messages rather than generating platform-specific UI code.

The host application processes A2UI messages with the platform-independent `MessageProcessor` from `Syncfusion.A2UI.Core` to build a `SurfaceModel`. The model contains a `SurfaceComponentsModel` for the component tree and a `DataModel` for surface data. The WPF `A2uiSurface` renders the component model as a WPF visual tree.

The `Syncfusion® A2UI for WPF` package provides the Syncfusion® implementation of the rendering layer:

- Provides a WPF renderer registry and component schemas for the Syncfusion® catalog.
- Maps supported component properties and writable bindings to WPF and Syncfusion® controls.
- Refreshes rendered components when the component model or bound data changes.
- Allows applications to compose the default renderers with custom WPF renderers.

The available component IDs and descriptions are listed in [Supported Components](./supported-components).

## Core concepts

- **Agent**: An AI system that processes user requests and generates A2UI messages describing the required user interface.
- **MessageProcessor**: The platform-independent `Syncfusion.A2UI.Core.Processing` runtime that processes A2UI messages and maintains surface state.
- **SurfaceModel**: The Core model for a surface, containing its `SurfaceComponentsModel` and `DataModel`; `A2uiSurface` renders its components.
- **SurfaceComponentsModel**: The component collection that `A2uiSurface` reads to build the visual tree.
- **DataModel**: Reactive surface data used by components and supported writable bindings.
- **Catalog**: Core schemas that define the component IDs and properties accepted during message processing. Core schemas are separate from WPF renderer registrations. The Syncfusion® schema catalog ID is `syncfusion-a2ui-catalog`.
- **Renderer registry**: The WPF `WpfComponentRegistry` maps component IDs to WPF renderer implementations.
- **Actions**: Supported component interactions can dispatch actions through the Core surface runtime. The WPF package does not provide agent communication or a separate client-action queue.

## How it works

1. The user sends a prompt to an A2UI v0.9-compatible agent.
2. The agent emits A2UI messages.
3. The host application processes the messages with a Core `MessageProcessor` configured with the required component schemas.
4. Core builds or updates a `SurfaceModel`, its `SurfaceComponentsModel`, and its `DataModel`.
5. The host assigns the model to `A2uiSurface`, which resolves components through `WpfComponentRegistry` and renders their views.
6. Supported user input updates writable data bindings or dispatches actions through the Core surface runtime. Component and bound-data changes refresh the relevant rendered views on the WPF dispatcher.

## Who is it for?

The package is for teams that want to combine AI-generated interfaces with the native experience and capabilities of Syncfusion® WPF controls.

- **Application builders** adding an agent-driven surface to an existing WPF application.
- **Internal tooling teams** creating data exploration and workflow interfaces.
- **Customer support and CRM teams** presenting interactive forms and reports.
- **Syncfusion® WPF developers** who want supported components rendered from A2UI messages.

Generated components use WPF or Syncfusion® WPF controls and follow WPF UI-thread requirements.

## What you get in the package

- **Basic A2UI renderers**: `Text`, `Image`, `Icon`, `Video`, `AudioPlayer`, `Row`, `Column`, `List`, `Card`, `Tabs`, `Divider`, `Modal`, `Button`, `TextField`, `CheckBox`, `ChoicePicker`, `Slider`, and `DateTimeInput`.
- **Extras renderers**: `ProgressBar`, `Alert`, `Spinner`, `Avatar`, and `Tooltip`.
- **Syncfusion® WPF renderers**: 48 components covering data, charts, scheduling, editing, navigation, layout, visualization, and document viewing.
- **Renderer registries**: `BasicCatalogFactory.Create()` in `Syncfusion.A2UI.WPF.Catalog` creates the Basic renderer registry. `SyncfusionWpfCatalogBuilder.BuildRegistry()` in `Syncfusion.A2UI.WPF.SyncfusionComponents` creates the Syncfusion® renderer registry. `WpfCatalogRegistryFactory.CreateDefault()` composes Basic, Extras, and Syncfusion® renderers; `WpfComponentRegistry` can be used to register custom renderers.
- **Core schemas**: `SyncfusionCatalogFactory.Create()` returns a Core `Catalog` containing the Syncfusion® schemas. Add Basic schemas separately, for example with `Syncfusion.A2UI.Core.BasicCatalog.BasicCatalogFactory.Create()`; the WPF renderer registry does not register schemas with `MessageProcessor`. The WPF project does not define separate Core schema classes for its five Extras renderers, so the host catalog must contain schemas for any Extras IDs it processes.
- **Markdown rendering**: `Syncfusion.A2UI.WPF.Markdown.BasicMarkdownRenderer` supports headings, bold, italic, inline code, and links. Applications can provide another `IA2uiMarkdownRenderer` implementation through `A2uiMarkdownContext.Renderer`.
- **Reactive rendering**: `A2uiSurface` is a WPF `ContentControl` that renders its assigned `SurfaceModel`, observes component and bound-data changes, and performs refreshes on the WPF dispatcher.
- **Hosting helper**: `Syncfusion.A2UI.WPF.Hosting.SurfaceHost` provides an optional renderer registry, `SynchronizationContext`-based invocation, and surface event hooks that the host can dispatch. It is separate from Core message processing and is not required by `A2uiSurface`.

## When to use it and when not to use it

Use `Syncfusion® A2UI for WPF` when:

- You are building a WPF application and want to render supported A2UI components using WPF or Syncfusion® WPF controls.
- Your host application processes A2UI messages with Core and assigns the resulting `SurfaceModel` to `A2uiSurface`.
- You need supported property mapping, writable bindings, and renderer interactions.

Consider the base A2UI Core package when:

- Your application uses a different UI framework.
- You need the A2UI protocol engine but do not need the bundled WPF renderers.

## Need help?

- [Syncfusion® Direct-Trac support](https://www.syncfusion.com/support/directtrac/incidents)
- [Syncfusion® WPF forums](https://www.syncfusion.com/forums/wpf)

## See also

- [Getting Started](./getting-started)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
