# TerminalApplications

## Overview

### Available Operations

* [create](#create) - Create a new terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.
* [list](#list) - List all the terminal applications for a Moov Account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.read` scope.
* [get](#get) - Fetch a specific terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.read` scope.
* [delete](#delete) - Delete a specific terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.
* [addSigningDigests](#addsigningdigests) - Add signing digests to an Android terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/terminal-applications.write` scope.
* [createVersion](#createversion) - Register a new version of a terminal application. For Android applications, this is used to register a new version code of the application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.

## create

Create a new terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="createTerminalApplication" method="post" path="/terminal-applications" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.*;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.TerminalApplicationError;
import io.moov.sdk.models.operations.CreateTerminalApplicationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, TerminalApplicationError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        CreateTerminalApplication req = CreateTerminalApplication.builder()
                .platform(TerminalApplicationPlatform.ANDROID)
                .packageName("com.example.app")
                .sha256Digest("AA:BB:CC:DD:EE:FF:AA:BB:CC:DD:EE:FF:AA:BB:CC:DD:AA:BB:CC:DD:EE:FF:AA:BB:CC:DD:EE:FF:AA:BB:CC:DD")
                .versionCode("20332277")
                .build();

        CreateTerminalApplicationResponse res = sdk.terminalApplications().create()
                .request(req)
                .call();

        if (res.terminalApplication().isPresent()) {
            System.out.println(res.terminalApplication().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [CreateTerminalApplication](../../models/shared/CreateTerminalApplication.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[CreateTerminalApplicationResponse](../../models/operations/CreateTerminalApplicationResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/GenericError             | 400, 409                               | application/json                       |
| models/errors/TerminalApplicationError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## list

List all the terminal applications for a Moov Account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="listTerminalApplications" method="get" path="/terminal-applications" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.ListTerminalApplicationsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        ListTerminalApplicationsResponse res = sdk.terminalApplications().list()
                .call();

        if (res.terminalApplications().isPresent()) {
            System.out.println(res.terminalApplications().get());
        }
    }
}
```

### Response

**[ListTerminalApplicationsResponse](../../models/operations/ListTerminalApplicationsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## get

Fetch a specific terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.read` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="getTerminalApplication" method="get" path="/terminal-applications/{terminalApplicationID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.operations.GetTerminalApplicationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        GetTerminalApplicationResponse res = sdk.terminalApplications().get()
                .terminalApplicationID("12345678-1234-1234-1234-123456789012")
                .call();

        if (res.terminalApplication().isPresent()) {
            System.out.println(res.terminalApplication().get());
        }
    }
}
```

### Parameters

| Parameter                            | Type                                 | Required                             | Description                          | Example                              |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `terminalApplicationID`              | *String*                             | :heavy_check_mark:                   | N/A                                  | 12345678-1234-1234-1234-123456789012 |

### Response

**[GetTerminalApplicationResponse](../../models/operations/GetTerminalApplicationResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## delete

Delete a specific terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="deleteTerminalApplication" method="delete" path="/terminal-applications/{terminalApplicationID}" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.operations.DeleteTerminalApplicationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        DeleteTerminalApplicationResponse res = sdk.terminalApplications().delete()
                .terminalApplicationID("12345678-1234-1234-1234-123456789012")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                            | Type                                 | Required                             | Description                          | Example                              |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `terminalApplicationID`              | *String*                             | :heavy_check_mark:                   | N/A                                  | 12345678-1234-1234-1234-123456789012 |

### Response

**[DeleteTerminalApplicationResponse](../../models/operations/DeleteTerminalApplicationResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/GenericError | 400, 409                   | application/json           |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## addSigningDigests

Add signing digests to an Android terminal application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/terminal-applications.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="addTerminalApplicationSigningDigests" method="post" path="/terminal-applications/{terminalApplicationID}/sha256-digests" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.AddTerminalApplicationSigningDigests;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.TerminalApplicationError;
import io.moov.sdk.models.operations.AddTerminalApplicationSigningDigestsResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws GenericError, TerminalApplicationError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        AddTerminalApplicationSigningDigestsResponse res = sdk.terminalApplications().addSigningDigests()
                .terminalApplicationID("12345678-1234-1234-1234-123456789012")
                .addTerminalApplicationSigningDigests(AddTerminalApplicationSigningDigests.builder()
                    .sha256Digests(List.of(
                        "<value 1>",
                        "<value 2>"))
                    .build())
                .call();

        if (res.terminalApplication().isPresent()) {
            System.out.println(res.terminalApplication().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             | Example                                                                                                 |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `terminalApplicationID`                                                                                 | *String*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     | 12345678-1234-1234-1234-123456789012                                                                    |
| `addTerminalApplicationSigningDigests`                                                                  | [AddTerminalApplicationSigningDigests](../../models/components/AddTerminalApplicationSigningDigests.md) | :heavy_check_mark:                                                                                      | N/A                                                                                                     |                                                                                                         |

### Response

**[AddTerminalApplicationSigningDigestsResponse](../../models/operations/AddTerminalApplicationSigningDigestsResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/GenericError             | 400, 409                               | application/json                       |
| models/errors/TerminalApplicationError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## createVersion

Register a new version of a terminal application. For Android applications, this is used to register a new version code of the application.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/terminal-applications.write` scope.

### Example Usage

<!-- UsageSnippet language="java" operationID="createTerminalApplicationVersion" method="post" path="/terminal-applications/{terminalApplicationID}/versions" -->
```java
package hello.world;

import io.moov.sdk.Moov;
import io.moov.sdk.models.components.Security;
import io.moov.sdk.models.components.TerminalApplicationVersion;
import io.moov.sdk.models.errors.GenericError;
import io.moov.sdk.models.errors.TerminalApplicationError;
import io.moov.sdk.models.operations.CreateTerminalApplicationVersionResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws GenericError, TerminalApplicationError, Exception {

        Moov sdk = Moov.builder()
                .security(Security.builder()
                    .username("")
                    .password("")
                    .build())
            .build();

        CreateTerminalApplicationVersionResponse res = sdk.terminalApplications().createVersion()
                .terminalApplicationID("12345678-1234-1234-1234-123456789012")
                .terminalApplicationVersion(TerminalApplicationVersion.builder()
                    .version("20440059")
                    .build())
                .call();

        if (res.terminalApplicationVersion().isPresent()) {
            System.out.println(res.terminalApplicationVersion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         | Example                                                                             |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `terminalApplicationID`                                                             | *String*                                                                            | :heavy_check_mark:                                                                  | N/A                                                                                 | 12345678-1234-1234-1234-123456789012                                                |
| `terminalApplicationVersion`                                                        | [TerminalApplicationVersion](../../models/components/TerminalApplicationVersion.md) | :heavy_check_mark:                                                                  | N/A                                                                                 | {<br/>"version": "20440059"<br/>}                                                   |

### Response

**[CreateTerminalApplicationVersionResponse](../../models/operations/CreateTerminalApplicationVersionResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/GenericError             | 400, 409                               | application/json                       |
| models/errors/TerminalApplicationError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |