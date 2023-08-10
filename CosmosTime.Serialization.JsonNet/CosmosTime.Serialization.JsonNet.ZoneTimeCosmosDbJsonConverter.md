### [CosmosTime.Serialization.JsonNet](CosmosTime.Serialization.JsonNet 'CosmosTime.Serialization.JsonNet')

## ZoneTimeCosmosDbJsonConverter Class

Format\parse composite format   
{   
  "timeUtc": "yyyy-MM-ddTHH:mm:ss.fffffffZ", // fixed length utc  
  "offsetMinutes": -30,  
  "tzIana": "Europe/Berlin"  
}

```csharp
public class ZoneTimeCosmosDbJsonConverter : Newtonsoft.Json.JsonConverter<CosmosTime.ZoneTime>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Newtonsoft.Json.JsonConverter](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter 'Newtonsoft.Json.JsonConverter') &#129106; [Newtonsoft.Json.JsonConverter&lt;](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter-1 'Newtonsoft.Json.JsonConverter`1')[CosmosTime.ZoneTime](https://docs.microsoft.com/en-us/dotnet/api/CosmosTime.ZoneTime 'CosmosTime.ZoneTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter-1 'Newtonsoft.Json.JsonConverter`1') &#129106; ZoneTimeCosmosDbJsonConverter

| Constructors | |
| :--- | :--- |
| [ZoneTimeCosmosDbJsonConverter(string, string, string)](CosmosTime.Serialization.JsonNet.ZoneTimeCosmosDbJsonConverter.ZoneTimeCosmosDbJsonConverter(string,string,string) 'CosmosTime.Serialization.JsonNet.ZoneTimeCosmosDbJsonConverter.ZoneTimeCosmosDbJsonConverter(string, string, string)') | TODO |
