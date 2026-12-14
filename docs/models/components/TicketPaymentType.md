# TicketPaymentType

The type of the reported payment.

## Example Usage

```java
import io.moov.sdk.models.components.TicketPaymentType;

TicketPaymentType value = TicketPaymentType.PAYOUT;

// Open enum: use .of() to create instances from custom string values
TicketPaymentType custom = TicketPaymentType.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `PAYOUT`  | payout    |
| `REQUEST` | request   |