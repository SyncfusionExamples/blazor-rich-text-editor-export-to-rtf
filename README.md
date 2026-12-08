# Blazor Rich Text Editor Export to RTF file

A Blazor sample demonstrating how to export [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) content to an RTF file  by calling an export service that converts editor content to RTF using Syncfusion.DocIO.

## Features

- **RTF export support** - Demonstrates how to export Rich Text Editor content to the Rich Text Format (RTF) file format.
- **Rich content preservation** - Retains text formatting, font styles, paragraphs, lists, and other content elements during export.
- **Document conversion** - Converts editor content into an RTF document for easy sharing and offline usage.
- **One-click export** - Allows users to generate and download RTF files directly from the Rich Text Editor content.
- **Formatted text retention** - Preserves rich-text formatting to maintain document consistency across compatible applications.
- **Cross-application compatibility** - Enables exported documents to be opened in applications such as Microsoft Word and other RTF-supported editors.
- **Content portability** - Facilitates the transfer of rich-text content between applications and document management systems.
- **Custom export workflow** - Demonstrates how to integrate RTF export functionality into content authoring applications.
- **Syncfusion Rich Text Editor integration** - Showcases document export capabilities using the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`ExportToRTF.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `ExportToRTF.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Enter content in the Rich Text Editor and click the export button to convert and download an RTF file.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/getting-started-with-server-app)

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/blazor-components/blazor-rich-text-editor) page.
