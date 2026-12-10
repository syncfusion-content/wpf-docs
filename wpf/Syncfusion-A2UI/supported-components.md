---
layout: post
title: Supported Syncfusion® A2UI Components for WPF | Syncfusion®
description: Reference guide to all Syncfusion® A2UI for WPF adapters, grouped by category with A2UI component IDs and brief descriptions.
control: A2UI Supported Components
platform: wpf
documentation: ug
---

# Supported Syncfusion® A2UI Components for WPF

The `Syncfusion.A2UI.WPF` package includes **48 Syncfusion® WPF control adapters** and **23 basic A2UI catalog primitives** in one A2UI v0.9 catalog.

An agent can send these components in `createSurface` or `updateComponents` messages. `A2uiSurface` renders them through the platform host. Use the exact adapter ID from this page in the payload's `component` property. Supported properties and events vary by adapter.

See [Getting Started](./getting-started) to register the catalog and render a surface. The Composer sample shows how to author and preview A2UI messages.

## Syncfusion® WPF catalog

### Data and collections

| Component ID | Description |
| --- | --- |
| `SyncfusionDataGrid` | Data grid for tabular rows, sorting, filtering, grouping, editing, selection, and column customization. |
| `SyncfusionCardView` | Card-based data view with sorting, grouping, headers, orientation, and selection support. |
| `SyncfusionPropertyGrid` | Displays and edits object properties with categorized groups, descriptions, validation, and property templates. |
| `SyncfusionTreeView` | Hierarchical data view with expansion, selection, check boxes, drag-and-drop, and item templates. |
| `SyncfusionAccordion` | Collapsible content sections with single or multiple expansion modes, selection, headers, and item templates. |
| `SyncfusionGantt` | Project task view for schedules, tasks, resources, dependencies, strip lines, selection, and timeline visualization. |
| `SyncfusionCheckListBox` | Checkable list for selectable items, grouping, sorting, templates, drag-and-drop, and select-all behavior. |

### Charts and visualization

| Component ID | Description |
| --- | --- |
| `SyncfusionCartesianChart` | Cartesian chart with multiple series types, axes, legends, annotations, tooltips, zooming, and trackball support. |
| `SyncfusionChart3D` | 3D chart with supported column, bar, line, scatter, area, stacking, and pie presentations. |
| `SyncfusionHeatMap` | Heat map for displaying matrix values through configurable rows, columns, labels, legends, and color mappings. |
| `SyncfusionMap` | Map view for geographic shapes and layers with shape settings, labels, markers, and zoom support. |
| `SyncfusionDiagram` | Diagram surface with nodes, connectors, groups, layouts, selection, rulers, page settings, and export support. |

### Inputs and editors

| Component ID | Description |
| --- | --- |
| `SyncfusionButton` | Syncfusion® button with text, icons, size, checkable state, default action, and command support. |
| `SyncfusionTextBoxExt` | Extended text box with watermark, value binding, validation, and template support. |
| `SyncfusionComboBox` | Drop-down selection input with items, text and value fields, filtering, selection, and templates. |
| `SyncfusionMaskedEdit` | Masked text input with mask patterns, validation, prompts, and formatted value binding. |
| `SyncfusionDomainUpDown` | Text spinner for cycling through configured domain values with increment and selection support. |
| `SyncfusionCurrencyTextBox` | Currency-formatted numeric input with range limits, decimal settings, culture, and spin controls. |
| `SyncfusionIntegerTextBox` | Integer input with value binding, range limits, formatting, and validation support. |
| `SyncfusionColorPickerPalette` | Palette-based color selector with standard, theme, custom, and recently used color panels. |
| `SyncfusionDateTimeEdit` | Date and time editor with formatting, calendar pop-up, range limits, and value binding. |
| `SyncfusionDropDownButtonAdv` | Drop-down button with text, icon, command, item collection, and pop-up content support. |
| `SyncfusionSplitButton` | Split button with a primary action and drop-down item menu. |
| `SyncfusionRating` | Rating input or display with precision, selectable values, symbols, and appearance settings. |
| `SyncfusionRadialSlider` | Circular value selector with range, ticks, labels, pointer appearance, and value binding. |
| `SyncfusionSyntaxEditor` | Text and code editor with syntax support, text operations, selection, and editor settings. |
| `SyncfusionImageEditor` | Image editing control with image source, zoom, crop, annotation, and transform operations. |

