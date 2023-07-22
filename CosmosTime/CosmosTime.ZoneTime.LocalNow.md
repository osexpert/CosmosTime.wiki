#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime.LocalNow Property

Will capture Utc time + local offset to utc  
It make little sense to call this on a server, it will capture the server offset to utc, and that make little sense.  
Same as Now(TimeZoneInfo.Local)

```csharp
public static CosmosTime.ZoneTime LocalNow { get; }
```

#### Property Value
[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')