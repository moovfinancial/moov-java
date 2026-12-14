# NetworkIdentifierProgram

The card program for a network identifier. `card-present` is returned when a separate enabled card-present assignment exists; once consolidated into a single acquiring assignment, only `acquiring` is returned.

## Example Usage

```java
import io.moov.sdk.models.components.NetworkIdentifierProgram;

NetworkIdentifierProgram value = NetworkIdentifierProgram.ACQUIRING;

// Open enum: use .of() to create instances from custom string values
NetworkIdentifierProgram custom = NetworkIdentifierProgram.of("custom_value");
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ACQUIRING`    | acquiring      |
| `PUSH`         | push           |
| `PULL`         | pull           |
| `CARD_PRESENT` | card-present   |