# RTABalanceChange

Indicates whether the transaction increases or decreases the cardholder's available balance.

## Example Usage

```java
import io.moov.sdk.models.components.RTABalanceChange;

RTABalanceChange value = RTABalanceChange.INCREASE;

// Open enum: use .of() to create instances from custom string values
RTABalanceChange custom = RTABalanceChange.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `INCREASE` | increase   |
| `DECREASE` | decrease   |