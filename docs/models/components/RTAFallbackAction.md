# RTAFallbackAction

The result Moov sends to the card network when a fallback applies.

## Example Usage

```java
import io.moov.sdk.models.components.RTAFallbackAction;

RTAFallbackAction value = RTAFallbackAction.USE_PRELIMINARY;

// Open enum: use .of() to create instances from custom string values
RTAFallbackAction custom = RTAFallbackAction.of("custom_value");
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `USE_PRELIMINARY` | use-preliminary   |
| `DECLINE`         | decline           |