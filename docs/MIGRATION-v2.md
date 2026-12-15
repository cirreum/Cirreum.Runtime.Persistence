# Cirreum.Runtime.Persistence v1 → v2 Migration

v2 moves the package's extension methods out of the `Microsoft.AspNetCore.Hosting` namespace and
into `Cirreum.Runtime`. The package does not use ASP.NET Core, and an application that is not built
on the Web SDK had to import an ASP.NET Core namespace to call `AddPersistence()`. `Cirreum.Runtime` is the
namespace `DomainApplication` is declared in, so an application already imports it.

Nothing else changed: method names, parameters, behaviour and configuration are the same.

---

## Breaking change

| v1.x | v2.0 |
| --- | --- |
| `Microsoft.AspNetCore.Hosting.HostExtensions` | `Cirreum.Runtime.HostExtensions` |

This is a binary break: an assembly compiled against v1.x must be recompiled.

---

## Migration

1. Update the package reference to 2.0.0.
2. Rebuild.

An application that calls `AddPersistence()` from a file that imports `Cirreum.Runtime` needs no source
change. A file that reached the methods only through `using Microsoft.AspNetCore.Hosting;` or the
Web SDK's implicit usings, and does not import `Cirreum.Runtime`, adds:

```csharp
using Cirreum.Runtime;
```
