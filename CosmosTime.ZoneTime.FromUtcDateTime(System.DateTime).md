#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime.FromUtcDateTime(DateTime) Method

DateTime must be Kind.Utc, else will throw  
TODO: why not allow Local?? Does now.

```csharp
public static CosmosTime.ZoneTime FromUtcDateTime(System.DateTime utcTime);
```
#### Parameters

<a name='CosmosTime.ZoneTime.FromUtcDateTime(System.DateTime).utcTime'></a>

`utcTime` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')

#### Returns
[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')