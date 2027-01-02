# RTADeliveryStatus

The delivery status of a real-time authorization (RTA) message.

## Example Usage

```java
import io.moov.sdk.models.components.RTADeliveryStatus;

RTADeliveryStatus value = RTADeliveryStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
RTADeliveryStatus custom = RTADeliveryStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `DELIVERED` | delivered   |
| `FAILED`    | failed      |