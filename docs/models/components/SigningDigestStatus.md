# SigningDigestStatus

Registration status of a signing digest.

- `pending`: In production, MyPinPad (MPP) has not confirmed the digest yet. Moov confirms digests with MPP manually.
- `registered`: MPP confirmed the digest, or the application is in sandbox, where no confirmation applies. Sandbox digests are registered immediately at creation and when added.

## Example Usage

```java
import io.moov.sdk.models.components.SigningDigestStatus;

SigningDigestStatus value = SigningDigestStatus.UNDEFINED;

// Open enum: use .of() to create instances from custom string values
SigningDigestStatus custom = SigningDigestStatus.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `UNDEFINED`  | undefined    |
| `PENDING`    | pending      |
| `REGISTERED` | registered   |