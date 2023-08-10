## CosmosTime.Serialization.JsonNet Namespace

| Classes | |
| :--- | :--- |
| [OffsetTimeCosmosDbJsonConverter](CosmosTime.Serialization.JsonNet.OffsetTimeCosmosDbJsonConverter 'CosmosTime.Serialization.JsonNet.OffsetTimeCosmosDbJsonConverter') | Format\parse composite format <br/>{ <br/>  "timeUtc": "yyyy-MM-ddTHH:mm:ss.fffffffZ", // fixed length utc<br/>  "offsetMinutes": -30<br/>} |
| [UtcTimeCosmosDbJsonConverter](CosmosTime.Serialization.JsonNet.UtcTimeCosmosDbJsonConverter 'CosmosTime.Serialization.JsonNet.UtcTimeCosmosDbJsonConverter') | Format\parse fixed length utc "yyyy-MM-ddTHH:mm:ss.fffffffZ" |
| [ZoneTimeCosmosDbJsonConverter](CosmosTime.Serialization.JsonNet.ZoneTimeCosmosDbJsonConverter 'CosmosTime.Serialization.JsonNet.ZoneTimeCosmosDbJsonConverter') | Format\parse composite format <br/>{ <br/>  "timeUtc": "yyyy-MM-ddTHH:mm:ss.fffffffZ", // fixed length utc<br/>  "offsetMinutes": -30,<br/>  "tzIana": "Europe/Berlin"<br/>} |
