## CosmosTime.Serialization.SystemTextJson Namespace

| Classes | |
| :--- | :--- |
| [OffsetTimeCosmosDbJsonConverter](CosmosTime.Serialization.SystemTextJson.OffsetTimeCosmosDbJsonConverter 'CosmosTime.Serialization.SystemTextJson.OffsetTimeCosmosDbJsonConverter') | Format\parse composite format <br/>{ <br/>  "timeUtc": "yyyy-MM-ddTHH:mm:ss.fffffffZ", // fixed length utc<br/>  "offsetMinutes": -30<br/>} |
| [UtcTimeCosmosDbJsonConverter](CosmosTime.Serialization.SystemTextJson.UtcTimeCosmosDbJsonConverter 'CosmosTime.Serialization.SystemTextJson.UtcTimeCosmosDbJsonConverter') | Format\parse fixed length utc "yyyy-MM-ddTHH:mm:ss.fffffffZ" |
| [ZoneTimeCosmosDbJsonConverter](CosmosTime.Serialization.SystemTextJson.ZoneTimeCosmosDbJsonConverter 'CosmosTime.Serialization.SystemTextJson.ZoneTimeCosmosDbJsonConverter') | Format\parse composite format <br/>{ <br/>  "timeUtc": "yyyy-MM-ddTHH:mm:ss.fffffffZ", // fixed length utc<br/>  "offsetMinutes": -30,<br/>  "tzIana": "Europe/Berlin"<br/>} |
