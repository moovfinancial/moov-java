# IssuingAVSResult

The result of Moov's address verification (AVS) check.

## Example Usage

```java
import io.moov.sdk.models.components.IssuingAVSResult;

IssuingAVSResult value = IssuingAVSResult.FULL_MATCH;

// Open enum: use .of() to create instances from custom string values
IssuingAVSResult custom = IssuingAVSResult.of("custom_value");
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `FULL_MATCH`         | full-match           |
| `ADDRESS_MATCH_ONLY` | address-match-only   |
| `POSTAL_MATCH_ONLY`  | postal-match-only    |
| `NO_MATCH`           | no-match             |
| `NOT_REQUESTED`      | not-requested        |
| `UNAVAILABLE`        | unavailable          |
| `NOT_CHECKED`        | not-checked          |