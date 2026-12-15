# NetworkIdentifierCardBrand

The card brand for a network identifier.

## Example Usage

```java
import io.moov.sdk.models.components.NetworkIdentifierCardBrand;

NetworkIdentifierCardBrand value = NetworkIdentifierCardBrand.VISA;

// Open enum: use .of() to create instances from custom string values
NetworkIdentifierCardBrand custom = NetworkIdentifierCardBrand.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `VISA`       | visa         |
| `MASTERCARD` | mastercard   |
| `DISCOVER`   | discover     |
| `AMEX`       | amex         |