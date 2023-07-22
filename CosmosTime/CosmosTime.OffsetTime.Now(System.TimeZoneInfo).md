#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

## OffsetTime.Now(TimeZoneInfo) Method

Get Now in a zone (time will always be utc, but the offset captured will depend on the tz)

```csharp
public static CosmosTime.OffsetTime Now(System.TimeZoneInfo tz);
```
#### Parameters

<a name='CosmosTime.OffsetTime.Now(System.TimeZoneInfo).tz'></a>

`tz` [System.TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/System.TimeZoneInfo 'System.TimeZoneInfo')

#### Returns
[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')

[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')