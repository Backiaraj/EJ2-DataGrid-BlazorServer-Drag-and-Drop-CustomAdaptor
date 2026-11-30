# Syncfusion Blazor Server DataGrid - Row Drag and Drop with CustomAdaptor

## Overview

This sample demonstrates row drag-and-drop functionality within a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) using a CustomAdaptor as the data source layer. The implementation is designed to support reordering records inside the same Grid and processing the updated record positions through the adaptor's batch update workflow. When a row is moved, the Grid sends the reordered record information to the CustomAdaptor, enabling the underlying collection to be updated and synchronized with the new order. This sample is useful for applications that require user-controlled row sequencing while maintaining custom server-side or in-memory data processing logic.

## Features

- Demonstrates row drag-and-drop operations within a single Syncfusion Blazor DataGrid.
- Uses a CustomAdaptor implementation as the Grid data source.
- Processes reordered records through the CustomAdaptor batch update workflow.
- Demonstrates handling of the inserted record position after a drag-and-drop operation.
- Uses project assets contained within the `Pages` and `Data` folders to support Grid rendering and data processing.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DragandDropWithCustomAdaptor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DragandDropWithCustomAdaptor.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

`Pages/` — contains the Blazor page that hosts the DataGrid row drag-and-drop sample implementation.
`Data/` — contains the CustomAdaptor implementation, sample data source logic, and supporting data models used during row reordering.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official Syncfusion DataGrid row drag-and-drop documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/row-drag-and-drop

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
