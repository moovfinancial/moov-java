# IssuingTransactions

## Overview

### Available Operations

* [createRTAConfig](#creatertaconfig) - Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [getRTAConfig](#getrtaconfig) - Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [updateRTAConfig](#updatertaconfig) - Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listRTADeliveryStates](#listrtadeliverystates) - List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listRTAMessages](#listrtamessages) - List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getRTAMessage](#getrtamessage) - Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [replayRTAMessages](#replayrtamessages) - Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.
* [createRTASigningSecret](#creatertasigningsecret) - Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listRTASigningSecrets](#listrtasigningsecrets) - List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [retireRTASigningSecret](#retirertasigningsecret) - Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listActivity](#listactivity) - List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getActivity](#getactivity) - Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listAuthorizations](#listauthorizations) - List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getAuthorization](#getauthorization) - Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listAuthorizationEvents](#listauthorizationevents) - List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list](#list) - List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [get](#get) - Retrieves details of an issued card transaction associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

## createRTAConfig

Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="createRTAConfig" method="post" path="/issuing/real-time-authorization/{accountID}/config" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.CreateRTAConfig;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.RTAConfigError;
import io.moov.sdk.models.operations.CreateRTAConfigResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, RTAConfigError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        CreateRTAConfigResponse res = sdk.issuingTransactions().createRTAConfig()
                .accountID("<id>")
                .createRTAConfig(CreateRTAConfig.builder()
                    .notificationURL("https://royal-precedent.info")
                    .build())
                .call();

        if (res.rtaConfig().isPresent()) {
            System.out.println(res.rtaConfig().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `createRTAConfig`                                                      | [CreateRTAConfig](../../models/components/CreateRTAConfig.md)          | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[CreateRTAConfigResponse](../../models/operations/CreateRTAConfigResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/GenericError   | 400, 409                     | application/json             |
| models/errors/RTAConfigError | 422                          | application/json             |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## getRTAConfig

Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getRTAConfig" method="get" path="/issuing/real-time-authorization/{accountID}/config" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetRTAConfigResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetRTAConfigResponse res = sdk.issuingTransactions().getRTAConfig()
                .accountID("<id>")
                .call();

        if (res.rtaConfig().isPresent()) {
            System.out.println(res.rtaConfig().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[GetRTAConfigResponse](../../models/operations/GetRTAConfigResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## updateRTAConfig

Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateRTAConfig" method="patch" path="/issuing/real-time-authorization/{accountID}/config" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.components.UpdateRTAConfig;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.RTAConfigError;
import io.moov.sdk.models.operations.UpdateRTAConfigResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, RTAConfigError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        UpdateRTAConfigResponse res = sdk.issuingTransactions().updateRTAConfig()
                .accountID("<id>")
                .updateRTAConfig(UpdateRTAConfig.builder()
                    .build())
                .call();

        if (res.rtaConfig().isPresent()) {
            System.out.println(res.rtaConfig().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `updateRTAConfig`                                                      | [UpdateRTAConfig](../../models/components/UpdateRTAConfig.md)          | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[UpdateRTAConfigResponse](../../models/operations/UpdateRTAConfigResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/GenericError   | 400, 409                     | application/json             |
| models/errors/RTAConfigError | 422                          | application/json             |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## listRTADeliveryStates

List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listRTADeliveryStates" method="get" path="/issuing/real-time-authorization/{accountID}/delivery-states" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListRTADeliveryStatesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListRTADeliveryStatesResponse res = sdk.issuingTransactions().listRTADeliveryStates()
                .accountID("<id>")
                .call();

        if (res.rtaDeliveryStates().isPresent()) {
            System.out.println(res.rtaDeliveryStates().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[ListRTADeliveryStatesResponse](../../models/operations/ListRTADeliveryStatesResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## listRTAMessages

List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listRTAMessages" method="get" path="/issuing/real-time-authorization/{accountID}/messages" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.ListRTAMessagesError;
import io.moov.sdk.models.operations.ListRTAMessagesRequest;
import io.moov.sdk.models.operations.ListRTAMessagesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, ListRTAMessagesError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListRTAMessagesRequest req = ListRTAMessagesRequest.builder()
                .accountID("<id>")
                .count(20L)
                .build();

        ListRTAMessagesResponse res = sdk.issuingTransactions().listRTAMessages()
                .request(req)
                .call();

        if (res.rtaMessages().isPresent()) {
            System.out.println(res.rtaMessages().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [ListRTAMessagesRequest](../../models/operations/ListRTAMessagesRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[ListRTAMessagesResponse](../../models/operations/ListRTAMessagesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| models/errors/GenericError         | 400                                | application/json                   |
| models/errors/ListRTAMessagesError | 422                                | application/json                   |
| models/errors/APIException         | 4XX, 5XX                           | \*/\*                              |

## getRTAMessage

Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getRTAMessage" method="get" path="/issuing/real-time-authorization/{accountID}/messages/{messageID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetRTAMessageResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetRTAMessageResponse res = sdk.issuingTransactions().getRTAMessage()
                .accountID("<id>")
                .messageID("<id>")
                .call();

        if (res.rtaMessage().isPresent()) {
            System.out.println(res.rtaMessage().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `messageID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The ID of the message.                                                 |

### Response

**[GetRTAMessageResponse](../../models/operations/GetRTAMessageResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## replayRTAMessages

Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="replayRTAMessages" method="post" path="/issuing/real-time-authorization/{accountID}/replays" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.RTAReplay;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.RTAReplayError;
import io.moov.sdk.models.operations.ReplayRTAMessagesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, RTAReplayError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ReplayRTAMessagesResponse res = sdk.issuingTransactions().replayRTAMessages()
                .accountID("<id>")
                .rtaReplay(RTAReplay.builder()
                    .build())
                .call();

        if (res.rtaReplayResult().isPresent()) {
            System.out.println(res.rtaReplayResult().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `rtaReplay`                                                            | [RTAReplay](../../models/components/RTAReplay.md)                      | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[ReplayRTAMessagesResponse](../../models/operations/ReplayRTAMessagesResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/GenericError   | 400, 409                     | application/json             |
| models/errors/RTAReplayError | 422                          | application/json             |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## createRTASigningSecret

Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="createRTASigningSecret" method="post" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.operations.CreateRTASigningSecretResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        CreateRTASigningSecretResponse res = sdk.issuingTransactions().createRTASigningSecret()
                .accountID("<id>")
                .call();

        if (res.createdRTASigningSecret().isPresent()) {
            System.out.println(res.createdRTASigningSecret().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[CreateRTASigningSecretResponse](../../models/operations/CreateRTASigningSecretResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/GenericError | 400, 409                   | application/json           |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## listRTASigningSecrets

List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listRTASigningSecrets" method="get" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListRTASigningSecretsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListRTASigningSecretsResponse res = sdk.issuingTransactions().listRTASigningSecrets()
                .accountID("<id>")
                .call();

        if (res.rtaSigningSecrets().isPresent()) {
            System.out.println(res.rtaSigningSecrets().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[ListRTASigningSecretsResponse](../../models/operations/ListRTASigningSecretsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## retireRTASigningSecret

Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="retireRTASigningSecret" method="delete" path="/issuing/real-time-authorization/{accountID}/signing-secrets/{signingSecretID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.operations.RetireRTASigningSecretResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        RetireRTASigningSecretResponse res = sdk.issuingTransactions().retireRTASigningSecret()
                .accountID("<id>")
                .signingSecretID("<id>")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *String*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `signingSecretID`                                                      | *String*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[RetireRTASigningSecretResponse](../../models/operations/RetireRTASigningSecretResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/GenericError | 400, 409                   | application/json           |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## listActivity

List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listIssuedCardActivity" method="get" path="/issuing/{accountID}/activity" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListIssuedCardActivityRequest;
import io.moov.sdk.models.operations.ListIssuedCardActivityResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListIssuedCardActivityRequest req = ListIssuedCardActivityRequest.builder()
                .accountID("<id>")
                .skip(60L)
                .count(20L)
                .build();

        ListIssuedCardActivityResponse res = sdk.issuingTransactions().listActivity()
                .request(req)
                .call();

        if (res.issuedCardActivities().isPresent()) {
            System.out.println(res.issuedCardActivities().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListIssuedCardActivityRequest](../../models/operations/ListIssuedCardActivityRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListIssuedCardActivityResponse](../../models/operations/ListIssuedCardActivityResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## getActivity

Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getIssuedCardActivity" method="get" path="/issuing/{accountID}/activity/{id}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetIssuedCardActivityResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetIssuedCardActivityResponse res = sdk.issuingTransactions().getActivity()
                .accountID("<id>")
                .id("<id>")
                .call();

        if (res.issuedCardActivity().isPresent()) {
            System.out.println(res.issuedCardActivity().get());
        }
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `accountID`                                                                        | *String*                                                                           | :heavy_check_mark:                                                                 | The Moov business account for which cards have been issued.                        |
| `id`                                                                               | *String*                                                                           | :heavy_check_mark:                                                                 | The identifier for the activity item, either authorizationID or cardTransactionID. |

### Response

**[GetIssuedCardActivityResponse](../../models/operations/GetIssuedCardActivityResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## listAuthorizations

List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listIssuedCardAuthorizations" method="get" path="/issuing/{accountID}/authorizations" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListIssuedCardAuthorizationsRequest;
import io.moov.sdk.models.operations.ListIssuedCardAuthorizationsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListIssuedCardAuthorizationsRequest req = ListIssuedCardAuthorizationsRequest.builder()
                .accountID("6465d95a-e945-4a49-8983-d74faa135bb4")
                .skip(60L)
                .count(20L)
                .build();

        ListIssuedCardAuthorizationsResponse res = sdk.issuingTransactions().listAuthorizations()
                .request(req)
                .call();

        if (res.issuedCardAuthorizations().isPresent()) {
            System.out.println(res.issuedCardAuthorizations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [ListIssuedCardAuthorizationsRequest](../../models/operations/ListIssuedCardAuthorizationsRequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[ListIssuedCardAuthorizationsResponse](../../models/operations/ListIssuedCardAuthorizationsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## getAuthorization

Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getIssuedCardAuthorization" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetIssuedCardAuthorizationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetIssuedCardAuthorizationResponse res = sdk.issuingTransactions().getAuthorization()
                .accountID("0ccac2cc-6692-44a9-b0d1-35a1892c2db2")
                .authorizationID("d9ee8dde-b1eb-492f-bea1-d8e09bccbc52")
                .call();

        if (res.issuedCardAuthorization().isPresent()) {
            System.out.println(res.issuedCardAuthorization().get());
        }
    }
}
```

### Parameters

| Parameter                                                   | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `accountID`                                                 | *String*                                                    | :heavy_check_mark:                                          | The Moov business account for which cards have been issued. |
| `authorizationID`                                           | *String*                                                    | :heavy_check_mark:                                          | N/A                                                         |

### Response

**[GetIssuedCardAuthorizationResponse](../../models/operations/GetIssuedCardAuthorizationResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## listAuthorizationEvents

List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listIssuedCardAuthorizationEvents" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}/events" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListIssuedCardAuthorizationEventsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListIssuedCardAuthorizationEventsResponse res = sdk.issuingTransactions().listAuthorizationEvents()
                .accountID("f30f8cb3-64d8-4a5f-a427-965317fa559a")
                .authorizationID("e6a0946d-f3d8-451e-9b1c-5bc346a95dd6")
                .skip(60L)
                .count(20L)
                .call();

        if (res.issuedCardAuthorizationEvents().isPresent()) {
            System.out.println(res.issuedCardAuthorizationEvents().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                 | *String*                                                                                                    | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `authorizationID`                                                                                           | *String*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `skip`                                                                                                      | *Optional\<Long>*                                                                                           | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional\<Long>*                                                                                           | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |

### Response

**[ListIssuedCardAuthorizationEventsResponse](../../models/operations/ListIssuedCardAuthorizationEventsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## list

List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listIssuedCardTransactions" method="get" path="/issuing/{accountID}/card-transactions" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListIssuedCardTransactionsRequest;
import io.moov.sdk.models.operations.ListIssuedCardTransactionsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListIssuedCardTransactionsRequest req = ListIssuedCardTransactionsRequest.builder()
                .accountID("4efcb497-f915-4b6e-b973-e5e5bcc1fd34")
                .skip(60L)
                .count(20L)
                .build();

        ListIssuedCardTransactionsResponse res = sdk.issuingTransactions().list()
                .request(req)
                .call();

        if (res.issuedCardTransactions().isPresent()) {
            System.out.println(res.issuedCardTransactions().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [ListIssuedCardTransactionsRequest](../../models/operations/ListIssuedCardTransactionsRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[ListIssuedCardTransactionsResponse](../../models/operations/ListIssuedCardTransactionsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## get

Retrieves details of an issued card transaction associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getIssuedCardTransaction" method="get" path="/issuing/{accountID}/card-transactions/{cardTransactionID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetIssuedCardTransactionResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetIssuedCardTransactionResponse res = sdk.issuingTransactions().get()
                .accountID("b2b6e23c-a5aa-46a9-adb7-d12876e47288")
                .cardTransactionID("d5a1aab9-eb96-409a-ab95-88ac99cf00a5")
                .call();

        if (res.issuedCardTransaction().isPresent()) {
            System.out.println(res.issuedCardTransaction().get());
        }
    }
}
```

### Parameters

| Parameter                                                   | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `accountID`                                                 | *String*                                                    | :heavy_check_mark:                                          | The Moov business account for which cards have been issued. |
| `cardTransactionID`                                         | *String*                                                    | :heavy_check_mark:                                          | N/A                                                         |

### Response

**[GetIssuedCardTransactionResponse](../../models/operations/GetIssuedCardTransactionResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |