#### [CosmosTime](index 'index')
### [CosmosTime](CosmosTime 'CosmosTime')

## ClockTime Struct

The time as you see on the clock:-)  
No info about time zone or anything.  
No context.  
Backed by a DateTime of Unspecified kind.

```csharp
public struct ClockTime :
System.IEquatable<CosmosTime.ClockTime>,
System.IComparable<CosmosTime.ClockTime>,
System.IComparable
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ClockTime](CosmosTime.ClockTime 'CosmosTime.ClockTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[ClockTime](CosmosTime.ClockTime 'CosmosTime.ClockTime')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')

| Constructors | |
| :--- | :--- |
| [ClockTime(int, int, int)](CosmosTime.ClockTime.ClockTime(int,int,int) 'CosmosTime.ClockTime.ClockTime(int, int, int)') | TODO |
| [ClockTime(int, int, int, int, int, int)](CosmosTime.ClockTime.ClockTime(int,int,int,int,int,int) 'CosmosTime.ClockTime.ClockTime(int, int, int, int, int, int)') | TODO |
| [ClockTime(int, int, int, int, int, int, int)](CosmosTime.ClockTime.ClockTime(int,int,int,int,int,int,int) 'CosmosTime.ClockTime.ClockTime(int, int, int, int, int, int, int)') | TODO |
| [ClockTime(long)](CosmosTime.ClockTime.ClockTime(long) 'CosmosTime.ClockTime.ClockTime(long)') | TODO |
| [ClockTime(DateTime)](CosmosTime.ClockTime.ClockTime(System.DateTime) 'CosmosTime.ClockTime.ClockTime(System.DateTime)') | TODO |

| Fields | |
| :--- | :--- |
| [MaxValue](CosmosTime.ClockTime.MaxValue 'CosmosTime.ClockTime.MaxValue') | TODO |
| [MinValue](CosmosTime.ClockTime.MinValue 'CosmosTime.ClockTime.MinValue') | TODO |

| Properties | |
| :--- | :--- |
| [ClockDateTime](CosmosTime.ClockTime.ClockDateTime 'CosmosTime.ClockTime.ClockDateTime') | Kind: always Unpecified |
| [Date](CosmosTime.ClockTime.Date 'CosmosTime.ClockTime.Date') | Date |
| [LocalNow](CosmosTime.ClockTime.LocalNow 'CosmosTime.ClockTime.LocalNow') | TODO |
| [Ticks](CosmosTime.ClockTime.Ticks 'CosmosTime.ClockTime.Ticks') | Ticks in Clock time |
| [TimeOfDay](CosmosTime.ClockTime.TimeOfDay 'CosmosTime.ClockTime.TimeOfDay') | TimeOfDay |
| [UtcNow](CosmosTime.ClockTime.UtcNow 'CosmosTime.ClockTime.UtcNow') | TODO |

| Methods | |
| :--- | :--- |
| [AddDays(double)](CosmosTime.ClockTime.AddDays(double) 'CosmosTime.ClockTime.AddDays(double)') | TODO |
| [AddHours(double)](CosmosTime.ClockTime.AddHours(double) 'CosmosTime.ClockTime.AddHours(double)') | TODO |
| [AddMinutes(double)](CosmosTime.ClockTime.AddMinutes(double) 'CosmosTime.ClockTime.AddMinutes(double)') | TODO |
| [AddSeconds(double)](CosmosTime.ClockTime.AddSeconds(double) 'CosmosTime.ClockTime.AddSeconds(double)') | TODO |
| [AddTicks(long)](CosmosTime.ClockTime.AddTicks(long) 'CosmosTime.ClockTime.AddTicks(long)') | TODO |
| [CompareTo(ClockTime)](CosmosTime.ClockTime.CompareTo(CosmosTime.ClockTime) 'CosmosTime.ClockTime.CompareTo(CosmosTime.ClockTime)') | TODO |
| [Equals(ClockTime)](CosmosTime.ClockTime.Equals(CosmosTime.ClockTime) 'CosmosTime.ClockTime.Equals(CosmosTime.ClockTime)') | TODO |
| [Equals(object)](CosmosTime.ClockTime.Equals(object) 'CosmosTime.ClockTime.Equals(object)') | Indicates whether this instance and a specified object are equal. |
| [GetHashCode()](CosmosTime.ClockTime.GetHashCode() 'CosmosTime.ClockTime.GetHashCode()') | Returns the hash code for this instance. |
| [Now(TimeZoneInfo)](CosmosTime.ClockTime.Now(System.TimeZoneInfo) 'CosmosTime.ClockTime.Now(System.TimeZoneInfo)') | TODO |
| [Parse(string)](CosmosTime.ClockTime.Parse(string) 'CosmosTime.ClockTime.Parse(string)') | TODO |
| [ToString()](CosmosTime.ClockTime.ToString() 'CosmosTime.ClockTime.ToString()') | TODO |
| [TryParse(string, ClockTime)](CosmosTime.ClockTime.TryParse(string,CosmosTime.ClockTime) 'CosmosTime.ClockTime.TryParse(string, CosmosTime.ClockTime)') | TODO |

| Operators | |
| :--- | :--- |
| [operator +(ClockTime, TimeSpan)](CosmosTime.ClockTime.op_Addition(CosmosTime.ClockTime,System.TimeSpan) 'CosmosTime.ClockTime.op_Addition(CosmosTime.ClockTime, System.TimeSpan)') | TODO |
| [operator ==(ClockTime, ClockTime)](CosmosTime.ClockTime.op_Equality(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_Equality(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator &gt;(ClockTime, ClockTime)](CosmosTime.ClockTime.op_GreaterThan(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_GreaterThan(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator &gt;=(ClockTime, ClockTime)](CosmosTime.ClockTime.op_GreaterThanOrEqual(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_GreaterThanOrEqual(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator !=(ClockTime, ClockTime)](CosmosTime.ClockTime.op_Inequality(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_Inequality(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator &lt;(ClockTime, ClockTime)](CosmosTime.ClockTime.op_LessThan(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_LessThan(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator &lt;=(ClockTime, ClockTime)](CosmosTime.ClockTime.op_LessThanOrEqual(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_LessThanOrEqual(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator -(ClockTime, ClockTime)](CosmosTime.ClockTime.op_Subtraction(CosmosTime.ClockTime,CosmosTime.ClockTime) 'CosmosTime.ClockTime.op_Subtraction(CosmosTime.ClockTime, CosmosTime.ClockTime)') | TODO |
| [operator -(ClockTime, TimeSpan)](CosmosTime.ClockTime.op_Subtraction(CosmosTime.ClockTime,System.TimeSpan) 'CosmosTime.ClockTime.op_Subtraction(CosmosTime.ClockTime, System.TimeSpan)') | TODO |
