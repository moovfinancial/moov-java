# RTAResponseStatus

Identifies what happened to the integrator's response to a request for an authorization decision.

## Example Usage

```java
import io.moov.sdk.models.components.RTAResponseStatus;

RTAResponseStatus value = RTAResponseStatus.RECEIVED;

// Open enum: use .of() to create instances from custom string values
RTAResponseStatus custom = RTAResponseStatus.of("custom_value");
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `RECEIVED`      | received        |
| `LATE`          | late            |
| `TIMEOUT`       | timeout         |
| `INVALID`       | invalid         |
| `NOT_REQUESTED` | not-requested   |