#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

## OffsetTime.LocalNow Property

Will capture Utc time + local offset to utc  
It make little sense to call this on a server, it will capture the server offset to utc, and that make little sense.  
Same as Now(TimeZoneInfo.Local)

```csharp
public static CosmosTime.OffsetTime LocalNow { get; }
```

#### Property Value
[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')