# Blazor Server DataGrid CRUD Editing with EditForm Navigation

## Overview

This sample demonstrates how to perform CRUD operations in a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) by integrating Blazor `EditForm` components into the editing workflow. Instead of editing records directly inside the Grid, records are edited through a dedicated page that is reached through navigation, providing an experience similar to MVC scaffolding patterns. The sample shows how a Blazor Server application can combine DataGrid data presentation with form-based editing to separate record management from the main Grid view.

## Features

- Uses the Syncfusion Blazor DataGrid to display and manage records.
- Demonstrates Create, Read, Update, and Delete (CRUD) operations within a Blazor Server application.
- Uses Blazor `EditForm` components for record editing instead of inline Grid editing.
- Demonstrates navigation-based editing where a Grid action redirects users to a dedicated edit page.
- Shows how Grid-displayed records can be updated through a separate form workflow and reflected back in the DataGrid.
- Provides a reference implementation for applications that require page-based editing experiences rather than modal dialogs or inline editors.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`GridEditFormSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `GridEditFormSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to DataGrid editing, see https://help.syncfusion.com/grid-sdk/blazor/data-grid/editing

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
