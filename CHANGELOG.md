# Changelog

## 1.9.0 (2026-12-17)

Full Changelog: [v1.8.0...v1.9.0](https://github.com/moderation-api/sdk-php/compare/v1.8.0...v1.9.0)

### API changes

- `GET /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `GET /webhooks`: added the new `CONTENT_REJECTED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- webhook `content.allowed` added
- webhook `content.rejected` added
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`

## 1.8.0 (2026-12-14)

Full Changelog: [v1.7.0...v1.8.0](https://github.com/moderation-api/sdk-php/compare/v1.7.0...v1.8.0)

### API changes

- webhook `queue_item.new` added
- `POST webhook:author.action`: added the new required request property `data/object/moderator`
- `POST webhook:author.blocked`: added the new required request property `data/object/moderator`
- `POST webhook:author.suspended`: added the new required request property `data/object/moderator`
- `POST webhook:author.unblocked`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.action`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.action`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new optional request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new required request property `data/object/item/severity`

## 1.7.0 (2026-12-02)

Full Changelog: [v1.6.0...v1.7.0](https://github.com/moderation-api/sdk-php/compare/v1.6.0...v1.7.0)

### ⚠ Breaking changes

- `POST webhook:campaign.new_brand_name`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.new_website`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.paused`: added the new required request property `data/object/useCases`
- `POST webhook:campaign.resumed`: added the new required request property `data/object/useCases`
- `POST webhook:campaign_cluster.allowed`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.new`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.rejected`: added the new required request property `data/object/campaign/useCases`

### API changes

- `POST webhook:campaign.new_brand_name`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.new_website`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.paused`: removed the request property `data/object/useCase`
- `POST webhook:campaign.resumed`: removed the request property `data/object/useCase`
- `POST webhook:campaign_cluster.allowed`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.new`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.rejected`: removed the request property `data/object/campaign/useCase`
- a breaking change was detected but the version is still `1.1.0`
- `GET /brands`: endpoint added
- `POST /brands`: endpoint added
- `DELETE /brands/{id}`: endpoint added
- `GET /brands/{id}`: endpoint added
- `PUT /brands/{id}`: endpoint added
- `GET /campaigns`: endpoint added
- `POST /campaigns`: endpoint added
- `DELETE /campaigns/{id}`: endpoint added
- `GET /campaigns/{id}`: endpoint added
- `PUT /campaigns/{id}`: endpoint added

## 1.6.0 (2026-11-30)

Full Changelog: [v1.5.0...v1.6.0](https://github.com/moderation-api/sdk-php/compare/v1.5.0...v1.6.0)

### API changes

- `GET /webhooks`: added the new `BRAND_BLOCKED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `BRAND_ENABLED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- a breaking change was detected but the version is still `1.1.0`
- webhook `brand.blocked` added
- webhook `brand.enabled` added
- webhook `campaign.new_brand_name` added
- webhook `campaign.new_website` added
- webhook `campaign.paused` added
- webhook `campaign.resumed` added
- webhook `campaign_cluster.allowed` added
- webhook `campaign_cluster.new` added
- webhook `campaign_cluster.rejected` added
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`

## 1.5.0 (2026-11-30)

Full Changelog: [v1.4.0...v1.5.0](https://github.com/moderation-api/sdk-php/compare/v1.4.0...v1.5.0)

### API changes

- `GET /actions`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/automation`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/automation`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/policies`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/policies`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/summary`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/summary`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/volumes`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/volumes`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/block`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/suspend`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/unblock`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /channels/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/allow`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/reject`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /feedback`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `brand_block` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_drift` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_paused` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/image`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/text`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /projects/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/api-keys`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/api-keys`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{projectId}/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/items`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/stats`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- a breaking change was detected but the version is still `1.1.0`
- `GET /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `GET /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the new optional request property `casebookRuleEnabled`
- `PUT /channels/{id}`: added the new optional request property `casebookRulePosition`
- `PUT /channels/{id}`: added the new optional request property `ruleDefaultAction`
- `PUT /channels/{id}`: added the new optional request property `ruleEvaluationMode`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdBlock`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdReview`
- `PUT /channels/{id}`: added the new optional request property `severityTriageEnabled`
- `PUT /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /channels/{id}/guidelines`: endpoint added
- `PATCH /channels/{id}/guidelines`: endpoint added
- `GET /channels/{id}/policies`: endpoint added
- `PATCH /channels/{id}/policies`: endpoint added
- `POST /channels/{id}/policies/{policyId}/upgrade`: endpoint added
- `GET /channels/{id}/rules`: endpoint added
- `POST /channels/{id}/rules`: endpoint added
- `GET /channels/{id}/rules/fields`: endpoint added
- `POST /channels/{id}/rules/simulate`: endpoint added
- `GET /channels/{id}/wordlists`: endpoint added
- `PATCH /channels/{id}/wordlists`: endpoint added
- `POST /moderate`: added the new optional request property `campaign`
- `POST /moderate`: added the optional property `campaign` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRuleEnabled` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRulePosition` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleDefaultAction` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleEvaluationMode` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdBlock` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdReview` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityTriageEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /queue/{id}/items`: added the new enum value `ROBOCALL_DESC` to the `query` request parameter `sort`
- `DELETE /rules/{id}`: endpoint added
- `GET /rules/{id}`: endpoint added
- `PUT /rules/{id}`: endpoint added

## 1.4.0 (2026-10-29)

Full Changelog: [v1.3.0...v1.4.0](https://github.com/moderation-api/sdk-php/compare/v1.3.0...v1.4.0)

### API changes

- `POST /moderate`: added the new `hidden_lookalike` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the new `leetspeak` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `DELETE /wordlist/{id}`: endpoint added

## 1.3.0 (2026-10-28)

Full Changelog: [v1.2.0...v1.3.0](https://github.com/moderation-api/sdk-php/compare/v1.2.0...v1.3.0)

### API changes

- `POST /actions/execute`: added the new optional request property `createCasebookCase`
- `POST /actions/execute`: added the new optional request property `moderator`
- `POST /authors/{id}/block`: endpoint added
- `POST /authors/{id}/suspend`: endpoint added
- `POST /authors/{id}/unblock`: endpoint added
- `POST /content/{id}/allow`: endpoint added
- `POST /content/{id}/reject`: endpoint added

## 1.2.0 (2026-10-26)

Full Changelog: [v1.1.1...v1.2.0](https://github.com/moderation-api/sdk-php/compare/v1.1.1...v1.2.0)

### ⚠ Breaking changes

- `GET /authors`: removed the enum value `reportCount` from the `query` request parameter `sortBy`
- `GET /queue/{id}`: the response property `queue/description` became nullable for the status `200`
- `GET /queue/{id}`: removed the required property `queue/filter` from the response with the `200` status
- `GET /queue/{id}/items`: added `subschema #1, subschema #2` to the `data/items/content` response property `anyOf` list for the response status `200`
- `GET /queue/{id}/items`: the response property `data/items/authorId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/labels/items/flagged` became optional for the status `200`
- `GET /queue/{id}/items`: the `data/items/content` response's property `type` changed from `string` to `any` for status `200`
- `POST /queue/{id}/items/{itemId}/resolve`: removed the request body
- `POST /queue/{id}/items/{itemId}/unresolve`: removed the request body
- `GET /queue/{id}/stats`: the response property `topReviewers/items/name` became nullable for the status `200`
- `GET /queue/{id}/stats`: the response property `topReviewers/items/userId` became nullable for the status `200`
- `GET /queue/{id}/stats`: removed the required property `actionStats` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `reviewStats/averageTimeToReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/averageTimePerReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/topActions` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `trends/flaggedContentTrends` from the response with the `200` status

### API changes

- `GET /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /moderate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: deleted the `query` request parameter `contentTypes`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortDirection`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortField`
- a breaking change was detected but the version is still `1.1.0`
- `GET /analytics/authors`: endpoint added
- `GET /analytics/automation`: endpoint added
- `GET /analytics/channels`: endpoint added
- `GET /analytics/policies`: endpoint added
- `GET /analytics/summary`: endpoint added
- `GET /analytics/volumes`: endpoint added
- `POST /feedback`: endpoint added
- `POST /projects/{id}/api-keys`: endpoint added
- `GET /queue`: endpoint added
- `GET /queue/{id}`: the `queue/resolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/totalItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/unresolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: added the required property `queue/isDefault` to the response with the `200` status
- `GET /queue/{id}/items`: added the new optional `query` request parameter `sort`
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/manual` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/matches` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/shadow_flagged` to the response with the `200` status
- `GET /queue/{id}/items`: removed the optional property `data/items/actions` from the response with the `200` status
- `GET /queue/{id}/items`: the response property `data/items/authorId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became required for the status `200`
- `GET /queue/{id}/items`: added the required property `data/items/contentId` to the response with the `200` status
- `GET /queue/{id}/items`: added the required property `data/items/severity` to the response with the `200` status
- `POST /queue/{id}/items/resolve`: endpoint added
- `POST /queue/{id}/items/{itemId}/resolve`: removed the optional property `comment` from the response with the `200` status
- `POST /queue/{id}/items/{itemId}/unresolve`: the `status` response property for the response status `200` was restricted to a list of enum values
- `GET /queue/{id}/stats`: removed the optional property `topReviewers/items/accuracyScore` from the response with the `200` status
- `GET /queue/{id}/stats`: the `reviewStats/totalPending` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `reviewStats/totalReviewed` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `topReviewers/items/reviewCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `trends/dailyReviewCounts/items/count` response's property `type` was narrowed from `number` to `integer` for status `200`
- `POST /wordlist`: endpoint added

## 1.1.1 (2026-10-22)

Full Changelog: [v1.1.0...v1.1.1](https://github.com/moderation-api/sdk-php/compare/v1.1.0...v1.1.1)

### Chores

- Update the generated code.

## 1.1.0 (2026-10-22)

Full Changelog: [v1.0.0...v1.1.0](https://github.com/moderation-api/sdk-php/compare/v1.0.0...v1.1.0)

### API changes

- Update to the latest API spec.

## 1.0.0 (2026-10-22)

The first stable version of the PHP SDK. Read the breaking changes before you upgrade.

```bash
composer require moderation-api/sdk-php:^1.0
```

### PHP-specific changes

- Requires PHP 8.2 or later (was 8.1).
- The namespace is `ModerationApi` (was `ModerationAPI`). Create the client with `ModerationApi\ModerationApi::builder()->setSecurity($key)->build()`.
- Requests are typed objects, for example `new Operations\SubmitContentRequest(content: new Operations\TextRequest(text: '...'))`, and responses carry the result in `->object`.
- Verify webhooks with `ModerationApi\WebhookSignature::constructEvent($payload, $signature)`.
### What's new

- **Covers the whole API**, including the management API (`projects`, `channels`), wordlists and the review queue.
- **Automatic pagination.** List methods return an iterator that fetches the next page for you.
- **Clear errors.** One error class per HTTP status (`BadRequestError`, `NotFoundError`, `RateLimitError`, ...). Every error has a specific `code` (for example `invalid_api_key`, `quota_exceeded` or `author_not_found`), a `request_id` and a `doc_url`. See [Errors](https://docs.moderationapi.com/api-reference/errors).
- **Retries** with exponential backoff on `429` and `5xx`, and timeouts per client or per request.
- **Webhook verification** that reads the secret from `MODAPI_WEBHOOK_SECRET`.

### Breaking changes

The SDK is now generated from our OpenAPI spec with a new generator. Most calls keep their names, but check these:

- **List responses** are `{ data, pagination }` instead of a plain array or a resource-specific shape, and list methods take `page` and `pageSize`.
- **Errors** have a new body: `code` is the specific error code, not the HTTP category. The old `data` field is gone.
- **Renamed:** `account.list` is now `account.retrieve`, and `actions.execute.execute` is now `actions.execute`.
- **Removed:** `actions.execute.executeByID` (use `actions.execute` with `actionId` or `actionKey`), `auth.*`, and `content.stream` (see [Real-time voice](https://docs.moderationapi.com/content-moderation/real-time-voice)).
- **Organization keys** work only with `projects` and `channels`; project keys work with everything else. Use one client per key. See the README.

The license is unchanged: Apache-2.0.

## 0.41.0 (2026-09-15)

Full Changelog: [v0.40.0...v0.41.0](https://github.com/moderation-api/sdk-php/compare/v0.40.0...v0.41.0)

### Features

* **api:** api update ([c9a29e6](https://github.com/moderation-api/sdk-php/commit/c9a29e6a195bbb68863b7ca1acaa8d3667dff182))
* **api:** api update ([0bf7d7a](https://github.com/moderation-api/sdk-php/commit/0bf7d7ad30a1b5863420323d3ba65ffd973e35e4))

## 0.40.0 (2026-08-28)

Full Changelog: [v0.39.0...v0.40.0](https://github.com/moderation-api/sdk-php/compare/v0.39.0...v0.40.0)

### Features

* **api:** api update ([941a10f](https://github.com/moderation-api/sdk-php/commit/941a10f22a5387ed233b45f8c06e7b9a2a8196a5))

## 0.39.0 (2026-08-27)

Full Changelog: [v0.38.0...v0.39.0](https://github.com/moderation-api/sdk-php/compare/v0.38.0...v0.39.0)

### Features

* **api:** api update ([894ead0](https://github.com/moderation-api/sdk-php/commit/894ead05978558c2233f61ad7ecdc757b8d4c86f))

## 0.38.0 (2026-08-27)

Full Changelog: [v0.37.0...v0.38.0](https://github.com/moderation-api/sdk-php/compare/v0.37.0...v0.38.0)

### Features

* **api:** api update ([19d8338](https://github.com/moderation-api/sdk-php/commit/19d8338126a50db7d9ee3a952d899fe1601e0f61))

## 0.37.0 (2026-08-26)

Full Changelog: [v0.36.0...v0.37.0](https://github.com/moderation-api/sdk-php/compare/v0.36.0...v0.37.0)

### Features

* **api:** api update ([33e942b](https://github.com/moderation-api/sdk-php/commit/33e942baaba8959aa7e93d2c25475665b9550e03))

## 0.36.0 (2026-08-24)

Full Changelog: [v0.35.0...v0.36.0](https://github.com/moderation-api/sdk-php/compare/v0.35.0...v0.36.0)

### Features

* **api:** api update ([7c6160f](https://github.com/moderation-api/sdk-php/commit/7c6160f746f160770efd317d6ade17c7f111ad4a))

## 0.35.0 (2026-08-21)

Full Changelog: [v0.34.0...v0.35.0](https://github.com/moderation-api/sdk-php/compare/v0.34.0...v0.35.0)

### Features

* **api:** api update ([d0ce6ab](https://github.com/moderation-api/sdk-php/commit/d0ce6ab545602cdc4d0af79471732d2527248550))

## 0.34.0 (2026-08-20)

Full Changelog: [v0.33.1...v0.34.0](https://github.com/moderation-api/sdk-php/compare/v0.33.1...v0.34.0)

### Features

* **api:** webhooks and stream ([0f5e062](https://github.com/moderation-api/sdk-php/commit/0f5e0620df0e1a485996e0981fdf29a8dfce0acf))

## 0.33.1 (2026-08-18)

Full Changelog: [v0.33.0...v0.33.1](https://github.com/moderation-api/sdk-php/compare/v0.33.0...v0.33.1)

### Chores

* **internal:** codegen related update ([d83f1db](https://github.com/moderation-api/sdk-php/commit/d83f1dbabc1fa405978638cfeb8715134d724ac0))

## 0.33.0 (2026-08-14)

Full Changelog: [v0.32.0...v0.33.0](https://github.com/moderation-api/sdk-php/compare/v0.32.0...v0.33.0)

### Features

* **api:** api update ([646aee0](https://github.com/moderation-api/sdk-php/commit/646aee0f68dc37fa7496675adf9cc85490f88ace))


### Chores

* **internal:** codegen related update ([510d5b3](https://github.com/moderation-api/sdk-php/commit/510d5b3110e0efdb35edad60b9404f842e154939))

## 0.32.0 (2026-08-13)

Full Changelog: [v0.31.0...v0.32.0](https://github.com/moderation-api/sdk-php/compare/v0.31.0...v0.32.0)

### Features

* **api:** api update ([151ae7b](https://github.com/moderation-api/sdk-php/commit/151ae7b7a4143d2741fb1e22be4a623f54c2b8ca))

## 0.31.0 (2026-08-07)

Full Changelog: [v0.30.0...v0.31.0](https://github.com/moderation-api/sdk-php/compare/v0.30.0...v0.31.0)

### Features

* **api:** api update ([3a387c4](https://github.com/moderation-api/sdk-php/commit/3a387c4d7764d704f3d8a388743b6c1fa06319ae))

## 0.30.0 (2026-08-04)

Full Changelog: [v0.29.0...v0.30.0](https://github.com/moderation-api/sdk-php/compare/v0.29.0...v0.30.0)

### Features

* **api:** api update ([251b7d9](https://github.com/moderation-api/sdk-php/commit/251b7d9f35f3235d15a0433288ef2c3ad46e1b9f))

## 0.29.0 (2026-07-23)

Full Changelog: [v0.28.0...v0.29.0](https://github.com/moderation-api/sdk-php/compare/v0.28.0...v0.29.0)

### Features

* **api:** api update ([7b21c4a](https://github.com/moderation-api/sdk-php/commit/7b21c4af688e74f5abda338cda2a7461a7970bda))

## 0.28.0 (2026-07-23)

Full Changelog: [v0.27.0...v0.28.0](https://github.com/moderation-api/sdk-php/compare/v0.27.0...v0.28.0)

### Features

* **api:** api update ([8f51886](https://github.com/moderation-api/sdk-php/commit/8f51886941635dbf6ef376f26f55fedac6ec926d))

## 0.27.0 (2026-07-20)

Full Changelog: [v0.26.0...v0.27.0](https://github.com/moderation-api/sdk-php/compare/v0.26.0...v0.27.0)

### Features

* **api:** api update ([749529e](https://github.com/moderation-api/sdk-php/commit/749529e01d0a5bd36251b56c6d50c83deb99fb38))

## 0.26.0 (2026-07-20)

Full Changelog: [v0.25.0...v0.26.0](https://github.com/moderation-api/sdk-php/compare/v0.25.0...v0.26.0)

### Features

* **api:** api update ([eb2dc2d](https://github.com/moderation-api/sdk-php/commit/eb2dc2d064bdb310b2b14dcb301550cc20661b88))

## 0.25.0 (2026-07-20)

Full Changelog: [v0.24.0...v0.25.0](https://github.com/moderation-api/sdk-php/compare/v0.24.0...v0.25.0)

### Features

* **api:** api update ([c3f59dc](https://github.com/moderation-api/sdk-php/commit/c3f59dcb053059d3656e9b0c452c7ebd9791497d))

## 0.24.0 (2026-07-18)

Full Changelog: [v0.23.0...v0.24.0](https://github.com/moderation-api/sdk-php/compare/v0.23.0...v0.24.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([ce92779](https://github.com/moderation-api/sdk-php/commit/ce92779dff8dbcfdbc20a60ba0db9e75d0fd6581))

## 0.23.0 (2026-06-18)

Full Changelog: [v0.22.0...v0.23.0](https://github.com/moderation-api/sdk-php/compare/v0.22.0...v0.23.0)

### Features

* **api:** api update ([f83c051](https://github.com/moderation-api/sdk-php/commit/f83c051deb17c543958f4790fbae5b4f4bce831d))

## 0.22.0 (2026-06-02)

Full Changelog: [v0.21.0...v0.22.0](https://github.com/moderation-api/sdk-php/compare/v0.21.0...v0.22.0)

### Features

* **api:** api update ([bb93572](https://github.com/moderation-api/sdk-php/commit/bb93572f6223dc8b60bb06e14cc97e562d384daa))

## 0.21.0 (2026-06-02)

Full Changelog: [v0.20.0...v0.21.0](https://github.com/moderation-api/sdk-php/compare/v0.20.0...v0.21.0)

### Features

* **api:** api update ([b376b1d](https://github.com/moderation-api/sdk-php/commit/b376b1d8336566576a93cd16c54186ef22f62bb5))

## 0.20.0 (2026-06-02)

Full Changelog: [v0.19.0...v0.20.0](https://github.com/moderation-api/sdk-php/compare/v0.19.0...v0.20.0)

### Features

* **api:** api update ([247b4cf](https://github.com/moderation-api/sdk-php/commit/247b4cf8bace8c77249b90de09e3eccfa7692e2e))

## 0.19.0 (2026-06-01)

Full Changelog: [v0.18.0...v0.19.0](https://github.com/moderation-api/sdk-php/compare/v0.18.0...v0.19.0)

### Features

* **api:** api update ([45ae684](https://github.com/moderation-api/sdk-php/commit/45ae6847cf56c7bc1b59025be1510b6e997a1c9a))

## 0.18.0 (2026-05-19)

Full Changelog: [v0.17.1...v0.18.0](https://github.com/moderation-api/sdk-php/compare/v0.17.1...v0.18.0)

### Features

* **api:** api update ([c085de0](https://github.com/moderation-api/sdk-php/commit/c085de01b60348f21a6b50e051d60daf5df53f40))

## 0.17.1 (2026-05-12)

Full Changelog: [v0.17.0...v0.17.1](https://github.com/moderation-api/sdk-php/compare/v0.17.0...v0.17.1)

### Bug Fixes

* guzzle requires special handling to enable streaming ([b1aa461](https://github.com/moderation-api/sdk-php/commit/b1aa46133e842c3d12f3bb202a11e7cd8eb0ffa3))

## 0.17.0 (2026-05-08)

Full Changelog: [v0.16.0...v0.17.0](https://github.com/moderation-api/sdk-php/compare/v0.16.0...v0.17.0)

### Features

* **api:** api update ([2ec39e3](https://github.com/moderation-api/sdk-php/commit/2ec39e3646d12ba5c1ae2a4d396e15b624050873))

## 0.16.0 (2026-05-08)

Full Changelog: [v0.15.0...v0.16.0](https://github.com/moderation-api/sdk-php/compare/v0.15.0...v0.16.0)

### Features

* **api:** manual updates ([1367008](https://github.com/moderation-api/sdk-php/commit/1367008288383ae72f728c0bef059f04e1c8d9be))

## 0.15.0 (2026-05-08)

Full Changelog: [v0.14.0...v0.15.0](https://github.com/moderation-api/sdk-php/compare/v0.14.0...v0.15.0)

### Features

* **api:** api update ([17faaf9](https://github.com/moderation-api/sdk-php/commit/17faaf9b681814bfee3f0db99f12554f62ff3e47))

## 0.14.0 (2026-05-06)

Full Changelog: [v0.13.0...v0.14.0](https://github.com/moderation-api/sdk-php/compare/v0.13.0...v0.14.0)

### Features

* **api:** api update ([4d5e300](https://github.com/moderation-api/sdk-php/commit/4d5e300c889df67c5778efc69dcfaca52f54e2b0))

## 0.13.0 (2026-05-06)

Full Changelog: [v0.12.0...v0.13.0](https://github.com/moderation-api/sdk-php/compare/v0.12.0...v0.13.0)

### Features

* **api:** api update ([310af04](https://github.com/moderation-api/sdk-php/commit/310af04e579e4ce88191363cfa2bbb43b2ded418))
* support setting headers via env ([ecf2343](https://github.com/moderation-api/sdk-php/commit/ecf2343555c3471a0391ed5c47a0bac53276ca5c))


### Bug Fixes

* **release:** use canonical GitHub URL in Packagist publish script ([d7cc502](https://github.com/moderation-api/sdk-php/commit/d7cc502f0a15686973504f9651b6e48b5736230e))
* revert enum parsing change that lead to unconditional failure ([2b7940c](https://github.com/moderation-api/sdk-php/commit/2b7940cb3ee83e404b2ba0e926d511a30e99b5ca))

## 0.12.0 (2026-04-24)

Full Changelog: [v0.11.3...v0.12.0](https://github.com/moderation-api/sdk-php/compare/v0.11.3...v0.12.0)

### Features

* **api:** api update ([7ac5a57](https://github.com/moderation-api/sdk-php/commit/7ac5a5735852a169496b45c37438aa49a3fa7551))

## 0.11.3 (2026-04-18)

Full Changelog: [v0.11.2...v0.11.3](https://github.com/moderation-api/sdk-php/compare/v0.11.2...v0.11.3)

### Bug Fixes

* populate enum-typed properties with enum instances ([9187f82](https://github.com/moderation-api/sdk-php/commit/9187f8218b177950d895987b087d3ee6b742aaf4))

## 0.11.2 (2026-04-18)

Full Changelog: [v0.11.1...v0.11.2](https://github.com/moderation-api/sdk-php/compare/v0.11.1...v0.11.2)

### Bug Fixes

* **client:** resolve serialization issue with unions and enums ([c03ba75](https://github.com/moderation-api/sdk-php/commit/c03ba75a951df565d5b6734f3fd581d356cfccfd))

## 0.11.1 (2026-04-11)

Full Changelog: [v0.11.0...v0.11.1](https://github.com/moderation-api/sdk-php/compare/v0.11.0...v0.11.1)

### Bug Fixes

* **client:** properly generate file params ([f43ba52](https://github.com/moderation-api/sdk-php/commit/f43ba52bef296efe989e3d716f4dd6a70e812595))

## 0.11.0 (2026-03-31)

Full Changelog: [v0.10.0...v0.11.0](https://github.com/moderation-api/sdk-php/compare/v0.10.0...v0.11.0)

### Features

* **api:** api update ([061ff7c](https://github.com/moderation-api/sdk-php/commit/061ff7cb37ad9c1d08da38540773c9b706c79c79))


### Chores

* **internal:** tweak CI branches ([5926e74](https://github.com/moderation-api/sdk-php/commit/5926e744944c7ed424579cfa943c5a0a41930f06))

## 0.10.0 (2026-03-16)

Full Changelog: [v0.9.0...v0.10.0](https://github.com/moderation-api/sdk-php/compare/v0.9.0...v0.10.0)

### Features

* **api:** api update ([56bebd7](https://github.com/moderation-api/sdk-php/commit/56bebd7744e60e179eae796ab5eb41667574b92f))


### Chores

* **internal:** codegen related update ([5ef0410](https://github.com/moderation-api/sdk-php/commit/5ef04106c2b4ab4c3d3eeff8c13798016aefca5a))

## 0.9.0 (2026-03-03)

Full Changelog: [v0.8.0...v0.9.0](https://github.com/moderation-api/sdk-php/compare/v0.8.0...v0.9.0)

### Features

* **api:** api update ([6312a28](https://github.com/moderation-api/sdk-php/commit/6312a28d96040139078a3db3d01c6167d89be556))


### Chores

* **internal:** upgrade phpunit ([6a808b4](https://github.com/moderation-api/sdk-php/commit/6a808b430727b89ca9ddaaa20043075f03a8452f))

## 0.8.0 (2026-02-23)

Full Changelog: [v0.7.1...v0.8.0](https://github.com/moderation-api/sdk-php/compare/v0.7.1...v0.8.0)

### Features

* **api:** api update ([a6ec088](https://github.com/moderation-api/sdk-php/commit/a6ec0885225ae950277829afc69986e92f752e67))

## 0.7.1 (2026-02-20)

Full Changelog: [v0.7.0...v0.7.1](https://github.com/moderation-api/sdk-php/compare/v0.7.0...v0.7.1)

### Chores

* update mock server docs ([497f083](https://github.com/moderation-api/sdk-php/commit/497f0832fa69f666332f9e533304ecef044de57b))

## 0.7.0 (2026-02-20)

Full Changelog: [v0.6.0...v0.7.0](https://github.com/moderation-api/sdk-php/compare/v0.6.0...v0.7.0)

### Features

* **api:** api update ([c14acbd](https://github.com/moderation-api/sdk-php/commit/c14acbdd4629949741d09844179ad7340ef031e8))


### Chores

* **internal:** remove mock server code ([e31efc6](https://github.com/moderation-api/sdk-php/commit/e31efc645e253b254f8fe91c76a105e9e72c2ff5))
* **release:** add packagist trigger on published release ([7f1cbff](https://github.com/moderation-api/sdk-php/commit/7f1cbffe57af54ddf5f22a108843f293664171ba))

## 0.6.0 (2026-02-06)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/moderation-api/sdk-php/compare/v0.5.0...v0.6.0)

### Features

* **api:** api update ([9bac1c1](https://github.com/moderation-api/sdk-php/commit/9bac1c10cfd4531d2ba6c7b8c2e03e7285cf48fb))

## 0.5.0 (2026-02-03)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/moderation-api/sdk-php/compare/v0.4.0...v0.5.0)

### Features

* use `$_ENV` aware getenv helper ([74f3ced](https://github.com/moderation-api/sdk-php/commit/74f3ced21bafe42f2be6ced3dcaedb5768eddf9f))


### Chores

* **internal:** php cs fixer should not be memory limited ([d6b7284](https://github.com/moderation-api/sdk-php/commit/d6b7284ff014ceac8dbac28c8a46aad5da2a3ffe))

## 0.4.0 (2026-01-31)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/moderation-api/sdk-php/compare/v0.3.0...v0.4.0)

### ⚠ BREAKING CHANGES

* replace special flag type `omittable` with just `null`
* use aliases for phpstan types
* improve identifier renaming for names that clash with builtins

### Features

* add idempotency header support ([4b941bd](https://github.com/moderation-api/sdk-php/commit/4b941bd0c16b8fe812da9ad660d49a4cb24e936d))
* **api:** api update ([4e4f842](https://github.com/moderation-api/sdk-php/commit/4e4f8424fce03d262c50b50b060b8103c41f4d0e))
* **api:** api update ([859828f](https://github.com/moderation-api/sdk-php/commit/859828f8d807016ae945da409a699e399236640c))
* **api:** api update ([c7142a7](https://github.com/moderation-api/sdk-php/commit/c7142a7b0a048a20c420d935420f9108b7546088))
* improve identifier renaming for names that clash with builtins ([8028859](https://github.com/moderation-api/sdk-php/commit/8028859af7460243fc4c23f2e2541ff65ba542d6))
* improved phpstan type annotations ([1e1c3c6](https://github.com/moderation-api/sdk-php/commit/1e1c3c6816b004ce6126a7d757a2c8c4cbf4c40f))
* replace special flag type `omittable` with just `null` ([5294f9f](https://github.com/moderation-api/sdk-php/commit/5294f9fe1ceeb4443c20c709a6a6e1e7e269d53b))
* simplify and make the phpstan types more consistent ([0735967](https://github.com/moderation-api/sdk-php/commit/07359676f9a4e714a1ea6e06cbd39a03563f7980))
* support unwrapping envelopes ([50fbe5d](https://github.com/moderation-api/sdk-php/commit/50fbe5dfebbe02573f73df5c190512a0e566784d))
* use aliases for phpstan types ([e17e879](https://github.com/moderation-api/sdk-php/commit/e17e879f4fd01c07356de5ed18f2021ad9e5e426))


### Bug Fixes

* a number of serialization errors ([4a43323](https://github.com/moderation-api/sdk-php/commit/4a4332385de4fd74a5b6d6499fc915d6ad3b5ade))
* correctly serialize dates ([8b350ba](https://github.com/moderation-api/sdk-php/commit/8b350ba2b06ecf19174392a8b9b8bcc0b1a500c0))
* support arrays in query param construction ([032b424](https://github.com/moderation-api/sdk-php/commit/032b424bd40e42f0ec67191d1c5a067d1dd84e2b))
* typos in README.md ([edeefaf](https://github.com/moderation-api/sdk-php/commit/edeefaf7b79b4104fd9e8eacf93095720b840533))


### Chores

* add git attributes and composer lock file ([0ec3ea1](https://github.com/moderation-api/sdk-php/commit/0ec3ea12cfcb0f72172bb144d3adae63a6dd2082))
* **internal:** add a basic client test ([36b8433](https://github.com/moderation-api/sdk-php/commit/36b8433b78f6f885049c83049a60add2368bb04d))
* **internal:** codegen related update ([d600edc](https://github.com/moderation-api/sdk-php/commit/d600edc6cb485d3eb97c56682e75a5c800a0c717))
* **internal:** codegen related update ([597bdf7](https://github.com/moderation-api/sdk-php/commit/597bdf718c72f298fd94157b21e9f64c17a2449d))
* **internal:** codegen related update ([c26566d](https://github.com/moderation-api/sdk-php/commit/c26566d911dda034a275bef8a4ef280ee6a49255))
* **internal:** codegen related update ([b2aba3e](https://github.com/moderation-api/sdk-php/commit/b2aba3e999c1375da44e8a8b9a6f0fdb7a649950))
* **internal:** codegen related update ([5e43726](https://github.com/moderation-api/sdk-php/commit/5e4372642129cea14086a71f584d75ee3b52b5f8))
* **internal:** codegen related update ([9b7c72f](https://github.com/moderation-api/sdk-php/commit/9b7c72f4df8838a5c2e5a597e95fccc625e828f5))
* **internal:** codegen related update ([7cbad4c](https://github.com/moderation-api/sdk-php/commit/7cbad4c86abc4a9ac9dde0f97d4e9adc9f127c5e))
* **internal:** codegen related update ([e6f45f4](https://github.com/moderation-api/sdk-php/commit/e6f45f4733e0da4e79072d7d76644e2bb8fc1f78))
* **internal:** codegen related update ([b7631a0](https://github.com/moderation-api/sdk-php/commit/b7631a0f4a9fa10af3f6eda50be50fb78e66e222))
* **internal:** codegen related update ([6171347](https://github.com/moderation-api/sdk-php/commit/6171347fc5833d947bf081bcac878e965555bf91))
* **internal:** minor test script reformatting ([50ba7b7](https://github.com/moderation-api/sdk-php/commit/50ba7b776f4ef78948611ea7ecefcde18195dd73))
* **internal:** refactor auth by moving concern from base client into client ([37eeb69](https://github.com/moderation-api/sdk-php/commit/37eeb691d9f06d91fa71e39e70ef335472621ee0))
* **internal:** update `actions/checkout` version ([f3c6d09](https://github.com/moderation-api/sdk-php/commit/f3c6d09511b60b4d3b9fc5a01399a2eaaad3d76e))
* **readme:** remove beta warning now that we're in ga ([dd62d54](https://github.com/moderation-api/sdk-php/commit/dd62d5463f2ff7c50e593a063f7db60fcaa6bcde))

## 0.3.0 (2025-12-10)

Full Changelog: [v0.2.0...v0.3.0](https://github.com/moderation-api/sdk-php/compare/v0.2.0...v0.3.0)

### ⚠ BREAKING CHANGES

* use camel casing for all class properties

### Features

* add `BaseResponse` class for accessing raw responses ([b70b4c9](https://github.com/moderation-api/sdk-php/commit/b70b4c941e71381dffd8332bbf3331e6e4482ee1))
* split out services into normal & raw types ([a7e26e6](https://github.com/moderation-api/sdk-php/commit/a7e26e6953f26a9b72075bee096f32fc8ddc1ba5))
* use camel casing for all class properties ([fc81f4b](https://github.com/moderation-api/sdk-php/commit/fc81f4b7f1afde496947d52394e3c2b50be9478f))


### Chores

* ensure constant values are marked as optional in array types ([50679be](https://github.com/moderation-api/sdk-php/commit/50679be728b3629ebc80582aa18deb111280927a))
* switch from `#[Api(optional: true|false)]` to `#[Required]|#[Optional]` for annotations ([0b40eda](https://github.com/moderation-api/sdk-php/commit/0b40edaeadad1f12f6066b520829c057a05927f3))
* use `$self = clone $this;` instead of `$obj = clone $this;` ([a8db5b6](https://github.com/moderation-api/sdk-php/commit/a8db5b63c804ddb837662907da5ed6efa0f921fd))

## 0.2.0 (2025-12-06)

Full Changelog: [v0.1.1...v0.2.0](https://github.com/moderation-api/sdk-php/compare/v0.1.1...v0.2.0)

### Features

* allow both model class instances and arrays in setters ([1274a2b](https://github.com/moderation-api/sdk-php/commit/1274a2bd53a9f15182101eec6c3859936d03c36d))
* **api:** api update ([8d25646](https://github.com/moderation-api/sdk-php/commit/8d25646629a65b87ea31fccc053f2b4f45d13a2c))

## 0.1.1 (2025-12-05)

Full Changelog: [v0.1.0...v0.1.1](https://github.com/moderation-api/sdk-php/compare/v0.1.0...v0.1.1)

### Chores

* readme ([65df962](https://github.com/moderation-api/sdk-php/commit/65df96240020a24218c8651e75bdddcacc99c9fb))

## 0.1.0 (2025-12-05)

Full Changelog: [v0.0.1...v0.1.0](https://github.com/moderation-api/sdk-php/compare/v0.0.1...v0.1.0)

### Features

* **api:** api update ([6c8bb2b](https://github.com/moderation-api/sdk-php/commit/6c8bb2b7f96b2738e0372bde5ba2145fd9988f02))
* **api:** manual updates ([ef82adb](https://github.com/moderation-api/sdk-php/commit/ef82adb1051c8dcce23403c347e28b60c94a5fdd))


### Chores

* configure new SDK language ([776a68a](https://github.com/moderation-api/sdk-php/commit/776a68a875b20952a9854f5f87930a197edc07b1))
* update SDK settings ([f4928d8](https://github.com/moderation-api/sdk-php/commit/f4928d8e51c5a9a0b903fb8e443c2a630c608473))
