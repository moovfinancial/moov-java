# PaymentLinks

## Overview

### Available Operations

* [create](#create) - Create a payment link that allows an end user to make a payment on Moov's hosted payment link page.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [list](#list) - List all the payment links created under a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [get](#get) - Retrieve a payment link by code.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [update](#update) - Update a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [disable](#disable) - Disable a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [getQRCode](#getqrcode) - Retrieve the payment link encoded in a QR code. 

Use the `Accept` header to specify the format of the response. Supported formats are `application/json` and `image/png`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

## create

Create a payment link that allows an end user to make a payment on Moov's hosted payment link page.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPaymentLink" method="post" path="/accounts/{accountID}/payment-links" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.*;
import io.moov.sdk.models.errors.CreatePaymentLinkError;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.operations.CreatePaymentLinkResponse;
import java.lang.Exception;
import java.util.List;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws GenericError, CreatePaymentLinkError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        CreatePaymentLinkResponse res = sdk.paymentLinks().create()
                .accountID("cc1d04a8-03b1-4600-b675-e6180d574074")
                .createPaymentLink(CreatePaymentLink.builder()
                    .partnerAccountID("d290f1ee-6c54-4b01-90e6-d701748f0851")
                    .merchantPaymentMethodID("4c4e7f8e-81f4-4f3d-8f6f-6f6e7f8e4c4e")
                    .display(PaymentLinkDisplayOptions.builder()
                        .title("Claim your payout")
                        .description("Q3 rebate payout.")
                        .callToAction(CallToAction.CONFIRM)
                        .build())
                    .amount(Amount.builder()
                        .currency("USD")
                        .value(2500L)
                        .build())
                    .payout(PaymentLinkPayoutDetails.builder()
                        .allowedMethods(List.of(
                            DisbursementPaymentMethodType.PUSH_TO_CARD,
                            DisbursementPaymentMethodType.PUSH_TO_APPLE_PAY,
                            DisbursementPaymentMethodType.RTP_CREDIT,
                            DisbursementPaymentMethodType.ACH_CREDIT_STANDARD))
                        .recipient(PayoutRecipient.builder()
                            .email("jordan@example.com")
                            .build())
                        .pushOptions(PushOptions.builder()
                            .allowedSpeeds(List.of(
                                PushDeliverySpeed.INSTANT,
                                PushDeliverySpeed.DEFERRED))
                            .deferredBy("24h")
                            .build())
                        .feePaidBy(Map.ofEntries(
                            Map.entry("instant-push-to-card", FeePaidBy.DESTINATION),
                            Map.entry("deferred-push-to-card", FeePaidBy.SOURCE),
                            Map.entry("instant-push-to-apple-pay", FeePaidBy.DESTINATION),
                            Map.entry("rtp-credit", FeePaidBy.DESTINATION)))
                        .build())
                    .build())
                .call();

        if (res.paymentLink().isPresent()) {
            System.out.println(res.paymentLink().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | *String*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | The merchant account ID.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `createPaymentLink`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | [CreatePaymentLink](../../models/components/CreatePaymentLink.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | N/A                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | {<br/>"partnerAccountID": "d290f1ee-6c54-4b01-90e6-d701748f0851",<br/>"merchantPaymentMethodID": "4c4e7f8e-81f4-4f3d-8f6f-6f6e7f8e4c4e",<br/>"amount": {<br/>"currency": "USD",<br/>"value": 2500<br/>},<br/>"display": {<br/>"title": "Claim your payout",<br/>"description": "Q3 rebate payout.",<br/>"callToAction": "confirm"<br/>},<br/>"payout": {<br/>"allowedMethods": [<br/>"push-to-card",<br/>"push-to-apple-pay",<br/>"rtp-credit",<br/>"ach-credit-standard"<br/>],<br/>"pushOptions": {<br/>"allowedSpeeds": [<br/>"instant",<br/>"deferred"<br/>],<br/>"deferredBy": "24h"<br/>},<br/>"recipient": {<br/>"email": "jordan@example.com"<br/>},<br/>"feePaidBy": {<br/>"instant-push-to-card": "destination",<br/>"deferred-push-to-card": "source",<br/>"instant-push-to-apple-pay": "destination",<br/>"rtp-credit": "destination"<br/>}<br/>}<br/>} |

### Response

**[CreatePaymentLinkResponse](../../models/operations/CreatePaymentLinkResponse.md)**

### Errors

| Error Type                           | Status Code                          | Content Type                         |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| models/errors/GenericError           | 400, 409                             | application/json                     |
| models/errors/CreatePaymentLinkError | 422                                  | application/json                     |
| models/errors/APIException           | 4XX, 5XX                             | \*/\*                                |

## list

List all the payment links created under a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPaymentLinks" method="get" path="/accounts/{accountID}/payment-links" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListPaymentLinksResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListPaymentLinksResponse res = sdk.paymentLinks().list()
                .skip(60L)
                .count(20L)
                .accountID("d1039e6d-21ee-4a29-8adf-1dd2a6625a0d")
                .call();

        if (res.paymentLinks().isPresent()) {
            System.out.println(res.paymentLinks().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `skip`                                                                                                      | *Optional\<Long>*                                                                                           | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional\<Long>*                                                                                           | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `types`                                                                                                     | List\<[PaymentLinkType](../../models/components/PaymentLinkType.md)>                                        | :heavy_minus_sign:                                                                                          | A comma-separated list of payment link types to filter results.                                             |                                                                                                             |
| `accountID`                                                                                                 | *String*                                                                                                    | :heavy_check_mark:                                                                                          | The merchant account ID.                                                                                    |                                                                                                             |

### Response

**[ListPaymentLinksResponse](../../models/operations/ListPaymentLinksResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## get

Retrieve a payment link by code.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPaymentLink" method="get" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetPaymentLinkResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetPaymentLinkResponse res = sdk.paymentLinks().get()
                .accountID("323f95b1-3798-4203-8a73-5c8668a9226e")
                .paymentLinkCode("uc7ZYKrMhi")
                .call();

        if (res.paymentLink().isPresent()) {
            System.out.println(res.paymentLink().get());
        }
    }
}
```

### Parameters

| Parameter                | Type                     | Required                 | Description              | Example                  |
| ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| `accountID`              | *String*                 | :heavy_check_mark:       | The merchant account ID. |                          |
| `paymentLinkCode`        | *String*                 | :heavy_check_mark:       | N/A                      | uc7ZYKrMhi               |

### Response

**[GetPaymentLinkResponse](../../models/operations/GetPaymentLinkResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## update

Update a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePaymentLink" method="patch" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.*;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.UpdatePaymentLinkError;
import io.moov.sdk.models.operations.UpdatePaymentLinkResponse;
import java.lang.Exception;
import java.util.List;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws GenericError, UpdatePaymentLinkError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        UpdatePaymentLinkResponse res = sdk.paymentLinks().update()
                .accountID("ddad6613-2350-446a-883b-f76abb2cd4ea")
                .paymentLinkCode("uc7ZYKrMhi")
                .updatePaymentLink(UpdatePaymentLink.builder()
                    .amount(AmountUpdate.builder()
                        .currency("USD")
                        .value(12099L)
                        .build())
                    .payout(PaymentLinkPayoutDetailsUpdate.builder()
                        .allowedMethods(List.of(
                            DisbursementPaymentMethodType.PUSH_TO_CARD,
                            DisbursementPaymentMethodType.RTP_CREDIT))
                        .recipient(PayoutRecipient.builder()
                            .email("jordan@example.com")
                            .build())
                        .feePaidBy(Map.ofEntries(
                            Map.entry("instant-push-to-card", FeePaidBy.DESTINATION),
                            Map.entry("deferred-push-to-card", FeePaidBy.SOURCE),
                            Map.entry("rtp-credit", FeePaidBy.DESTINATION)))
                        .build())
                    .build())
                .call();

        if (res.paymentLink().isPresent()) {
            System.out.println(res.paymentLink().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                                                                   | Example                                                                                                                                                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                                                                                                                                                                                                   | *String*                                                                                                                                                                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                                                                                            | The merchant account ID.                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                               |
| `paymentLinkCode`                                                                                                                                                                                                                                                                             | *String*                                                                                                                                                                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                                                                                            | N/A                                                                                                                                                                                                                                                                                           | uc7ZYKrMhi                                                                                                                                                                                                                                                                                    |
| `updatePaymentLink`                                                                                                                                                                                                                                                                           | [UpdatePaymentLink](../../models/components/UpdatePaymentLink.md)                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                                                                            | N/A                                                                                                                                                                                                                                                                                           | {<br/>"amount": {<br/>"currency": "USD",<br/>"value": 12099<br/>},<br/>"payout": {<br/>"allowedMethods": [<br/>"push-to-card",<br/>"rtp-credit"<br/>],<br/>"recipient": {<br/>"email": "jordan@example.com"<br/>},<br/>"feePaidBy": {<br/>"instant-push-to-card": "destination",<br/>"deferred-push-to-card": "source",<br/>"rtp-credit": "destination"<br/>}<br/>}<br/>} |

### Response

**[UpdatePaymentLinkResponse](../../models/operations/UpdatePaymentLinkResponse.md)**

### Errors

| Error Type                           | Status Code                          | Content Type                         |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| models/errors/GenericError           | 400, 409                             | application/json                     |
| models/errors/UpdatePaymentLinkError | 422                                  | application/json                     |
| models/errors/APIException           | 4XX, 5XX                             | \*/\*                                |

## disable

Disable a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="disablePaymentLink" method="delete" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.DisablePaymentLinkResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        DisablePaymentLinkResponse res = sdk.paymentLinks().disable()
                .accountID("c1cf000d-0dd9-4dec-bd5e-a88e135adf82")
                .paymentLinkCode("uc7ZYKrMhi")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                | Type                     | Required                 | Description              | Example                  |
| ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| `accountID`              | *String*                 | :heavy_check_mark:       | The merchant account ID. |                          |
| `paymentLinkCode`        | *String*                 | :heavy_check_mark:       | N/A                      | uc7ZYKrMhi               |

### Response

**[DisablePaymentLinkResponse](../../models/operations/DisablePaymentLinkResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## getQRCode

Retrieve the payment link encoded in a QR code. 

Use the `Accept` header to specify the format of the response. Supported formats are `application/json` and `image/png`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPaymentLinkQRCode" method="get" path="/accounts/{accountID}/payment-links/{paymentLinkCode}/qrcode" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetPaymentLinkQRCodeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetPaymentLinkQRCodeResponse res = sdk.paymentLinks().getQRCode()
                .accountID("2f01a42a-aa5a-424f-9f47-6f8999ed05dc")
                .paymentLinkCode("uc7ZYKrMhi")
                .call();

        if (res.qrCode().isPresent()) {
            // handle response
        }
    }
}
```

### Parameters

| Parameter                | Type                     | Required                 | Description              | Example                  |
| ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| `accountID`              | *String*                 | :heavy_check_mark:       | The merchant account ID. |                          |
| `paymentLinkCode`        | *String*                 | :heavy_check_mark:       | N/A                      | uc7ZYKrMhi               |

### Response

**[GetPaymentLinkQRCodeResponse](../../models/operations/GetPaymentLinkQRCodeResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |