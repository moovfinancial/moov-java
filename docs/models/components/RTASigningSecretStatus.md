# RTASigningSecretStatus

Where a signing secret is in its rotation.

## Example Usage

```java
import io.moov.sdk.models.components.RTASigningSecretStatus;

RTASigningSecretStatus value = RTASigningSecretStatus.PRIMARY;

// Open enum: use .of() to create instances from custom string values
RTASigningSecretStatus custom = RTASigningSecretStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PRIMARY`   | primary     |
| `SECONDARY` | secondary   |
| `RETIRED`   | retired     |