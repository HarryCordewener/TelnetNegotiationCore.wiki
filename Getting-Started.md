# Installing from NuGet
The core package is [TelnetNegotiationCore](https://www.nuget.org/packages/TelnetNegotiationCore). It targets .NET 8.

```
dotnet add package TelnetNegotiationCore
```

# Setup
The main body of code lives in the `TelnetNegotiationCore.Interpreters` namespace.
There also exist a few pre-written handlers for MSDP in the `TelnetNegotiationCore.Handlers` namespace, and models for MSSP in `TelnetNegotiationCore.Models`.
```csharp
using TelnetNegotiationCore.Interpreters;
using TelnetNegotiationCore.Handlers;
using TelnetNegotiationCore.Models;
```

# Example Application
## Creating a Server
See: [Example](../..//tree/main/TelnetNegotiationCore.TestServer)
## Creating a Client
See: [Example](../..//tree/main/TelnetNegotiationCore.TestClient)
