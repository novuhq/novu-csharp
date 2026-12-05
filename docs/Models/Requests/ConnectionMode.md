# ConnectionMode

Filter by connection owner. `subscriber` returns only subscriber-owned connections (only that subscriber's when `subscriberId` is set). `shared` returns only shared (workspace-level) connections. When omitted, returns all connections, or only the subscriber's own when `subscriberId` is set.

## Example Usage

```csharp
using Novu.Models.Requests;

var value = ConnectionMode.Subscriber;
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `Subscriber` | subscriber   |
| `Shared`     | shared       |