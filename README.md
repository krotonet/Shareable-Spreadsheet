# Shareable Spreadsheet

A small Windows desktop spreadsheet application built with C# and Windows Forms. It provides a grid for viewing spreadsheet data, along with file loading and saving, cell editing, and search tools.

## Features

- Load a spreadsheet file from your computer or by entering its path in the app.
- View data in a tabular grid.
- Search the entire sheet, a row, or a column.
- Edit a cell and replace matching values.
- Save changes back to the loaded file.

## Requirements

- Windows
- .NET 6 SDK (Windows Desktop runtime for running the app)

## Build and run

Open `SpreadsheetApp.sln` in Visual Studio, or run these commands from the repository root in a Windows terminal:

```powershell
dotnet restore .\SpreadsheetApp.sln
dotnet build .\SpreadsheetApp.sln
dotnet run --project .\SpreadsheetApp\SpreadsheetApp.csproj
```

## Using the application

1. Start the app and choose **Load file**.
2. Load a spreadsheet from your computer or provide its file path.
3. Use **Search** to find values, or **Insert** to edit a cell or replace values.
4. Choose **Save file** to write changes to the loaded file.

The app currently uses its own text-file format: the first two lines contain the row and column counts, followed by one line per row with cell values separated by `|`. This is not a general-purpose CSV or Excel reader.

## Project layout

- `SpreadsheetApp/SpreadsheetApp.csproj` — Windows Forms application project.
- `SpreadsheetApp/SpreadsheetApp.cs` — main window and application actions.
- `SpreadsheetApp/SharableSpreadSheet.cs` — spreadsheet data and file operations.
- `SpreadsheetApp/Forms/` — dialogs and forms for loading, searching, and editing.
- `SpreadsheetApp/Resources/` — application resources.

## Notes

This project targets `net6.0-windows` and uses Windows Forms, so it must be built and run on Windows. The spreadsheet data class includes synchronization for concurrent access; the desktop interface itself is a single-user Windows application.
