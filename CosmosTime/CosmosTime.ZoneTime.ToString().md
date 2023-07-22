#### [CosmosTime](index.md 'index')
### [CosmosTime](CosmosTime.md 'CosmosTime').[ZoneTime](CosmosTime.ZoneTime.md 'CosmosTime.ZoneTime')

## ZoneTime.ToString() Method

Iso format:   
{time}+|-{offset}[{iana}]  
{utc_time}Z[{iana}]  
Examples:  
2020-01-20T04:05:06.007+01:00[Europe/Berlin]  
2020-01-20T04:05:06.007Z[Etc/UTC]  
Time is variable length (milliseconds)

```csharp
public override string ToString();
```

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')