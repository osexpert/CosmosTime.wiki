#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')

## UtcTime.TryParse(string, UtcTime) Method

Parse any Iso time in utc or local[+-]offset. Example:  
  
2020-01-01Z  
  
2020-01-01T12:12:12Z  
  
2020-01-01T12:12:12.123Z  
  
2020-01-01T12:12:12.123+00:30  
  
Time without zone can not be parsed. Example:  
  
2020-01-01T12:12:12.123

```csharp
public static bool TryParse(string str, out CosmosTime.UtcTime utc);
```
#### Parameters

<a name='CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime).str'></a>

`str` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime).utc'></a>

`utc` [UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')