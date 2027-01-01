# CollectFunds

Underwriting data for the collect-funds capabilities, grouped by payment method.


## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ach`                                                                                      | [Optional\<CollectFundsAch>](../../models/components/CollectFundsAch.md)                   | :heavy_minus_sign:                                                                         | Underwriting data for the `collect-funds.ach` capability.                                  |
| `cardPayments`                                                                             | [Optional\<CollectFundsCardPayments>](../../models/components/CollectFundsCardPayments.md) | :heavy_minus_sign:                                                                         | Underwriting data for the `collect-funds.card-payments` capability.                        |