# FulfillmentDetails

Details about how the business fulfills orders.


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `hasPhysicalGoods`                                              | *boolean*                                                       | :heavy_check_mark:                                              | Whether the business sells physical goods.                      |
| `isShippingProduct`                                             | *boolean*                                                       | :heavy_check_mark:                                              | Whether the business ships products to its customers.           |
| `shipmentDurationDays`                                          | *long*                                                          | :heavy_check_mark:                                              | The typical number of days it takes to ship an order.           |
| `returnPolicy`                                                  | [ReturnPolicyType](../../models/components/ReturnPolicyType.md) | :heavy_check_mark:                                              | The business's return policy.                                   |