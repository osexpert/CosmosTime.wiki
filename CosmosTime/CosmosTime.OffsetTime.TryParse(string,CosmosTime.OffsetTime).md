#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

## OffsetTime.TryParse(string, OffsetTime) Method

Parse ISO formats:  
"{time}Z"  
"{time}{offset}"

```csharp
public static bool TryParse(string utcOffsetString, out CosmosTime.OffsetTime uo);
```
#### Parameters

<a name='CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime).utcOffsetString'></a>

`utcOffsetString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime).uo'></a>

`uo` [OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')