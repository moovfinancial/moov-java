# RTALedgerType

Which system holds the card balances.

## Example Usage

```java
import io.moov.sdk.models.components.RTALedgerType;

RTALedgerType value = RTALedgerType.MOOV;

// Open enum: use .of() to create instances from custom string values
RTALedgerType custom = RTALedgerType.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `MOOV`     | moov       |
| `EXTERNAL` | external   |