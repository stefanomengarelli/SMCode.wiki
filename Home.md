# SMCode Library

The SMCode library is born from the synthesis of 25 years of experience acquired in the development of computer applications.

Conceived as the central core of a series of libraries to support rapid application development (RAD), it concentrates all those functions relating to the most common activities such as the processing of various types of data, access to databases and application configuration.

## Features

- Memory Cache
- Redis Cache
- Supporto async
- Configurazione fluida
- Compatibile .NET 6/7/8

---

## Documentazione

- [Installazione](installation.md)
- [Quick Start](getting-started.md)
- [Configurazione](configuration.md)
- [Esempi](examples.md)
- [FAQ](faq.md)

---

## Architettura

```mermaid
flowchart LR
    A[Application] --> B[FastCache]
    B --> C[Memory Cache]
    B --> D[Redis]
```

---

## Pacchetti NuGet

```bash
dotnet add package FastCache.NET
```
