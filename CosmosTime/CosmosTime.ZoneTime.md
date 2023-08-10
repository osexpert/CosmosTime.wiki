#### [CosmosTime](index 'index')
### [CosmosTime](CosmosTime 'CosmosTime')

## ZoneTime Struct

Store utc + offset + tz  
  
If storing a clock time in the future and the tz-database changes, the clock time may be wrong since we calculate clock time from utc.  
tz-database changes: updated regularly, so for utc time in the future, we can't know for sure what the offset will be in a zone.  
I guess if we wanted a struct with focus on clock times, and where the utc\global time would change in the future, if tz-db changes,  
then would need eg. ClockZoneTime (clock_time + offset + tz)

```csharp
public struct ZoneTime :
System.IEquatable<CosmosTime.ZoneTime>,
System.IComparable<CosmosTime.ZoneTime>,
System.IComparable
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ZoneTime](CosmosTime.ZoneTime 'CosmosTime.ZoneTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[ZoneTime](CosmosTime.ZoneTime 'CosmosTime.ZoneTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')

| Constructors | |
| :--- | :--- |
| [ZoneTime(ClockTime, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime, System.TimeZoneInfo)') | Uses default offset (standard time offset) in case of ambigous time. |
| [ZoneTime(ClockTime, TimeZoneInfo, TimeSpan)](CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime,System.TimeZoneInfo,System.TimeSpan) 'CosmosTime.ZoneTime.ZoneTime(CosmosTime.ClockTime, System.TimeZoneInfo, System.TimeSpan)') | Can specift offset here to choose correct offset in case of ambigous time.<br/><br/>TODO: could have had a callback...so only need to specify offset if ambigous? |
| [ZoneTime(OffsetTime, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(CosmosTime.OffsetTime,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(CosmosTime.OffsetTime, System.TimeZoneInfo)') | TODO |
| [ZoneTime(UtcTime, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(CosmosTime.UtcTime,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(CosmosTime.UtcTime, System.TimeZoneInfo)') | TODO |
| [ZoneTime(int, int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(int,int,int,int,int,int,int,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Zone time |
| [ZoneTime(int, int, int, int, int, int, int, TimeZoneInfo, TimeSpan)](CosmosTime.ZoneTime.ZoneTime(int,int,int,int,int,int,int,System.TimeZoneInfo,System.TimeSpan) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, int, int, int, int, System.TimeZoneInfo, System.TimeSpan)') | year, month, day, etc. in Zone time<br/>Both tz and offset? Yes, in case you want to choose offset if ambigous time (or you simply know it up front) |
| [ZoneTime(int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(int,int,int,int,int,int,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Zone time |
| [ZoneTime(int, int, int, int, int, int, TimeZoneInfo, TimeSpan)](CosmosTime.ZoneTime.ZoneTime(int,int,int,int,int,int,System.TimeZoneInfo,System.TimeSpan) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, int, int, int, System.TimeZoneInfo, System.TimeSpan)') | year, month, day, etc. in Clock time<br/>Both tz and offset? Yes, in case you want to choose offset if ambigous time (or you simply know it up front) |
| [ZoneTime(int, int, int, TimeZoneInfo)](CosmosTime.ZoneTime.ZoneTime(int,int,int,System.TimeZoneInfo) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Zone time |
| [ZoneTime(int, int, int, TimeZoneInfo, TimeSpan)](CosmosTime.ZoneTime.ZoneTime(int,int,int,System.TimeZoneInfo,System.TimeSpan) 'CosmosTime.ZoneTime.ZoneTime(int, int, int, System.TimeZoneInfo, System.TimeSpan)') | year, month, day, etc. in Zone time<br/>Both tz and offset? Yes, in case you want to choose offset if ambigous time (or you simply know it up front) |

| Properties | |
| :--- | :--- |
| [Date](CosmosTime.ZoneTime.Date 'CosmosTime.ZoneTime.Date') | Date in Clock time |
| [LocalNow](CosmosTime.ZoneTime.LocalNow 'CosmosTime.ZoneTime.LocalNow') | Will capture Utc time + local offset to utc<br/>It make little sense to call this on a server, it will capture the server offset to utc, and that make little sense.<br/>Same as Now(TimeZoneInfo.Local) |
| [OffsetTime](CosmosTime.ZoneTime.OffsetTime 'CosmosTime.ZoneTime.OffsetTime') | TODO |
| [Ticks](CosmosTime.ZoneTime.Ticks 'CosmosTime.ZoneTime.Ticks') | Ticks in Clock time |
| [TimeOfDay](CosmosTime.ZoneTime.TimeOfDay 'CosmosTime.ZoneTime.TimeOfDay') | TimeOfDay in Clock time |
| [UtcNow](CosmosTime.ZoneTime.UtcNow 'CosmosTime.ZoneTime.UtcNow') | An UtcOffsetTime with utc time without offset (no time zone info)<br/>Same as Now(TimeZoneInfo.Utc) |
| [Zone](CosmosTime.ZoneTime.Zone 'CosmosTime.ZoneTime.Zone') | TODO |

| Methods | |
| :--- | :--- |
| [AddClock(TimeSpan)](CosmosTime.ZoneTime.AddClock(System.TimeSpan) 'CosmosTime.ZoneTime.AddClock(System.TimeSpan)') | TODO |
| [AddClockDays(double)](CosmosTime.ZoneTime.AddClockDays(double) 'CosmosTime.ZoneTime.AddClockDays(double)') | TODO |
| [AddClockHours(double)](CosmosTime.ZoneTime.AddClockHours(double) 'CosmosTime.ZoneTime.AddClockHours(double)') | TODO |
| [AddClockMinutes(double)](CosmosTime.ZoneTime.AddClockMinutes(double) 'CosmosTime.ZoneTime.AddClockMinutes(double)') | TODO |
| [AddClockSeconds(double)](CosmosTime.ZoneTime.AddClockSeconds(double) 'CosmosTime.ZoneTime.AddClockSeconds(double)') | TODO |
| [AddClockTicks(long)](CosmosTime.ZoneTime.AddClockTicks(long) 'CosmosTime.ZoneTime.AddClockTicks(long)') | TODO |
| [AddUtc(TimeSpan)](CosmosTime.ZoneTime.AddUtc(System.TimeSpan) 'CosmosTime.ZoneTime.AddUtc(System.TimeSpan)') | TODO |
| [AddUtcHours(double)](CosmosTime.ZoneTime.AddUtcHours(double) 'CosmosTime.ZoneTime.AddUtcHours(double)') | TODO |
| [AddUtcMinutes(double)](CosmosTime.ZoneTime.AddUtcMinutes(double) 'CosmosTime.ZoneTime.AddUtcMinutes(double)') | TODO |
| [AddUtcSeconds(double)](CosmosTime.ZoneTime.AddUtcSeconds(double) 'CosmosTime.ZoneTime.AddUtcSeconds(double)') | TODO |
| [AddUtcTicks(long)](CosmosTime.ZoneTime.AddUtcTicks(long) 'CosmosTime.ZoneTime.AddUtcTicks(long)') | TODO |
| [CompareTo(ZoneTime)](CosmosTime.ZoneTime.CompareTo(CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.CompareTo(CosmosTime.ZoneTime)') | TODO |
| [Equals(ZoneTime)](CosmosTime.ZoneTime.Equals(CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.Equals(CosmosTime.ZoneTime)') | Equal if the Utc time is equal.<br/>The offset is ignored, it is only used to make local times.<br/>The tz is ignored, Utc is valid on its own |
| [Equals(object)](CosmosTime.ZoneTime.Equals(object) 'CosmosTime.ZoneTime.Equals(object)') | TODO |
| [EqualsExact(ZoneTime)](CosmosTime.ZoneTime.EqualsExact(CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.EqualsExact(CosmosTime.ZoneTime)') | Also check that offset and zone is the same |
| [FromLocalDateTime(DateTime)](CosmosTime.ZoneTime.FromLocalDateTime(System.DateTime) 'CosmosTime.ZoneTime.FromLocalDateTime(System.DateTime)') | TODO |
| [FromUnspecifiedDateTime(DateTime, TimeZoneInfo)](CosmosTime.ZoneTime.FromUnspecifiedDateTime(System.DateTime,System.TimeZoneInfo) 'CosmosTime.ZoneTime.FromUnspecifiedDateTime(System.DateTime, System.TimeZoneInfo)') | TODO |
| [FromUtcDateTime(DateTime)](CosmosTime.ZoneTime.FromUtcDateTime(System.DateTime) 'CosmosTime.ZoneTime.FromUtcDateTime(System.DateTime)') | DateTime must be Kind.Utc, else will throw<br/>TODO: why not allow Local?? Does now. |
| [GetHashCode()](CosmosTime.ZoneTime.GetHashCode() 'CosmosTime.ZoneTime.GetHashCode()') | TODO |
| [Now(TimeZoneInfo)](CosmosTime.ZoneTime.Now(System.TimeZoneInfo) 'CosmosTime.ZoneTime.Now(System.TimeZoneInfo)') | Get Now in a zone (time will always be utc, but the offset captured will depend on the tz, and if ambigous, one will be chosen for you (standard time)) |
| [ParseCosmosDb(string, TimeSpan, string)](CosmosTime.ZoneTime.ParseCosmosDb(string,System.TimeSpan,string) 'CosmosTime.ZoneTime.ParseCosmosDb(string, System.TimeSpan, string)') | Parse fixed length utc time |
| [SubtractClock(ZoneTime)](CosmosTime.ZoneTime.SubtractClock(CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.SubtractClock(CosmosTime.ZoneTime)') | TODO |
| [SubtractClock(TimeSpan)](CosmosTime.ZoneTime.SubtractClock(System.TimeSpan) 'CosmosTime.ZoneTime.SubtractClock(System.TimeSpan)') | TODO |
| [SubtractUtc(ZoneTime)](CosmosTime.ZoneTime.SubtractUtc(CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.SubtractUtc(CosmosTime.ZoneTime)') | TODO |
| [SubtractUtc(TimeSpan)](CosmosTime.ZoneTime.SubtractUtc(System.TimeSpan) 'CosmosTime.ZoneTime.SubtractUtc(System.TimeSpan)') | TODO |
| [ToString()](CosmosTime.ZoneTime.ToString() 'CosmosTime.ZoneTime.ToString()') | Iso format: <br/>{time}+|-{offset}[{iana}]<br/>{utc_time}Z[{iana}]<br/>Examples:<br/>2020-01-20T04:05:06.007+01:00[Europe/Berlin]<br/>2020-01-20T04:05:06.007Z[Etc/UTC]<br/>Time is variable length (milliseconds) |
| [TryParse(string, ZoneTime, Func&lt;TimeSpan[],TimeSpan&gt;)](CosmosTime.ZoneTime.TryParse(string,CosmosTime.ZoneTime,System.Func_System.TimeSpan[],System.TimeSpan_) 'CosmosTime.ZoneTime.TryParse(string, CosmosTime.ZoneTime, System.Func<System.TimeSpan[],System.TimeSpan>)') | Supported directly:<br/><br/><br/>{time}Z[{tz}] -> {time}-00:00<br/><br/>{time}+|-{offset}[{tz}]" -> {time}[{tz}]<br/><br/>{time}[{tz}] -> {time}[{tz}]<br/><br/>TODO: can support more by supplying callbacks<br/>TODO: what if we do not want to choose in chooseOffsetIfAmbigous? Now we need to throw? Could we return a touple (TimeSpan, bool)? Or TimeSpan? (nullable?) |

| Operators | |
| :--- | :--- |
| [operator ==(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_Equality(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_Equality(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | Equality and ordering is always in Utc<br/>TODO |
| [operator &gt;(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_GreaterThan(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_GreaterThan(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | TODO |
| [operator &gt;=(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_GreaterThanOrEqual(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_GreaterThanOrEqual(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | TODO |
| [operator !=(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_Inequality(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_Inequality(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | TODO |
| [operator &lt;(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_LessThan(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_LessThan(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | TODO |
| [operator &lt;=(ZoneTime, ZoneTime)](CosmosTime.ZoneTime.op_LessThanOrEqual(CosmosTime.ZoneTime,CosmosTime.ZoneTime) 'CosmosTime.ZoneTime.op_LessThanOrEqual(CosmosTime.ZoneTime, CosmosTime.ZoneTime)') | TODO |
