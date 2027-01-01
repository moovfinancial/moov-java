# GeographicReach

Where the business's customers are located.

## Example Usage

```java
import io.moov.sdk.models.components.GeographicReach;

GeographicReach value = GeographicReach.INTERNATIONAL_ONLY;

// Open enum: use .of() to create instances from custom string values
GeographicReach custom = GeographicReach.of("custom_value");
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `INTERNATIONAL_ONLY`   | international-only     |
| `US_AND_INTERNATIONAL` | us-and-international   |
| `US_ONLY`              | us-only                |