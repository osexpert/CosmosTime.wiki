#### [CosmosTime](index 'index')
### [CosmosTime](CosmosTime 'CosmosTime')

## OffsetTime Struct

Store utc + offset

```csharp
public struct OffsetTime :
System.IEquatable<CosmosTime.OffsetTime>,
System.IComparable<CosmosTime.OffsetTime>,
System.IComparable
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[OffsetTime](CosmosTime.OffsetTime 'CosmosTime.OffsetTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[OffsetTime](CosmosTime.OffsetTime 'CosmosTime.OffsetTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')

| Constructors | |
| :--- | :--- |
| [OffsetTime(UtcTime, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(CosmosTime.UtcTime,System.TimeSpan) 'CosmosTime.OffsetTime.OffsetTime(CosmosTime.UtcTime, System.TimeSpan)') | offsetMinutes: utc+offsetMinutes=local |
| [OffsetTime(int, int, int, int, int, int, int, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,int,System.TimeSpan) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, int, System.TimeSpan)') | year, month, day, etc. in Clock time |
| [OffsetTime(int, int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,int,System.TimeZoneInfo) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time<br/>Will pick the offset from the tz |
| [OffsetTime(int, int, int, int, int, int, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,System.TimeSpan) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, System.TimeSpan)') | year, month, day, etc. in Clock time |
| [OffsetTime(int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,System.TimeZoneInfo) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time<br/>Will pick the offset from the tz |
| [OffsetTime(int, int, int, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(int,int,int,System.TimeSpan) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, System.TimeSpan)') | year, month, day, etc. in Clock time |
| [OffsetTime(int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,System.TimeZoneInfo) 'CosmosTime.OffsetTime.OffsetTime(int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time<br/>Will pick the offset from the tz |
| [OffsetTime(long, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(long,System.TimeSpan) 'CosmosTime.OffsetTime.OffsetTime(long, System.TimeSpan)') | ticks in Clock time |

| Fields | |
| :--- | :--- |
| [MaxValue](CosmosTime.OffsetTime.MaxValue 'CosmosTime.OffsetTime.MaxValue') | TODO |
| [MinValue](CosmosTime.OffsetTime.MinValue 'CosmosTime.OffsetTime.MinValue') | TODO |

| Properties | |
| :--- | :--- |
| [ClockDateTime](CosmosTime.OffsetTime.ClockDateTime 'CosmosTime.OffsetTime.ClockDateTime') | UtcTime + Offset = Clock Time<br/>Unspecified Kind. |
| [Date](CosmosTime.OffsetTime.Date 'CosmosTime.OffsetTime.Date') | clock time's Date |
| [LocalNow](CosmosTime.OffsetTime.LocalNow 'CosmosTime.OffsetTime.LocalNow') | Will capture Utc time + local offset to utc<br/>It make little sense to call this on a server, it will capture the server offset to utc, and that make little sense.<br/>Same as Now(TimeZoneInfo.Local) |
| [Offset](CosmosTime.OffsetTime.Offset 'CosmosTime.OffsetTime.Offset') | Offset from Utc |
| [Ticks](CosmosTime.OffsetTime.Ticks 'CosmosTime.OffsetTime.Ticks') | Ticks in clock time<br/>If you need Tick in Utc, use UtcTime.Ticks |
| [TimeOfDay](CosmosTime.OffsetTime.TimeOfDay 'CosmosTime.OffsetTime.TimeOfDay') | clock time's TimeOfDay |
| [UtcDateTime](CosmosTime.OffsetTime.UtcDateTime 'CosmosTime.OffsetTime.UtcDateTime') | Utc Kind |
| [UtcNow](CosmosTime.OffsetTime.UtcNow 'CosmosTime.OffsetTime.UtcNow') | An UtcOffsetTime with utc time without offset (no time zone info)<br/>Same as Now(TimeZoneInfo.Utc) |
| [UtcTime](CosmosTime.OffsetTime.UtcTime 'CosmosTime.OffsetTime.UtcTime') | TODO |

| Methods | |
| :--- | :--- |
| [Add(TimeSpan)](CosmosTime.OffsetTime.Add(System.TimeSpan) 'CosmosTime.OffsetTime.Add(System.TimeSpan)') | |
| [AddTicks(long)](CosmosTime.OffsetTime.AddTicks(long) 'CosmosTime.OffsetTime.AddTicks(long)') | Add ticks |
| [CompareTo(OffsetTime)](CosmosTime.OffsetTime.CompareTo(CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.CompareTo(CosmosTime.OffsetTime)') | TODO |
| [Equals(OffsetTime)](CosmosTime.OffsetTime.Equals(CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.Equals(CosmosTime.OffsetTime)') | Equal if the Utc time is equal.<br/>So there can be two OffsetTime's with same Utc time but different Offsets, and they will be equal. |
| [Equals(object)](CosmosTime.OffsetTime.Equals(object) 'CosmosTime.OffsetTime.Equals(object)') | Indicates whether this instance and a specified object are equal. |
| [EqualsExact(OffsetTime)](CosmosTime.OffsetTime.EqualsExact(CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.EqualsExact(CosmosTime.OffsetTime)') | Also check that offset is the same |
| [FromLocalDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromLocalDateTime(System.DateTime,System.TimeSpan) 'CosmosTime.OffsetTime.FromLocalDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [FromUnspecifiedDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromUnspecifiedDateTime(System.DateTime,System.TimeSpan) 'CosmosTime.OffsetTime.FromUnspecifiedDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [FromUtcDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromUtcDateTime(System.DateTime,System.TimeSpan) 'CosmosTime.OffsetTime.FromUtcDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [GetHashCode()](CosmosTime.OffsetTime.GetHashCode() 'CosmosTime.OffsetTime.GetHashCode()') | Returns the hash code for this instance. |
| [Now(TimeZoneInfo)](CosmosTime.OffsetTime.Now(System.TimeZoneInfo) 'CosmosTime.OffsetTime.Now(System.TimeZoneInfo)') | Get Now in a zone (time will always be utc, but the offset captured will depend on the tz) |
| [Parse(string)](CosmosTime.OffsetTime.Parse(string) 'CosmosTime.OffsetTime.Parse(string)') | Parse ISO formats:<br/>{time}Z<br/>{time}+|-{offset} |
| [ParseCosmosDb(string, TimeSpan)](CosmosTime.OffsetTime.ParseCosmosDb(string,System.TimeSpan) 'CosmosTime.OffsetTime.ParseCosmosDb(string, System.TimeSpan)') | Parse fixed length utc (28 chars, ends with Z) |
| [ToDateTimeOffset()](CosmosTime.OffsetTime.ToDateTimeOffset() 'CosmosTime.OffsetTime.ToDateTimeOffset()') | Returns DateTimeOffset... |
| [ToString()](CosmosTime.OffsetTime.ToString() 'CosmosTime.OffsetTime.ToString()') | Iso format.<br/>{local}+|-{offset} |
| [TryParse(string, OffsetTime)](CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.TryParse(string, CosmosTime.OffsetTime)') | Parse ISO formats:<br/>"{time}Z"<br/>"{time}{offset}" |
| [TryParse(string, OffsetTime, Func&lt;DateTimeOffset,TimeSpan&gt;)](CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime,System.Func_System.DateTimeOffset,System.TimeSpan_) 'CosmosTime.OffsetTime.TryParse(string, CosmosTime.OffsetTime, System.Func<System.DateTimeOffset,System.TimeSpan>)') | Parse ISO formats:<br/>"{time}Z"<br/>"{time}{offset}"<br/>"{time}" (tzIfUnspecified will be called) |

| Operators | |
| :--- | :--- |
| [operator +(OffsetTime, TimeSpan)](CosmosTime.OffsetTime.op_Addition(CosmosTime.OffsetTime,System.TimeSpan) 'CosmosTime.OffsetTime.op_Addition(CosmosTime.OffsetTime, System.TimeSpan)') | TODO |
| [operator ==(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Equality(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_Equality(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &gt;(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_GreaterThan(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_GreaterThan(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &gt;=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_GreaterThanOrEqual(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_GreaterThanOrEqual(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator !=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Inequality(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_Inequality(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &lt;(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_LessThan(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_LessThan(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &lt;=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_LessThanOrEqual(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_LessThanOrEqual(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator -(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime,CosmosTime.OffsetTime) 'CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator -(OffsetTime, TimeSpan)](CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime,System.TimeSpan) 'CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime, System.TimeSpan)') | TODO |
