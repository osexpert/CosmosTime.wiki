#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime(ClockTime, TimeZoneInfo, TimeSpan) Constructor

Can specift offset here to choose correct offset in case of ambigous time.  
  
TODO: could have had a callback...so only need to specify offset if ambigous?

```csharp
public ZoneTime(CosmosTime.ClockTime clockTime, System.TimeZoneInfo tz, System.TimeSpan offset);
```
#### Parameters

<a name='CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime,System.TimeZoneInfo,System.TimeSpan).clockTime'></a>

`clockTime` [ClockTime](CosmosTime.ClockTime.md 'CosmosTime.ClockTime')

<a name='CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime,System.TimeZoneInfo,System.TimeSpan).tz'></a>

`tz` [System.TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/System.TimeZoneInfo 'System.TimeZoneInfo')

<a name='CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime,System.TimeZoneInfo,System.TimeSpan).offset'></a>

`offset` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')