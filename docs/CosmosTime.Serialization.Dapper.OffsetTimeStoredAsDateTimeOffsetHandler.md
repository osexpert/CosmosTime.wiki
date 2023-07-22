### [CosmosTime.Serialization.Dapper](CosmosTime.Serialization.Dapper.md 'CosmosTime.Serialization.Dapper')

## OffsetTimeStoredAsDateTimeOffsetHandler Class

How to use: add to top of Program.cs:  
  
https://stackoverflow.com/questions/12510299/get-datetime-as-utc-with-dapper  
  
SqlMapper.AddTypeHandler(typeof(UtcTime), new UtcOffsetTimeStoredAsDateTimeOffsetHandler());

```csharp
public class OffsetTimeStoredAsDateTimeOffsetHandler
```

Inheritance [Dapper.TypeHandler](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TypeHandler 'Dapper.TypeHandler') &#129106; OffsetTimeStoredAsDateTimeOffsetHandler