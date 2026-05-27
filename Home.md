# SMCode Library

The SMCode library is born from the synthesis of 25 years of experience acquired in the development of computer applications.

Conceived as the central core of a series of libraries to support rapid application development (RAD), it concentrates all those functions relating to the most common activities such as the processing of various types of data, access to databases and application configuration.

## Features

* **High Performance**: Fully optimized for .NET 8+.
* **DI-Ready**: Native integration with Microsoft.Extensions.DependencyInjection.
* **Extensible**: Built on flexible interfaces for easy mocking and testing.

---

## Documentation Navigation
* [Installation Guide](docs/installation.md)
* [Quickstart Guide](docs/quickstart.md)
* [Configuration & DI Setup](docs/guides/configuration.md)

---

## Architecture

```mermaid
flowchart LR
    A[Application] --> B[FastCache]
    B --> C[Memory Cache]
    B --> D[Redis]
```

---

## NuGet Packages

```bash
dotnet add package FastCache.NET
```
