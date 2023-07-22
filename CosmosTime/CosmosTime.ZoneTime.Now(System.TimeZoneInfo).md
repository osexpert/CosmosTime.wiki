#### [CosmosTime](index 'index')
### [CosmosTime](CosmosTime 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime 'CosmosTime.ZoneTime')

## ZoneTime.Now(TimeZoneInfo) Method

Get Now in a zone (time will always be utc, but the offset captured will depend on the tz, and if ambigous, one will be chosen for you (standard time))

```csharp
public static CosmosTime.ZoneTime Now(System.TimeZoneInfo tz);
```
#### Parameters

<a name='CosmosTime.ZoneTime.Now(System.TimeZoneInfo).tz'></a>

`tz` [System.TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/System.TimeZoneInfo 'System.TimeZoneInfo')

#### Returns
[ZoneTime](CosmosTime.ZoneTime 'CosmosTime.ZoneTime')

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')

[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')