# RTAReversalType

Indicates whether a reversal undoes all or part of an authorization.

## Example Usage

```java
import io.moov.sdk.models.components.RTAReversalType;

RTAReversalType value = RTAReversalType.FULL;

// Open enum: use .of() to create instances from custom string values
RTAReversalType custom = RTAReversalType.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `FULL`    | full      |
| `PARTIAL` | partial   |