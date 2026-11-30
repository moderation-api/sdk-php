# Channels.Wordlists

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel wordlists
* [update](#update) - Update channel wordlists

## retrieve

List every wordlist in the organization, with whether the channel uses it and how it matches. To create a wordlist or add and remove its words, use the wordlist endpoints; then turn it on for the channel with Update channel wordlists. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="getChannelWordlists" method="get" path="/channels/{id}/wordlists" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use ModerationApi;

$sdk = ModerationApi\ModerationApi::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->channels->wordlists->retrieve(
    id: '<id>'
);

if ($response->object !== null) {
    // handle response
}
```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *string*               | :heavy_check_mark:     | The ID of the channel. |

### Response

**[?Operations\GetChannelWordlistsResponse](../../Models/Operations/GetChannelWordlistsResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |

## update

Make the channel use wordlists or stop using them, and set how each one matches. Only the wordlists you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateChannelWordlists" method="patch" path="/channels/{id}/wordlists" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use ModerationApi;
use ModerationApi\Models\Operations;

$sdk = ModerationApi\ModerationApi::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$body = new Operations\UpdateChannelWordlistsRequestBody(
    wordlists: [
        new Operations\Wordlist(
            wordlistId: 'clx8k2v0e000308l4b1yq9n2c',
            enabled: true,
            type: Operations\UpdateChannelWordlistsType::BlockList,
            mask: '***',
        ),
    ],
);

$response = $sdk->channels->wordlists->update(
    id: '<id>',
    body: $body

);

if ($response->object !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                         | *string*                                                                                                     | :heavy_check_mark:                                                                                           | The ID of the channel.                                                                                       |
| `body`                                                                                                       | [Operations\UpdateChannelWordlistsRequestBody](../../Models/Operations/UpdateChannelWordlistsRequestBody.md) | :heavy_check_mark:                                                                                           | N/A                                                                                                          |

### Response

**[?Operations\UpdateChannelWordlistsResponse](../../Models/Operations/UpdateChannelWordlistsResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\BadRequestError       | 400                          | application/json             |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |