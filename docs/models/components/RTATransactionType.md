# RTATransactionType

Indicates whether the transaction is a purchase or a refund.

## Example Usage

```java
import io.moov.sdk.models.components.RTATransactionType;

RTATransactionType value = RTATransactionType.PURCHASE;

// Open enum: use .of() to create instances from custom string values
RTATransactionType custom = RTATransactionType.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PURCHASE` | purchase   |
| `REFUND`   | refund     |