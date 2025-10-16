# Employee Work Hours Report

This tool fetches employee time entries from a remote API and generates both an HTML report and a PNG pie chart visualizing total hours worked per employee.

## Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

## Installation

```sh
dotnet restore
```

## Running the Application

```sh
dotnet run
```

- The application will generate two files in the `output` directory:
  - `employee_hours.html`: Tabular report of total hours worked per employee.
  - `employee_hours.png`: Pie chart visualization of hours distribution.

## Notes

- The app fetches data from a remote API endpoint.
- Employees with less than 100 hours are highlighted in the HTML report.
- All code and dependencies are managed via the .NET SDK and NuGet.
