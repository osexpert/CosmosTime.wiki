#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime')

## UtcTime Struct

TODO

```csharp
public struct UtcTime :
System.IEquatable<CosmosTime.UtcTime>,
System.IComparable<CosmosTime.UtcTime>,
System.IComparable
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')

| Constructors | |
| :--- | :--- |
| [UtcTime(int, int, int)](CosmosTime.UtcTime.UtcTime(int,int,int).md 'CosmosTime.UtcTime.UtcTime(int, int, int)') | year, month, day, etc. is time in Utc |
| [UtcTime(int, int, int, int, int, int)](CosmosTime.UtcTime.UtcTime(int,int,int,int,int,int).md 'CosmosTime.UtcTime.UtcTime(int, int, int, int, int, int)') | year, month, day, etc. is time in Utc |
| [UtcTime(int, int, int, int, int, int, int)](CosmosTime.UtcTime.UtcTime(int,int,int,int,int,int,int).md 'CosmosTime.UtcTime.UtcTime(int, int, int, int, int, int, int)') | year, month, day, etc. is time in Utc |

| Fields | |
| :--- | :--- |
| [MaxValue](CosmosTime.UtcTime.MaxValue.md 'CosmosTime.UtcTime.MaxValue') | Seems like a bug in DateTime: <br/>DateTime.MaxValue.ToUniversalTime().Ticks				  -> 3155378939999999999 // no...not UTC max (its lower)<br/>DateTimeOffset.MaxValue.Ticks							  -> 3155378975999999999 // correct<br/>new DateTime(0x2bca2875f4373fffL, DateTimeKind.Utc).Ticks -> 3155378975999999999 // correct |
| [MinValue](CosmosTime.UtcTime.MinValue.md 'CosmosTime.UtcTime.MinValue') | TODO |

| Properties | |
| :--- | :--- |
| [Date](CosmosTime.UtcTime.Date.md 'CosmosTime.UtcTime.Date') | Date in Utc |
| [Now](CosmosTime.UtcTime.Now.md 'CosmosTime.UtcTime.Now') | Now in Utc |
| [Ticks](CosmosTime.UtcTime.Ticks.md 'CosmosTime.UtcTime.Ticks') | Ticks in utc |
| [TimeOfDay](CosmosTime.UtcTime.TimeOfDay.md 'CosmosTime.UtcTime.TimeOfDay') | TimeOfDay in Utc |
| [UtcDateTime](CosmosTime.UtcTime.UtcDateTime.md 'CosmosTime.UtcTime.UtcDateTime') | Kind is always Utc<br/>Naming: DateTimeOffset has UtcDateTime and LocalDateTime, so follow same naming {kind}DateTime |

| Methods | |
| :--- | :--- |
| [AddDays(double)](CosmosTime.UtcTime.AddDays(double).md 'CosmosTime.UtcTime.AddDays(double)') | TODO |
| [AddHours(double)](CosmosTime.UtcTime.AddHours(double).md 'CosmosTime.UtcTime.AddHours(double)') | TODO |
| [AddMinutes(double)](CosmosTime.UtcTime.AddMinutes(double).md 'CosmosTime.UtcTime.AddMinutes(double)') | TODO |
| [AddSeconds(double)](CosmosTime.UtcTime.AddSeconds(double).md 'CosmosTime.UtcTime.AddSeconds(double)') | TODO |
| [CompareTo(UtcTime)](CosmosTime.UtcTime.CompareTo(CosmosTime.UtcTime).md 'CosmosTime.UtcTime.CompareTo(CosmosTime.UtcTime)') | TODO |
| [Equals(UtcTime)](CosmosTime.UtcTime.Equals(CosmosTime.UtcTime).md 'CosmosTime.UtcTime.Equals(CosmosTime.UtcTime)') | TODO<br/>kind of both is utc |
| [Equals(object)](CosmosTime.UtcTime.Equals(object).md 'CosmosTime.UtcTime.Equals(object)') | TODO |
| [FromLocalDateTime(DateTime)](CosmosTime.UtcTime.FromLocalDateTime(System.DateTime).md 'CosmosTime.UtcTime.FromLocalDateTime(System.DateTime)') | DateTime must be Local, else will throw |
| [FromUnspecifiedDateTime(DateTime, TimeSpan)](CosmosTime.UtcTime.FromUnspecifiedDateTime(System.DateTime,System.TimeSpan).md 'CosmosTime.UtcTime.FromUnspecifiedDateTime(System.DateTime, System.TimeSpan)') | Offset is only used if Kind is Unspecified |
| [FromUnspecifiedDateTime(DateTime, TimeZoneInfo)](CosmosTime.UtcTime.FromUnspecifiedDateTime(System.DateTime,System.TimeZoneInfo).md 'CosmosTime.UtcTime.FromUnspecifiedDateTime(System.DateTime, System.TimeZoneInfo)') | TODO |
| [FromUtcDateTime(DateTime)](CosmosTime.UtcTime.FromUtcDateTime(System.DateTime).md 'CosmosTime.UtcTime.FromUtcDateTime(System.DateTime)') | DateTime must be Kind Utc, else will throw |
| [GetHashCode()](CosmosTime.UtcTime.GetHashCode().md 'CosmosTime.UtcTime.GetHashCode()') | Returns the hash code for this instance. |
| [Parse(string)](CosmosTime.UtcTime.Parse(string).md 'CosmosTime.UtcTime.Parse(string)') | Only allows {utc}Z or {local}[+-]{offset} |
| [Parse(string, Func&lt;DateTimeOffset,TimeSpan&gt;)](CosmosTime.UtcTime.Parse(string,System.Func_System.DateTimeOffset,System.TimeSpan_).md 'CosmosTime.UtcTime.Parse(string, System.Func<System.DateTimeOffset,System.TimeSpan>)') | TODO |
| [ParseCosmosDb(string)](CosmosTime.UtcTime.ParseCosmosDb(string).md 'CosmosTime.UtcTime.ParseCosmosDb(string)') | Parse Utc fixed length format with 28 chars and ending with Z.<br/>Example: 2020-01-20T12:13:14.0000000Z |
| [ToCosmosDb()](CosmosTime.UtcTime.ToCosmosDb().md 'CosmosTime.UtcTime.ToCosmosDb()') | Fixed length (28 chars) Iso format in Utc.<br/>Example: 2020-01-20T12:13:14.0000000Z |
| [ToString()](CosmosTime.UtcTime.ToString().md 'CosmosTime.UtcTime.ToString()') | Iso format with variable length milliseconds in utc (Z)<br/>Examples: <br/>2020-01-20T12:13:14.1234Z<br/>2020-01-20T12:13:14.123Z<br/>2020-01-20T12:13:14.123456Z |
| [ToString(string)](CosmosTime.UtcTime.ToString(string).md 'CosmosTime.UtcTime.ToString(string)') | Invariant culture |
| [TryParse(string, UtcTime)](CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.TryParse(string, CosmosTime.UtcTime)') | Parse any Iso time in utc or local[+-]offset. Example:<br/><br/><br/>2020-01-01Z<br/><br/>2020-01-01T12:12:12Z<br/><br/>2020-01-01T12:12:12.123Z<br/><br/>2020-01-01T12:12:12.123+00:30<br/><br/>Time without zone can not be parsed. Example:<br/><br/><br/>2020-01-01T12:12:12.123 |
| [TryParse(string, UtcTime, Func&lt;DateTimeOffset,TimeSpan&gt;)](CosmosTime.UtcTime.TryParse(string,CosmosTime.UtcTime,System.Func_System.DateTimeOffset,System.TimeSpan_).md 'CosmosTime.UtcTime.TryParse(string, CosmosTime.UtcTime, System.Func<System.DateTimeOffset,System.TimeSpan>)') | TODO |

| Operators | |
| :--- | :--- |
| [operator +(UtcTime, TimeSpan)](CosmosTime.UtcTime.op_Addition(CosmosTime.UtcTime,System.TimeSpan).md 'CosmosTime.UtcTime.op_Addition(CosmosTime.UtcTime, System.TimeSpan)') | TODO |
| [operator ==(UtcTime, UtcTime)](CosmosTime.UtcTime.op_Equality(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_Equality(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator &gt;(UtcTime, UtcTime)](CosmosTime.UtcTime.op_GreaterThan(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_GreaterThan(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator &gt;=(UtcTime, UtcTime)](CosmosTime.UtcTime.op_GreaterThanOrEqual(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_GreaterThanOrEqual(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator !=(UtcTime, UtcTime)](CosmosTime.UtcTime.op_Inequality(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_Inequality(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator &lt;(UtcTime, UtcTime)](CosmosTime.UtcTime.op_LessThan(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_LessThan(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator &lt;=(UtcTime, UtcTime)](CosmosTime.UtcTime.op_LessThanOrEqual(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_LessThanOrEqual(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator -(UtcTime, UtcTime)](CosmosTime.UtcTime.op_Subtraction(CosmosTime.UtcTime,CosmosTime.UtcTime).md 'CosmosTime.UtcTime.op_Subtraction(CosmosTime.UtcTime, CosmosTime.UtcTime)') | TODO |
| [operator -(UtcTime, TimeSpan)](CosmosTime.UtcTime.op_Subtraction(CosmosTime.UtcTime,System.TimeSpan).md 'CosmosTime.UtcTime.op_Subtraction(CosmosTime.UtcTime, System.TimeSpan)') | TODO |
