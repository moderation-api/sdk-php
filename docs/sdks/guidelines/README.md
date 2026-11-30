# Channels.Guidelines

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel guidelines
* [update](#update) - Update channel guidelines

## retrieve

List the channel's guidelines. A guideline is a custom policy written in plain words: an AI model checks each message against its instructions and flags it when it matches. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="getChannelGuidelines" method="get" path="/channels/{id}/guidelines" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use ModerationApi;

$sdk = ModerationApi\ModerationApi::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->channels->guidelines->retrieve(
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

**[?Operations\GetChannelGuidelinesResponse](../../Models/Operations/GetChannelGuidelinesResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |

## update

Add, change or delete guidelines by key. A new key adds a guideline and needs `instructions`; an existing key changes it; `enabled: false` deletes it with its instructions. Write instructions as one or two plain sentences that say what to flag. The key shows in results and rules, so use a short name such as `sales_pitch`. Only the guidelines you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateChannelGuidelines" method="patch" path="/channels/{id}/guidelines" -->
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

$body = new Operations\UpdateChannelGuidelinesRequestBody(
    guidelines: [
        new Operations\UpdateChannelGuidelinesGuideline(
            key: 'sales_pitch',
            enabled: true,
            instructions: 'Flag messages that try to sell a product or service, or ask people to contact the sender to buy something.',
        ),
        new Operations\UpdateChannelGuidelinesGuideline(
            key: 'old_rule',
            enabled: false,
        ),
    ],
);

$response = $sdk->channels->guidelines->update(
    id: '<id>',
    body: $body

);

if ($response->object !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | The ID of the channel.                                                                                         |
| `body`                                                                                                         | [Operations\UpdateChannelGuidelinesRequestBody](../../Models/Operations/UpdateChannelGuidelinesRequestBody.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |

### Response

**[?Operations\UpdateChannelGuidelinesResponse](../../Models/Operations/UpdateChannelGuidelinesResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\BadRequestError       | 400                          | application/json             |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |