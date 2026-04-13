
# Getting Started with Fortis API

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install fortis-apimatic-sdk@1.0.5
```

For additional package details, see the [Npm page for the fortis-apimatic-sdk@1.0.5 npm](https://www.npmjs.com/package/fortis-apimatic-sdk/v/1.0.5).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| userIdCredentials | [`UserIdCredentials`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature.md) | The credential object for userId |
| userApiKeyCredentials | [`UserApiKeyCredentials`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-1.md) | The credential object for userApiKey |
| developerIdCredentials | [`DeveloperIdCredentials`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-2.md) | The credential object for developerId |
| accessTokenCredentials | [`AccessTokenCredentials`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-3.md) | The credential object for accessToken |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, Environment, LogLevel } from 'fortis-apimatic-sdk';

const client = new Client({
  userIdCredentials: {
    'user-id': 'user-id'
  },
  userApiKeyCredentials: {
    'user-api-key': 'user-api-key'
  },
  developerIdCredentials: {
    'developer-id': 'developer-id'
  },
  accessTokenCredentials: {
    'access-token': 'access-token'
  },
  timeout: 0,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'fortis-apimatic-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'fortis-apimatic-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |
| Environment2 | - |

## Authorization

This API uses the following authentication schemes.

* [`user-id (Custom Header Signature)`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature.md)
* [`user-api-key (Custom Header Signature)`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-1.md)
* [`developer-id (Custom Header Signature)`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-2.md)
* [`access-token (Custom Header Signature)`](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/auth/custom-header-signature-3.md)

## List of APIs

* [Async Processing](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/async-processing.md)
* [Declined Recurring Transactions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/declined-recurring-transactions.md)
* [Device Terms](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/device-terms.md)
* [Full Boarding](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/full-boarding.md)
* [3 DS Authentication](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/3-ds-authentication.md)
* [3 DS Transactions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/3-ds-transactions.md)
* [Merchant Deposits](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/merchant-deposits.md)
* [On Boarding](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/on-boarding.md)
* [Payment Card Reader Token](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/payment-card-reader-token.md)
* [Quick Invoices](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/quick-invoices.md)
* [Transaction ACH Retries](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transaction-ach-retries.md)
* [Transactions-ACH](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-ach.md)
* [Transactions-Cash](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-cash.md)
* [Transactions-Credit Card](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-credit-card.md)
* [Transactions-EBT Card](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-ebt-card.md)
* [Transactions-Read](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-read.md)
* [Level 3 Data](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/level-3-data.md)
* [Transactions-Updates](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/transactions-updates.md)
* [User Verifications](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/user-verifications.md)
* [Apple Pay Validate Merchant](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/apple-pay-validate-merchant.md)
* [Merchant Details](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/merchant-details.md)
* [Batches](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/batches.md)
* [Contacts](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/contacts.md)
* [Elements](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/elements.md)
* [Locations](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/locations.md)
* [Paylinks](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/paylinks.md)
* [Recurring](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/recurring.md)
* [Signatures](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/signatures.md)
* [Tags](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/tags.md)
* [Terminals](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/terminals.md)
* [Tickets](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/tickets.md)
* [Tokens](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/tokens.md)
* [Users](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/users.md)
* [Webhooks](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/controllers/webhooks.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/fortis-apimatic-js-sdk/tree/1.0.5/doc/api-error.md)

