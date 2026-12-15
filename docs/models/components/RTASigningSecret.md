# RTASigningSecret

A secret Moov uses to sign real-time authorization messages (`X-Moov-Signature`).

Moov signs each message with the `primary` secret and, when one exists, the `secondary` secret, one signature for each.

A message is valid if any signature matches a non-retired secret you have, so you can deploy a new secret at any time after you generate it.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `signingSecretID`                                                                         | *String*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `status`                                                                                  | [RTASigningSecretStatus](../../models/components/RTASigningSecretStatus.md)               | :heavy_check_mark:                                                                        | Where a signing secret is in its rotation.                                                |
| `createdOn`                                                                               | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `retiredOn`                                                                               | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | N/A                                                                                       |