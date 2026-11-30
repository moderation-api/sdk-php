# Channels.Policies

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel policies
* [update](#update) - Update channel policies
* [upgrade](#upgrade) - Upgrade a channel policy

## retrieve

List every policy the channel can use, on and off, with its settings. Call this first: each policy's `key` is what Update channel policies takes, and `available` says whether the plan and channel let it be turned on. `enabled` means the channel runs the policy; `flag` means its result can flag content (when false it only scores). Guidelines and wordlists have their own endpoints. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="getChannelPolicies" method="get" path="/channels/{id}/policies" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use ModerationApi;

$sdk = ModerationApi\ModerationApi::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->channels->policies->retrieve(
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

**[?Operations\GetChannelPoliciesResponse](../../Models/Operations/GetChannelPoliciesResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |

## update

Turn policies on or off and change their flag, threshold and settings, by `key` from Get channel policies. Only the policies you send change; settings you leave out keep their value. All changes are saved together, or none when one fails. To make a channel run only a custom guideline, turn the other policies off here and add the guideline with Update channel guidelines. Returns the full list as Get channel policies does. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateChannelPolicies" method="patch" path="/channels/{id}/policies" -->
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

$body = new Operations\UpdateChannelPoliciesRequestBody(
    policies: [
        new Operations\UpdateChannelPoliciesPolicy(
            key: 'toxicity',
            enabled: true,
            flag: true,
            threshold: 0.8,
        ),
        new Operations\UpdateChannelPoliciesPolicy(
            key: 'spam',
            enabled: true,
        ),
        new Operations\UpdateChannelPoliciesPolicy(
            key: 'profanity',
            enabled: false,
        ),
        new Operations\UpdateChannelPoliciesPolicy(
            key: 'sentiment',
            enabled: true,
        ),
    ],
);

$response = $sdk->channels->policies->update(
    id: '<id>',
    body: $body

);

if ($response->object !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                       | *string*                                                                                                   | :heavy_check_mark:                                                                                         | The ID of the channel.                                                                                     |
| `body`                                                                                                     | [Operations\UpdateChannelPoliciesRequestBody](../../Models/Operations/UpdateChannelPoliciesRequestBody.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |

### Response

**[?Operations\UpdateChannelPoliciesResponse](../../Models/Operations/UpdateChannelPoliciesResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\BadRequestError       | 400                          | application/json             |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |

## upgrade

Move the channel off a legacy policy onto the policy that replaces it (`upgradeTo` in Get channel policies). The new policy keeps the settings, scores the same, and the channel's rules read the new policy. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="php" operationID="upgradeChannelPolicy" method="post" path="/channels/{id}/policies/{policyId}/upgrade" -->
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



$response = $sdk->channels->policies->upgrade(
    id: '<id>',
    policyId: Operations\PolicyId::Illicit

);

if ($response->object !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *string*                                                                                                  | :heavy_check_mark:                                                                                        | The ID of the channel.                                                                                    |
| `policyId`                                                                                                | [Operations\PolicyId](../../Models/Operations/PolicyId.md)                                                | :heavy_check_mark:                                                                                        | The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded. |

### Response

**[?Operations\UpgradeChannelPolicyResponse](../../Models/Operations/UpgradeChannelPolicyResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Errors\BadRequestError       | 400                          | application/json             |
| Errors\AuthenticationError   | 401                          | application/json             |
| Errors\PermissionDeniedError | 403                          | application/json             |
| Errors\NotFoundError         | 404                          | application/json             |
| Errors\RateLimitError        | 429                          | application/json             |
| Errors\APIException          | 4XX, 5XX                     | \*/\*                        |