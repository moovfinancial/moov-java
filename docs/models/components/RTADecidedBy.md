# RTADecidedBy

Identifies who made the decision on a card authorization.

## Example Usage

```java
import io.moov.sdk.models.components.RTADecidedBy;

RTADecidedBy value = RTADecidedBy.INTEGRATOR;

// Open enum: use .of() to create instances from custom string values
RTADecidedBy custom = RTADecidedBy.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `INTEGRATOR`       | integrator         |
| `MOOV_PRELIMINARY` | moov-preliminary   |
| `MOOV_FALLBACK`    | moov-fallback      |
| `MOOV_STIP`        | moov-stip          |
| `MOOV_HARD_CHECK`  | moov-hard-check    |