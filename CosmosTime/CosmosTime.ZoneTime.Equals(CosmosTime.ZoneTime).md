#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime.Equals(ZoneTime) Method

Equal if the Utc time is equal.  
The offset is ignored, it is only used to make local times.  
The tz is ignored, Utc is valid on its own

```csharp
public bool Equals(CosmosTime.ZoneTime other);
```
#### Parameters

<a name='CosmosTime.ZoneTime.Equals(CosmosTime.ZoneTime).other'></a>

`other` [ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')