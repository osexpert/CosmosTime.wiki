#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime.TryParse(string, ZoneTime, Func<TimeSpan[],TimeSpan>) Method

Supported directly:  
  
{time}Z[{tz}] -> {time}-00:00  
  
{time}+|-{offset}[{tz}]" -> {time}[{tz}]  
  
{time}[{tz}] -> {time}[{tz}]  
  
TODO: can support more by supplying callbacks  
TODO: what if we do not want to choose in chooseOffsetIfAmbigous? Now we need to throw? Could we return a touple (TimeSpan, bool)? Or TimeSpan? (nullable?)

```csharp
public static bool TryParse(string time, out CosmosTime.ZoneTime zoned, System.Func<System.TimeSpan[],System.TimeSpan> chooseOffsetIfAmbigous=null);
```
#### Parameters

<a name='CosmosTime.ZoneTime.TryParse(string,CosmosTime.ZoneTime,System.Func_System.TimeSpan[],System.TimeSpan_).time'></a>

`time` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='CosmosTime.ZoneTime.TryParse(string,CosmosTime.ZoneTime,System.Func_System.TimeSpan[],System.TimeSpan_).zoned'></a>

`zoned` [ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

<a name='CosmosTime.ZoneTime.TryParse(string,CosmosTime.ZoneTime,System.Func_System.TimeSpan[],System.TimeSpan_).chooseOffsetIfAmbigous'></a>

`chooseOffsetIfAmbigous` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')