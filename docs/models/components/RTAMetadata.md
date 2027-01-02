# RTAMetadata

Key-value pairs the integrator has stored on each resource involved in the authorization.


## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `account`                           | Map\<String, *String*>              | :heavy_minus_sign:                  | Metadata stored on the account.     |
| `card`                              | Map\<String, *String*>              | :heavy_minus_sign:                  | Metadata stored on the card.        |
| `cardholder`                        | Map\<String, *String*>              | :heavy_minus_sign:                  | Metadata stored on the cardholder.  |
| `transaction`                       | Map\<String, *String*>              | :heavy_minus_sign:                  | Metadata stored on the transaction. |