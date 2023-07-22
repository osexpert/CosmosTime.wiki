#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

## OffsetTime.TryParse(string, OffsetTime, Func<DateTimeOffset,TimeSpan>) Method

Parse ISO formats:  
"{time}Z"  
"{time}{offset}"  
"{time}" (tzIfUnspecified will be called)

```csharp
public static bool TryParse(string utcOffsetString, out CosmosTime.OffsetTime uo, System.Func<System.DateTimeOffset,System.TimeSpan> getOffsetOfNone);
```
#### Parameters

<a name='CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime,System.Func_System.DateTimeOffset,System.TimeSpan_).utcOffsetString'></a>

`utcOffsetString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime,System.Func_System.DateTimeOffset,System.TimeSpan_).uo'></a>

`uo` [OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

<a name='CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime,System.Func_System.DateTimeOffset,System.TimeSpan_).getOffsetOfNone'></a>

`getOffsetOfNone` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.DateTimeOffset](https://docs.microsoft.com/en-us/dotnet/api/System.DateTimeOffset 'System.DateTimeOffset')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')