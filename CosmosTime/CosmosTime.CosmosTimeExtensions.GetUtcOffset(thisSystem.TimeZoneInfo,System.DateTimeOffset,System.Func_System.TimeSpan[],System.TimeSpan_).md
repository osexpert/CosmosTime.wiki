#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[CosmosTimeExtensions](CosmosTime.CosmosTimeExtensions.md 'CosmosTime.CosmosTimeExtensions')

## CosmosTimeExtensions.GetUtcOffset(this TimeZoneInfo, DateTimeOffset, Func<TimeSpan[],TimeSpan>) Method

TODO

```csharp
public static System.TimeSpan GetUtcOffset(this System.TimeZoneInfo tz, System.DateTimeOffset dto, System.Func<System.TimeSpan[],System.TimeSpan> chooseOffsetIfAmbigous);
```
#### Parameters

<a name='CosmosTime.CosmosTimeExtensions.GetUtcOffset(thisSystem.TimeZoneInfo,System.DateTimeOffset,System.Func_System.TimeSpan[],System.TimeSpan_).tz'></a>

`tz` [System.TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/System.TimeZoneInfo 'System.TimeZoneInfo')

<a name='CosmosTime.CosmosTimeExtensions.GetUtcOffset(thisSystem.TimeZoneInfo,System.DateTimeOffset,System.Func_System.TimeSpan[],System.TimeSpan_).dto'></a>

`dto` [System.DateTimeOffset](https://docs.microsoft.com/en-us/dotnet/api/System.DateTimeOffset 'System.DateTimeOffset')

<a name='CosmosTime.CosmosTimeExtensions.GetUtcOffset(thisSystem.TimeZoneInfo,System.DateTimeOffset,System.Func_System.TimeSpan[],System.TimeSpan_).chooseOffsetIfAmbigous'></a>

`chooseOffsetIfAmbigous` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')