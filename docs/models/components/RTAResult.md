# RTAResult

The decision made on a card authorization.

## Example Usage

```java
import io.moov.sdk.models.components.RTAResult;

RTAResult value = RTAResult.APPROVED;

// Open enum: use .of() to create instances from custom string values
RTAResult custom = RTAResult.of("custom_value");
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `APPROVED`           | approved             |
| `PARTIALLY_APPROVED` | partially-approved   |
| `DECLINED`           | declined             |