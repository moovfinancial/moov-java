# RTAExpirySource

Identifies who expired an authorization hold.

## Example Usage

```java
import io.moov.sdk.models.components.RTAExpirySource;

RTAExpirySource value = RTAExpirySource.PLATFORM;

// Open enum: use .of() to create instances from custom string values
RTAExpirySource custom = RTAExpirySource.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PLATFORM` | platform   |
| `NETWORK`  | network    |