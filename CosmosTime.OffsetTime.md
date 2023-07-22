#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime')

## OffsetTime Struct

Store utc + offset

```csharp
public struct OffsetTime :
System.IEquatable<CosmosTime.OffsetTime>,
System.IComparable<CosmosTime.OffsetTime>,
System.IComparable
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[OffsetTime](CosmosTime.OffsetTime.md 'CosmosTime.OffsetTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')

| Constructors | |
| :--- | :--- |
| [OffsetTime(UtcTime, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(CosmosTime.UtcTime,System.TimeSpan).md 'CosmosTime.OffsetTime.OffsetTime(CosmosTime.UtcTime, System.TimeSpan)') | offsetMinutes: utc+offsetMinutes=local |
| [OffsetTime(int, int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,int,System.TimeZoneInfo).md 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time |
| [OffsetTime(int, int, int, int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,int,int,int,System.TimeZoneInfo).md 'CosmosTime.OffsetTime.OffsetTime(int, int, int, int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time |
| [OffsetTime(int, int, int, TimeZoneInfo)](CosmosTime.OffsetTime.OffsetTime(int,int,int,System.TimeZoneInfo).md 'CosmosTime.OffsetTime.OffsetTime(int, int, int, System.TimeZoneInfo)') | year, month, day, etc. in Clock time |
| [OffsetTime(long, TimeSpan)](CosmosTime.OffsetTime.OffsetTime(long,System.TimeSpan).md 'CosmosTime.OffsetTime.OffsetTime(long, System.TimeSpan)') | ticks in Clock time |

| Fields | |
| :--- | :--- |
| [MaxValue](CosmosTime.OffsetTime.MaxValue.md 'CosmosTime.OffsetTime.MaxValue') | TODO |
| [MinValue](CosmosTime.OffsetTime.MinValue.md 'CosmosTime.OffsetTime.MinValue') | TODO |

| Properties | |
| :--- | :--- |
| [ClockDateTime](CosmosTime.OffsetTime.ClockDateTime.md 'CosmosTime.OffsetTime.ClockDateTime') | UtcTime + Offset = Clock Time<br/>Unspecified Kind. |
| [Date](CosmosTime.OffsetTime.Date.md 'CosmosTime.OffsetTime.Date') | clock time's Date |
| [LocalNow](CosmosTime.OffsetTime.LocalNow.md 'CosmosTime.OffsetTime.LocalNow') | Will capture Utc time + local offset to utc<br/>It make little sense to call this on a server, it will capture the server offset to utc, and that make little sense.<br/>Same as Now(TimeZoneInfo.Local) |
| [Offset](CosmosTime.OffsetTime.Offset.md 'CosmosTime.OffsetTime.Offset') | Offset from Utc |
| [Ticks](CosmosTime.OffsetTime.Ticks.md 'CosmosTime.OffsetTime.Ticks') | Ticks in clock time<br/>If you need Tick in Utc, use UtcTime.Ticks |
| [TimeOfDay](CosmosTime.OffsetTime.TimeOfDay.md 'CosmosTime.OffsetTime.TimeOfDay') | clock time's TimeOfDay |
| [UtcDateTime](CosmosTime.OffsetTime.UtcDateTime.md 'CosmosTime.OffsetTime.UtcDateTime') | Utc Kind |
| [UtcNow](CosmosTime.OffsetTime.UtcNow.md 'CosmosTime.OffsetTime.UtcNow') | An UtcOffsetTime with utc time without offset (no time zone info)<br/>Same as Now(TimeZoneInfo.Utc) |
| [UtcTime](CosmosTime.OffsetTime.UtcTime.md 'CosmosTime.OffsetTime.UtcTime') | TODO |

| Methods | |
| :--- | :--- |
| [AddTicks(long)](CosmosTime.OffsetTime.AddTicks(long).md 'CosmosTime.OffsetTime.AddTicks(long)') | Add ticks |
| [CompareTo(OffsetTime)](CosmosTime.OffsetTime.CompareTo(CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.CompareTo(CosmosTime.OffsetTime)') | TODO |
| [Equals(OffsetTime)](CosmosTime.OffsetTime.Equals(CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.Equals(CosmosTime.OffsetTime)') | Equal if the Utc time is equal.<br/>So there can be two OffsetTime's with same Utc time but different Offsets, and they will be equal. |
| [Equals(object)](CosmosTime.OffsetTime.Equals(object).md 'CosmosTime.OffsetTime.Equals(object)') | Indicates whether this instance and a specified object are equal. |
| [FromLocalDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromLocalDateTime(System.DateTime,System.TimeSpan).md 'CosmosTime.OffsetTime.FromLocalDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [FromUnspecifiedDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromUnspecifiedDateTime(System.DateTime,System.TimeSpan).md 'CosmosTime.OffsetTime.FromUnspecifiedDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [FromUtcDateTime(DateTime, TimeSpan)](CosmosTime.OffsetTime.FromUtcDateTime(System.DateTime,System.TimeSpan).md 'CosmosTime.OffsetTime.FromUtcDateTime(System.DateTime, System.TimeSpan)') | TODO |
| [GetHashCode()](CosmosTime.OffsetTime.GetHashCode().md 'CosmosTime.OffsetTime.GetHashCode()') | Returns the hash code for this instance. |
| [Now(TimeZoneInfo)](CosmosTime.OffsetTime.Now(System.TimeZoneInfo).md 'CosmosTime.OffsetTime.Now(System.TimeZoneInfo)') | Get Now in a zone (time will always be utc, but the offset captured will depend on the tz) |
| [Parse(string)](CosmosTime.OffsetTime.Parse(string).md 'CosmosTime.OffsetTime.Parse(string)') | Parse ISO formats:<br/>{time}Z<br/>{time}+|-{offset} |
| [ParseCosmosDb(string, TimeSpan)](CosmosTime.OffsetTime.ParseCosmosDb(string,System.TimeSpan).md 'CosmosTime.OffsetTime.ParseCosmosDb(string, System.TimeSpan)') | Parse fixed length utc (28 chars, ends with Z) |
| [ToDateTimeOffset()](CosmosTime.OffsetTime.ToDateTimeOffset().md 'CosmosTime.OffsetTime.ToDateTimeOffset()') | Returns DateTimeOffset... |
| [ToString()](CosmosTime.OffsetTime.ToString().md 'CosmosTime.OffsetTime.ToString()') | Iso format.<br/>{local}+|-{offset} |
| [TryParse(string, OffsetTime)](CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.TryParse(string, CosmosTime.OffsetTime)') | Parse ISO formats:<br/>"{time}Z"<br/>"{time}{offset}" |
| [TryParse(string, OffsetTime, Func&lt;DateTimeOffset,TimeSpan&gt;)](CosmosTime.OffsetTime.TryParse(string,CosmosTime.OffsetTime,System.Func_System.DateTimeOffset,System.TimeSpan_).md 'CosmosTime.OffsetTime.TryParse(string, CosmosTime.OffsetTime, System.Func<System.DateTimeOffset,System.TimeSpan>)') | Parse ISO formats:<br/>"{time}Z"<br/>"{time}{offset}"<br/>"{time}" (tzIfUnspecified will be called) |

| Operators | |
| :--- | :--- |
| [operator +(OffsetTime, TimeSpan)](CosmosTime.OffsetTime.op_Addition(CosmosTime.OffsetTime,System.TimeSpan).md 'CosmosTime.OffsetTime.op_Addition(CosmosTime.OffsetTime, System.TimeSpan)') | TODO |
| [operator ==(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Equality(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_Equality(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &gt;(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_GreaterThan(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_GreaterThan(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &gt;=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_GreaterThanOrEqual(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_GreaterThanOrEqual(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator !=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Inequality(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_Inequality(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &lt;(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_LessThan(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_LessThan(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator &lt;=(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_LessThanOrEqual(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_LessThanOrEqual(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator -(OffsetTime, OffsetTime)](CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime,CosmosTime.OffsetTime).md 'CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime, CosmosTime.OffsetTime)') | TODO |
| [operator -(OffsetTime, TimeSpan)](CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime,System.TimeSpan).md 'CosmosTime.OffsetTime.op_Subtraction(CosmosTime.OffsetTime, System.TimeSpan)') | TODO |
