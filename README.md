# @deeprelay/sdk@0.4.22

A TypeScript SDK client for the api.deeprelay.ai API.

## Usage

First, install the SDK from npm.

```bash
npm install @deeprelay/sdk --save
```

Next, try it out.


```ts
import {
  Configuration,
  AlertsApi,
} from '@deeprelay/sdk';
import type { GetAlertSettingsRequest } from '@deeprelay/sdk';

async function example() {
  console.log("🚀 Testing @deeprelay/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AlertsApi(config);

  try {
    const data = await api.getAlertSettings();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *https://api.deeprelay.ai/v1*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*AlertsApi* | [**getAlertSettings**](docs/AlertsApi.md#getalertsettings) | **GET** /alerts/settings | Get the organization\&#39;s alert settings
*AlertsApi* | [**putAlertSettings**](docs/AlertsApi.md#putalertsettings) | **PUT** /alerts/settings | Replace the organization\&#39;s alert settings
*ApiKeysApi* | [**createApiKey**](docs/ApiKeysApi.md#createapikey) | **POST** /api-keys | Create an API key
*ApiKeysApi* | [**getApiKey**](docs/ApiKeysApi.md#getapikey) | **GET** /api-keys/{id} | Get an API key
*ApiKeysApi* | [**listApiKeys**](docs/ApiKeysApi.md#listapikeys) | **GET** /api-keys | List API keys
*ApiKeysApi* | [**revokeApiKey**](docs/ApiKeysApi.md#revokeapikey) | **DELETE** /api-keys/{id} | Revoke an API key
*ApiKeysApi* | [**updateApiKey**](docs/ApiKeysApi.md#updateapikey) | **PATCH** /api-keys/{id} | Update an API key\&#39;s name or limits
*BatchApi* | [**cancelBatch**](docs/BatchApi.md#cancelbatch) | **POST** /batches/{id}/cancel | Cancel a batch (OpenAI-compatible)
*BatchApi* | [**createBatch**](docs/BatchApi.md#createbatchoperation) | **POST** /batches | Create an off-peak batch (OpenAI-compatible)
*BatchApi* | [**createFile**](docs/BatchApi.md#createfile) | **POST** /files | Upload a batch input file (OpenAI-compatible)
*BatchApi* | [**deleteFile**](docs/BatchApi.md#deletefile) | **DELETE** /files/{id} | Delete a batch file (OpenAI-compatible)
*BatchApi* | [**getBatchLimits**](docs/BatchApi.md#getbatchlimits) | **GET** /batches/limits | Per-organization batch limits with current values
*BatchApi* | [**listBatches**](docs/BatchApi.md#listbatches) | **GET** /batches | List batches, newest first (OpenAI-compatible)
*BatchApi* | [**listFiles**](docs/BatchApi.md#listfiles) | **GET** /files | List batch files (OpenAI-compatible)
*BatchApi* | [**retrieveBatch**](docs/BatchApi.md#retrievebatch) | **GET** /batches/{id} | Retrieve a batch (OpenAI-compatible)
*BatchApi* | [**retrieveFile**](docs/BatchApi.md#retrievefile) | **GET** /files/{id} | Retrieve a batch file (OpenAI-compatible)
*BatchApi* | [**retrieveFileContent**](docs/BatchApi.md#retrievefilecontent) | **GET** /files/{id}/content | Download a batch file\&#39;s content (JSONL)
*BillingApi* | [**createCryptoDeposit**](docs/BillingApi.md#createcryptodepositoperation) | **POST** /billing/deposits/crypto | Create a stablecoin deposit
*BillingApi* | [**createSubscriptionCheckout**](docs/BillingApi.md#createsubscriptioncheckout) | **POST** /billing/subscription/checkout | Start a subscription checkout session
*BillingApi* | [**createSubscriptionPortal**](docs/BillingApi.md#createsubscriptionportal) | **POST** /billing/subscription/portal | Open the billing portal to cancel or manage the subscription
*BillingApi* | [**deleteSpendingLimit**](docs/BillingApi.md#deletespendinglimit) | **DELETE** /billing/spending-limit | Clear the org spending limit
*BillingApi* | [**getBalance**](docs/BillingApi.md#getbalance) | **GET** /billing/balance | Get the org credit balance
*BillingApi* | [**getDeposit**](docs/BillingApi.md#getdeposit) | **GET** /billing/deposits/{id} | Get one stablecoin deposit
*BillingApi* | [**getReferral**](docs/BillingApi.md#getreferral) | **GET** /referrals | Get the org referral code, invite link, terms and stats
*BillingApi* | [**getSpendingLimit**](docs/BillingApi.md#getspendinglimit) | **GET** /billing/spending-limit | Get the org spending limit
*BillingApi* | [**getSubscription**](docs/BillingApi.md#getsubscription) | **GET** /billing/subscription | Get the org subscription status and quota usage
*BillingApi* | [**listDeposits**](docs/BillingApi.md#listdeposits) | **GET** /billing/deposits | List stablecoin deposits
*BillingApi* | [**payPlanFromBalance**](docs/BillingApi.md#payplanfrombalance) | **POST** /billing/subscription/pay-from-balance | Pay for a plan from deposited balance
*BillingApi* | [**setRenewFromBalance**](docs/BillingApi.md#setrenewfrombalance) | **PUT** /billing/subscription/renew-from-balance | Choose whether the plan renews from balance
*BillingApi* | [**updateSpendingLimit**](docs/BillingApi.md#updatespendinglimitoperation) | **PUT** /billing/spending-limit | Set the org spending limit
*BillingApi* | [**upgradeSubscription**](docs/BillingApi.md#upgradesubscription) | **POST** /billing/subscription/upgrade | Upgrade the subscription to a bigger plan
*InferenceApi* | [**cancelVideo**](docs/InferenceApi.md#cancelvideo) | **POST** /videos/{id}/cancel | Cancel a video generation job
*InferenceApi* | [**createChatCompletion**](docs/InferenceApi.md#createchatcompletion) | **POST** /chat/completions | Create a chat completion (OpenAI-compatible)
*InferenceApi* | [**createEmbeddings**](docs/InferenceApi.md#createembeddings) | **POST** /embeddings | Create embeddings (OpenAI-compatible)
*InferenceApi* | [**createImage**](docs/InferenceApi.md#createimage) | **POST** /images/generations | Create image (OpenAI-compatible)
*InferenceApi* | [**createImageEdit**](docs/InferenceApi.md#createimageedit) | **POST** /images/edits | Edit images (OpenAI-compatible)
*InferenceApi* | [**createVideo**](docs/InferenceApi.md#createvideo) | **POST** /videos | Create a video generation job (async)
*InferenceApi* | [**getModel**](docs/InferenceApi.md#getmodel) | **GET** /models/{id} | Get a specific model (OpenAI-compatible)
*InferenceApi* | [**getVideo**](docs/InferenceApi.md#getvideo) | **GET** /videos/{id} | Get a video generation job
*InferenceApi* | [**getVideoContent**](docs/InferenceApi.md#getvideocontent) | **GET** /videos/{id}/content | Download a completed video artifact
*InferenceApi* | [**inferencePreflight**](docs/InferenceApi.md#inferencepreflight) | **GET** /inference/preflight | Check whether a model request would be served, and at whose expense
*InferenceApi* | [**listModels**](docs/InferenceApi.md#listmodels) | **GET** /models | List available models (OpenAI-compatible)
*InferenceApi* | [**listVideos**](docs/InferenceApi.md#listvideos) | **GET** /videos | List video generation jobs
*MetaApi* | [**getHealth**](docs/MetaApi.md#gethealth) | **GET** /health | Liveness probe
*MetaApi* | [**getOpenApiSpec**](docs/MetaApi.md#getopenapispec) | **GET** /openapi.json | OpenAPI 3.1 specification
*RequestsApi* | [**exportRequests**](docs/RequestsApi.md#exportrequests) | **GET** /requests/export | Export the request log as CSV
*RequestsApi* | [**getRequest**](docs/RequestsApi.md#getrequest) | **GET** /requests/{id} | Get one request
*RequestsApi* | [**listRequests**](docs/RequestsApi.md#listrequests) | **GET** /requests | List requests (the request log)
*UsageApi* | [**listUsage**](docs/UsageApi.md#listusage) | **GET** /usage | Time-bucketed usage
*WebhooksApi* | [**createWebhookEndpoint**](docs/WebhooksApi.md#createwebhookendpointoperation) | **POST** /webhook-endpoints | Create a webhook endpoint
*WebhooksApi* | [**deleteWebhookEndpoint**](docs/WebhooksApi.md#deletewebhookendpoint) | **DELETE** /webhook-endpoints/{id} | Delete a webhook endpoint
*WebhooksApi* | [**getWebhookEndpoint**](docs/WebhooksApi.md#getwebhookendpoint) | **GET** /webhook-endpoints/{id} | Get a webhook endpoint
*WebhooksApi* | [**listWebhookEndpoints**](docs/WebhooksApi.md#listwebhookendpoints) | **GET** /webhook-endpoints | List webhook endpoints


### Models

- [AlertEmailToggles](docs/AlertEmailToggles.md)
- [AlertSettings](docs/AlertSettings.md)
- [AlertSettingsUpdate](docs/AlertSettingsUpdate.md)
- [ApiKey](docs/ApiKey.md)
- [ApiKeyCreate](docs/ApiKeyCreate.md)
- [ApiKeyCreated](docs/ApiKeyCreated.md)
- [ApiKeyFallbackEntry](docs/ApiKeyFallbackEntry.md)
- [ApiKeyList](docs/ApiKeyList.md)
- [ApiKeyScopes](docs/ApiKeyScopes.md)
- [ApiKeyUpdate](docs/ApiKeyUpdate.md)
- [Balance](docs/Balance.md)
- [Batch](docs/Batch.md)
- [BatchDeeprelay](docs/BatchDeeprelay.md)
- [BatchDeeprelayBatchPrice](docs/BatchDeeprelayBatchPrice.md)
- [BatchDeeprelayCurrentWindow](docs/BatchDeeprelayCurrentWindow.md)
- [BatchDeeprelayEstimatedTokens](docs/BatchDeeprelayEstimatedTokens.md)
- [BatchDeeprelayRequestCounts](docs/BatchDeeprelayRequestCounts.md)
- [BatchFile](docs/BatchFile.md)
- [BatchFileDeleted](docs/BatchFileDeleted.md)
- [BatchFileList](docs/BatchFileList.md)
- [BatchLimits](docs/BatchLimits.md)
- [BatchList](docs/BatchList.md)
- [BatchMoney](docs/BatchMoney.md)
- [BatchRequestCounts](docs/BatchRequestCounts.md)
- [BatchUsage](docs/BatchUsage.md)
- [BatchUsageInputTokensDetails](docs/BatchUsageInputTokensDetails.md)
- [BatchUsageOutputTokensDetails](docs/BatchUsageOutputTokensDetails.md)
- [ChatChoice](docs/ChatChoice.md)
- [ChatCompletionRequest](docs/ChatCompletionRequest.md)
- [ChatCompletionRequestResponseFormat](docs/ChatCompletionRequestResponseFormat.md)
- [ChatCompletionRequestToolChoice](docs/ChatCompletionRequestToolChoice.md)
- [ChatCompletionResponse](docs/ChatCompletionResponse.md)
- [ChatMessage](docs/ChatMessage.md)
- [CostDetails](docs/CostDetails.md)
- [CreateBatchRequest](docs/CreateBatchRequest.md)
- [CreateBatchRequestOutputExpiresAfter](docs/CreateBatchRequestOutputExpiresAfter.md)
- [CreateCryptoDepositRequest](docs/CreateCryptoDepositRequest.md)
- [CreateFileMultipartRequest](docs/CreateFileMultipartRequest.md)
- [CreateFileRequestExpiresAfter](docs/CreateFileRequestExpiresAfter.md)
- [CreateWebhookEndpointRequest](docs/CreateWebhookEndpointRequest.md)
- [CryptoDeposit](docs/CryptoDeposit.md)
- [Embedding](docs/Embedding.md)
- [EmbeddingsRequest](docs/EmbeddingsRequest.md)
- [EmbeddingsRequestInput](docs/EmbeddingsRequestInput.md)
- [EmbeddingsResponse](docs/EmbeddingsResponse.md)
- [EmbeddingsUsage](docs/EmbeddingsUsage.md)
- [GetHealth200Response](docs/GetHealth200Response.md)
- [ImageInputReference](docs/ImageInputReference.md)
- [ImagesEditsMultipartRequest](docs/ImagesEditsMultipartRequest.md)
- [ImagesEditsRequest](docs/ImagesEditsRequest.md)
- [ImagesGenerationsRequest](docs/ImagesGenerationsRequest.md)
- [ImagesResponse](docs/ImagesResponse.md)
- [ImagesResponseDataInner](docs/ImagesResponseDataInner.md)
- [ImagesResponseUsage](docs/ImagesResponseUsage.md)
- [InferencePreflight](docs/InferencePreflight.md)
- [JSONSchemaFormat](docs/JSONSchemaFormat.md)
- [ListDeposits200Response](docs/ListDeposits200Response.md)
- [Model](docs/Model.md)
- [ModelBatchPricing](docs/ModelBatchPricing.md)
- [ModelList](docs/ModelList.md)
- [ModelMetrics](docs/ModelMetrics.md)
- [ModelParametersInner](docs/ModelParametersInner.md)
- [ModelPricing](docs/ModelPricing.md)
- [ModelPricingImageSizesInner](docs/ModelPricingImageSizesInner.md)
- [ModelPricingVideoResolutionsInner](docs/ModelPricingVideoResolutionsInner.md)
- [ModelRate](docs/ModelRate.md)
- [OpenAIErrorEnvelope](docs/OpenAIErrorEnvelope.md)
- [OpenAIErrorEnvelopeError](docs/OpenAIErrorEnvelopeError.md)
- [PayFromBalanceRequest](docs/PayFromBalanceRequest.md)
- [PeakWindow](docs/PeakWindow.md)
- [PendingDeposit](docs/PendingDeposit.md)
- [Problem](docs/Problem.md)
- [RefereeStatus](docs/RefereeStatus.md)
- [Referral](docs/Referral.md)
- [RenewFromBalanceRequest](docs/RenewFromBalanceRequest.md)
- [RequestAttempt](docs/RequestAttempt.md)
- [RequestLogEntry](docs/RequestLogEntry.md)
- [RequestLogPage](docs/RequestLogPage.md)
- [ResponseFormatJSONObject](docs/ResponseFormatJSONObject.md)
- [ResponseFormatJSONSchema](docs/ResponseFormatJSONSchema.md)
- [ResponseFormatText](docs/ResponseFormatText.md)
- [SpendingLimit](docs/SpendingLimit.md)
- [StreamOptions](docs/StreamOptions.md)
- [Subscription](docs/Subscription.md)
- [SubscriptionBalancePayment](docs/SubscriptionBalancePayment.md)
- [SubscriptionCheckoutRequest](docs/SubscriptionCheckoutRequest.md)
- [SubscriptionCheckoutSession](docs/SubscriptionCheckoutSession.md)
- [SubscriptionModelUsage](docs/SubscriptionModelUsage.md)
- [SubscriptionPaygEstimate](docs/SubscriptionPaygEstimate.md)
- [SubscriptionPlan](docs/SubscriptionPlan.md)
- [SubscriptionPortalRequest](docs/SubscriptionPortalRequest.md)
- [SubscriptionPortalSession](docs/SubscriptionPortalSession.md)
- [SubscriptionPrice](docs/SubscriptionPrice.md)
- [SubscriptionQuota](docs/SubscriptionQuota.md)
- [SubscriptionRefusal](docs/SubscriptionRefusal.md)
- [SubscriptionTier](docs/SubscriptionTier.md)
- [SubscriptionUpgradeRequest](docs/SubscriptionUpgradeRequest.md)
- [SubscriptionUsage](docs/SubscriptionUsage.md)
- [Tool](docs/Tool.md)
- [ToolCall](docs/ToolCall.md)
- [ToolCallFunction](docs/ToolCallFunction.md)
- [ToolChoiceFunction](docs/ToolChoiceFunction.md)
- [ToolChoiceFunctionFunction](docs/ToolChoiceFunctionFunction.md)
- [ToolFunction](docs/ToolFunction.md)
- [UpdateSpendingLimitRequest](docs/UpdateSpendingLimitRequest.md)
- [Usage](docs/Usage.md)
- [UsageBucket](docs/UsageBucket.md)
- [UsageCompletionTokensDetails](docs/UsageCompletionTokensDetails.md)
- [UsagePage](docs/UsagePage.md)
- [UsagePromptTokensDetails](docs/UsagePromptTokensDetails.md)
- [VideoCreateMultipartRequest](docs/VideoCreateMultipartRequest.md)
- [VideoCreateRequest](docs/VideoCreateRequest.md)
- [VideoJob](docs/VideoJob.md)
- [VideoList](docs/VideoList.md)
- [WebhookEndpoint](docs/WebhookEndpoint.md)
- [WebhookEndpointPage](docs/WebhookEndpointPage.md)
- [WeightsVerification](docs/WeightsVerification.md)

### Authorization


Authentication schemes defined for the API:
<a id="bearerAuth"></a>
#### bearerAuth


- **Type**: HTTP Bearer Token authentication (deeprelay_live_<24-base62>)

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
- Package version: `0.4.22`
- Generator version: `7.24.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system


## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[Apache-2.0]()
