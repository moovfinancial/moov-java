# RTAReversal

Details of an authorization reversal.


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `type`                                                               | [RTAReversalType](../../models/components/RTAReversalType.md)        | :heavy_check_mark:                                                   | Indicates whether a reversal undoes all or part of an authorization. |
| `amount`                                                             | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md) | :heavy_minus_sign:                                                   | The amount reversed.                                                 |