# ~~RTPTransactionDetails~~

  DEPRECATED: Update to API `v2026.10.00` and use `processingDetails.instantBankCredit` instead. 

  RTP specific details about the transaction.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `status`                                                                                  | [Optional\<RTPTransactionStatus>](../../models/components/RTPTransactionStatus.md)        | :heavy_minus_sign:                                                                        | Status of a transaction within the RTP lifecycle.                                         |
| `networkResponseCode`                                                                     | *Optional\<String>*                                                                       | :heavy_minus_sign:                                                                        | Response code returned by network on failure.                                             |
| `failureCode`                                                                             | [Optional\<RTPFailureCode>](../../models/components/RTPFailureCode.md)                    | :heavy_minus_sign:                                                                        | Status codes for RTP failures.                                                            |
| `initiatedOn`                                                                             | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `completedOn`                                                                             | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `failedOn`                                                                                | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `acceptedWithoutPostingOn`                                                                | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | N/A                                                                                       |