# RTAMessageType

Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message.

## Example Usage

```java
import io.moov.sdk.models.components.RTAMessageType;

RTAMessageType value = RTAMessageType.AUTHORIZATION_REQUEST;

// Open enum: use .of() to create instances from custom string values
RTAMessageType custom = RTAMessageType.of("custom_value");
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `AUTHORIZATION_REQUEST`  | authorization-request    |
| `AUTHORIZATION_OUTCOME`  | authorization-outcome    |
| `AUTHORIZATION_ADVICE`   | authorization-advice     |
| `AUTHORIZATION_REVERSAL` | authorization-reversal   |
| `AUTHORIZATION_EXPIRED`  | authorization-expired    |
| `CLEARING`               | clearing                 |
| `CLEARING_FORCE_POST`    | clearing-force-post      |