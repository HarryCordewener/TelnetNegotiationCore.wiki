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
## Configuring Logging
For production code, it is wise to turn Logging to a separate file, or to turn off any logging outside of Error & Fatal.
It is recommended to use a library like [Serilog](https://github.com/serilog/serilog/wiki) to inject into the Microsoft Logger in order to more easily support custom workflows. 

```csharp
// An example from our Test Client - modified to set the Minimum Level to Error and above (Fatal).
var log = new LoggerConfiguration()
  .Enrich.FromLogContext()
  .WriteTo.Console()
  .CreateLogger();

Log.Logger = log;

var builder = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
      services.AddTransient<MockPipelineClient>();
    });

var host = builder.ConfigureLogging(logging =>
{
  logging.ClearProviders();
  logging.AddSerilog();
  logging.SetMinimumLevel(LogLevel.Error);
}).Build();
```