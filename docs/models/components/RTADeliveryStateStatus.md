# RTADeliveryStateStatus

Whether Moov is sending to an endpoint.

## Example Usage

```java
import io.moov.sdk.models.components.RTADeliveryStateStatus;

RTADeliveryStateStatus value = RTADeliveryStateStatus.ACTIVE;

// Open enum: use .of() to create instances from custom string values
RTADeliveryStateStatus custom = RTADeliveryStateStatus.of("custom_value");
```


## Values

| Name     | Value    |
| -------- | -------- |
| `ACTIVE` | active   |
| `PAUSED` | paused   |