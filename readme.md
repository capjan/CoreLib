# CoreLib

[![Build and Test](https://github.com/capjan/CoreLib/actions/workflows/dotnet.yml/badge.svg)](https://github.com/capjan/CoreLib/actions/workflows/dotnet.yml)

CoreLib provides .NET utilities for [retrying operations](https://github.com/capjan/CoreLib/blob/main/Core/Doc/ControlFlow/MultiAttempt.md), [working with files](https://github.com/capjan/CoreLib/blob/main/Core/Doc/IO.md) and [parsing text](https://github.com/capjan/CoreLib/blob/main/Core/Doc/Parser/README.md).

## Upgrading to 13

Version 13 removes `Core.Logging` and targets `net10.0` and `netstandard2.0`. If you use the old logger, follow the [migration guide](https://github.com/capjan/CoreLib/blob/main/Core/Doc/Migrations/13.0.md) before upgrading.

# Pros

* field-proven solutions for everyday problems.
* doesn't add additional 3rd-party dependencies (beside itself of course).
* **open source** and **completely free** (MIT).
* faster development by reusing the provided solutions. The more you do it, the faster you'll go.
* And most important of all: Development feels even more like "**batteries included**".

# Cons

* CoreLib probably contains more features/solutions than required for your use case. 
  *Usually this con should not be a problem, but if a size optimized solution is required, extracting the used parts into the project could be a viable response to this drawback.* 
* You must read the documentation. If you don't know the provided solutions you don't use them or make them even better.

# Getting started

Run this in the directory containing your project file.

```sh
dotnet add package Cap.Core
```

Browse the [documentation](https://github.com/capjan/CoreLib/blob/main/Core/Doc/README.md) for examples.
