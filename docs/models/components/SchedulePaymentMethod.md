# SchedulePaymentMethod


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      | Example                                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `paymentMethodID`                                                | *String*                                                         | :heavy_check_mark:                                               | N/A                                                              | c520f1b9-0ba7-42f5-b977-248cdbe41c69                             |
| `achDetails`                                                     | [Optional\<AchDetails>](../../models/components/AchDetails.md)   | :heavy_minus_sign:                                               | ACH-specific options to apply to scheduled transfers.            |                                                                  |
| `cardDetails`                                                    | [Optional\<CardDetails>](../../models/components/CardDetails.md) | :heavy_minus_sign:                                               | Card-specific options to apply to scheduled transfers.           |                                                                  |