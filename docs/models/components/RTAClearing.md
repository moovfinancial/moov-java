# RTAClearing

Details of a clearing.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `captureSequence`                                                                       | *Optional\<Integer>*                                                                    | :heavy_minus_sign:                                                                      | The position of this clearing among the clearings for the authorization, starting at 1. |
| `isFinalCapture`                                                                        | *Optional\<Boolean>*                                                                    | :heavy_minus_sign:                                                                      | Whether this is the last clearing for the authorization.                                |
| `originalAuthorizationAmount`                                                           | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)                    | :heavy_minus_sign:                                                                      | The amount of the original authorization.                                               |
| `remainingHoldAmount`                                                                   | [Optional\<AmountDecimal>](../../models/components/AmountDecimal.md)                    | :heavy_minus_sign:                                                                      | The amount still held on the authorization after this clearing.                         |