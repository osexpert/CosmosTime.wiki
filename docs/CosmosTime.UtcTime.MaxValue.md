#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')

## UtcTime.MaxValue Field

Seems like a bug in DateTime:   
DateTime.MaxValue.ToUniversalTime().Ticks				  -> 3155378939999999999 // no...not UTC max (its lower)  
DateTimeOffset.MaxValue.Ticks							  -> 3155378975999999999 // correct  
new DateTime(0x2bca2875f4373fffL, DateTimeKind.Utc).Ticks -> 3155378975999999999 // correct

```csharp
public static readonly UtcTime MaxValue;
```

#### Field Value
[UtcTime](CosmosTime.UtcTime.md 'CosmosTime.UtcTime')