### Calendar and scheduling

| Component ID | Description |
| --- | --- |
| `SyncfusionCalendar` | Calendar view for date selection, navigation, headers, today actions, footers, week numbers, and disabled dates. |
| `SyncfusionScheduler` | Event scheduler with day, week, month, timeline, and work-week views, appointments, resources, and reminders. |

### Layout and navigation

| Component ID | Description |
| --- | --- |
| `SyncfusionTabControlExt` | Tabbed content with tab placement, selection, close behavior, templates, and content binding. |
| `SyncfusionTabNavigation` | Tab-based navigation for switching between hosted views and navigation items. |
| `SyncfusionToolBarAdv` | Toolbar with configurable command items, separators, overflow behavior, templates, and alignment. |
| `SyncfusionMenu` | Menu control with hierarchical items, commands, shortcuts, separators, icons, and templates. |
| `SyncfusionRibbon` | Ribbon command surface with tabs, groups, application menu, and quick-access toolbar commands. |
| `SyncfusionDocking` | Docking layout with dockable, floating, tabbed, and document panes. |
| `SyncfusionNavigationDrawer` | Slide-in navigation drawer with header, item collection, selection, icons, and templates. |
| `SyncfusionNavigationPane` | Navigation pane with expandable groups, navigation items, selection, icons, and templates. |
| `SyncfusionRadialMenu` | Circular context menu with radial items, drill-down behavior, icons, and selection actions. |
| `SyncfusionTaskBar` | Task-oriented layout for groups and task items with templates and command actions. |
| `SyncfusionSfTreeNavigator` | Tree-style navigation with hierarchical items, expansion, selection, and item templates. |

### Display, feedback, and documents

| Component ID | Description |
| --- | --- |
| `SyncfusionBusyIndicator` | Animated busy indicator with configurable label, animation type, speed, and content visibility. |
| `SyncfusionAvatar` | Avatar view with initials, image, custom content, shape, size, and group source support. |
| `SyncfusionCircularProgressBar` | Circular progress indicator with value, range, indeterminate state, segments, and appearance settings. |
| `SyncfusionStepProgressBar` | Step progress indicator for ordered workflow items with labels, templates, selection, and status. |
| `SyncfusionPdfViewer` | PDF document viewer with toolbar, page navigation, zoom, bookmarks, layers, redaction, and document source support. |
| `SyncfusionMarkdownViewer` | Markdown viewer that renders headings, emphasis, lists, links, code blocks, and tables. |

### AI and windowing

| Component ID | Description |
| --- | --- |
| `SyncfusionAiAssistView` | Conversational AI interface with messages, suggestions, typing state, prompts, response tools, and toolbars. |
| `SyncfusionChromelessWindow` | Chromeless window surface with configurable title bar, window controls, resize behavior, and content area. |

## A2UI primitives

The combined catalog includes 23 basic A2UI catalog primitives: `Text`, `Image`, `Icon`, `Video`, `AudioPlayer`, `Row`, `Column`, `List`, `Card`, `Tabs`, `Divider`, `Modal`, `Button`, `TextField`, `CheckBox`, `ChoicePicker`, `Slider`, `DateTimeInput`, `ProgressBar`, `Alert`, `Spinner`, `Avatar`, and `Tooltip`.

These renderers can be composed with Syncfusion® adapters in the same surface. Use a unique component `id` for every component instance.

## See also

- [Overview](./overview)
- [Getting Started](./getting-started)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
