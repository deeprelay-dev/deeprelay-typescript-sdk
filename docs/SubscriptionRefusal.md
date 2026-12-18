
# SubscriptionRefusal

The most recent plan purchase that was stopped or did not start, until a plan starts or the notice is dismissed in the dashboard (30 days at most). `message` is ready to show; it says what happened and where the money went. Absent when there is nothing to report, while a plan is active, and on a paused account.

## Properties

Name | Type
------------ | -------------
`kind` | string
`rail` | string
`at` | Date
`moneyTo` | string
`amountCents` | number
`currency` | string
`title` | string
`message` | string

## Example

```typescript
import type { SubscriptionRefusal } from '@deeprelay/sdk'

// TODO: Update the object below with actual values
const example = {
  "kind": null,
  "rail": null,
  "at": null,
  "moneyTo": null,
  "amountCents": null,
  "currency": null,
  "title": Your plan purchase was stopped,
  "message": The card used here already backs a plan on another deeprelay account. We allow one plan per person. The $4.99 charge was refunded to your original payment method (5–10 business days). Use the plan on that account, or cancel it there first and subscribe here. Pay-as-you-go still works on this account. If the other account isn't yours, contact support@deeprelay.ai and we'll take a look.,
} satisfies SubscriptionRefusal

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SubscriptionRefusal
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


