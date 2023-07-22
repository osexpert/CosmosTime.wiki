#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')

## UtcTime.TryParse(string, UtcTime, Func<DateTimeOffset,TimeSpan>) Method

TODO

```csharp
public static bool TryParse(string str, out CosmosTime.UtcTime utc, System.Func<System.DateTimeOffset,System.TimeSpan> getOffsetIfNone);
```
#### Parameters

<a name='CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime,System.Func_System.DateTimeOffset,System.TimeSpan_).str'></a>

`str` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime,System.Func_System.DateTimeOffset,System.TimeSpan_).utc'></a>

`utc` [UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')

<a name='CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime,System.Func_System.DateTimeOffset,System.TimeSpan_).getOffsetIfNone'></a>

`getOffsetIfNone` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.DateTimeOffset](https://docs.microsoft.com/en-us/dotnet/api/System.DateTimeOffset 'System.DateTimeOffset')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')