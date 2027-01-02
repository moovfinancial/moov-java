# RTADeliveryOutcome

The result of a delivery attempt.

## Example Usage

```java
import io.moov.sdk.models.components.RTADeliveryOutcome;

RTADeliveryOutcome value = RTADeliveryOutcome.DELIVERED;

// Open enum: use .of() to create instances from custom string values
RTADeliveryOutcome custom = RTADeliveryOutcome.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `DELIVERED`        | delivered          |
| `THROTTLED`        | throttled          |
| `SETUP_ERROR`      | setup-error        |
| `REJECTED`         | rejected           |
| `SERVER_ERROR`     | server-error       |
| `TIMEOUT`          | timeout            |
| `TLS_ERROR`        | tls-error          |
| `CONNECTION_ERROR` | connection-error   |