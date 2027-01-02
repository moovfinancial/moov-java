# RTAReplay

Request body to replay messages: Moov delivers them to the endpoint again.

Send exactly one of `messageIDs`, `authorizationID`, or a time range (`startDateTime` and `endDateTime`).
`statuses` can only be combined with a time range.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `messageIDs`                                                                              | List\<*String*>                                                                           | :heavy_minus_sign:                                                                        | The IDs of the messages to replay.                                                        |
| `authorizationID`                                                                         | *Optional\<String>*                                                                       | :heavy_minus_sign:                                                                        | Replay every message about this authorization.                                            |
| `startDateTime`                                                                           | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | Inclusive start of the time range of messages to replay. Requires `endDateTime`.          |
| `endDateTime`                                                                             | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_minus_sign:                                                                        | Exclusive end of the time range of messages to replay. Requires `startDateTime`.          |
| `statuses`                                                                                | List\<[RTADeliveryStatus](../../models/components/RTADeliveryStatus.md)>                  | :heavy_minus_sign:                                                                        | Only replay messages with these delivery statuses. Defaults to all statuses.              |