#### [CosmosTime](index.md 'index')

## CosmosTime Namespace

| Classes | |
| :--- | :--- |
| [ClockTimeTypeConverter](CosmosTime.ClockTimeTypeConverter.md 'CosmosTime.ClockTimeTypeConverter') | Format\parse variable length format |
| [CosmosTimeExtensions](CosmosTime.CosmosTimeExtensions.md 'CosmosTime.CosmosTimeExtensions') | TODO |
| [OffsetTimeTypeConverter](CosmosTime.OffsetTimeTypeConverter.md 'CosmosTime.OffsetTimeTypeConverter') | Format\parse variable length format |
| [Shared](CosmosTime.Shared.md 'CosmosTime.Shared') | TODO |
| [UtcTimeTypeConverter](CosmosTime.UtcTimeTypeConverter.md 'CosmosTime.UtcTimeTypeConverter') | Format\parse variable length format |
| [ZoneTimeTypeConverter](CosmosTime.ZoneTimeTypeConverter.md 'CosmosTime.ZoneTimeTypeConverter') | Format\parse variable length format |

| Structs | |
| :--- | :--- |
| [ClockTime](CosmosTime.ClockTime.md 'CosmosTime.ClockTime') | The time as you see on the clock:-)<br/>No info about time zone or anything.<br/>No context.<br/>Backed by a DateTime of Unspecified kind. |
| [IsoWeek](CosmosTime.IsoWeek.md 'CosmosTime.IsoWeek') | Represent an ISO week that starts on monday |
| [OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime') | Store utc + offset |
| [UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime') | TODO |
| [ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime') | Store utc + offset + tz<br/>If storing a clock time in the future and the tz-database changes, the clock time may be wrong since we calculate clock time from utc.<br/>tz-database changes: updated regularly, so for utc time in the future, we can't know for sure what the offset will be in a zone.<br/>I guess if we wanted a struct with focus on clock times, and where the utc\global time would change in the future, if tz-db changes,<br/>then would need eg. ClockZoneTime (clock_time + offset + tz) |
