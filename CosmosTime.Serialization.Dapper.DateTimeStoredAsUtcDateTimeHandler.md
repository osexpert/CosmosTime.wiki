### [CosmosTime.Serialization.Dapper](CosmosTime.Serialization.Dapper.md 'CosmosTime.Serialization.Dapper')

## DateTimeStoredAsUtcDateTimeHandler Class

How to use: add to top of Program.cs:  
  
https://stackoverflow.com/questions/12510299/get-datetime-as-utc-with-dapper  
  
SqlMapper.RemoveTypeMap(typeof(DateTime));  
SqlMapper.AddTypeHandler(typeof(DateTime), new DateTimeStoredAsDateTimeInUtcHandler());

```csharp
public class DateTimeStoredAsUtcDateTimeHandler
```

Inheritance [Dapper.TypeHandler](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TypeHandler 'Dapper.TypeHandler') &#129106; DateTimeStoredAsUtcDateTimeHandler