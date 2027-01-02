# RTAAmounts

The amounts involved in an authorization. An amount is omitted when it does not apply.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `requested`                                                           | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The currency-converted transaction amount to decide on.               |
| `transaction`                                                         | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the merchant submitted the transaction in. |
| `billing`                                                             | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the cardholder is billed in.               |
| `settlement`                                                          | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the transaction settles in.                |
| `fees`                                                                | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | Fees charged on the transaction.                                      |
| `cashback`                                                            | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The cashback amount.                                                  |
| `cumulative`                                                          | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)  | :heavy_minus_sign:                                                    | The running total of amounts for the authorization so far.            |