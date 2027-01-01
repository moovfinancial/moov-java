# SendFunds

Underwriting data for the send-funds capabilities, grouped by payment method.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ach`                                                                              | [Optional\<SendFundsAch>](../../models/components/SendFundsAch.md)                 | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.ach` capability.                             |
| `pushToCard`                                                                       | [Optional\<SendFundsPushToCard>](../../models/components/SendFundsPushToCard.md)   | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.push-to-card` capability.                    |
| `rtp`                                                                              | [Optional\<SendFundsRtp>](../../models/components/SendFundsRtp.md)                 | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.rtp` capability.                             |
| `instantBank`                                                                      | [Optional\<SendFundsInstantBank>](../../models/components/SendFundsInstantBank.md) | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.instant-bank` capability.                    |
| `wire`                                                                             | [Optional\<SendFundsWire>](../../models/components/SendFundsWire.md)               | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.wire` capability.                            |