
# ModelPricing


## Properties

Name | Type
------------ | -------------
`currency` | string
`inputPer1mTokensCents` | number
`outputPer1mTokensCents` | number
`cachedInputPer1mTokensMicrocents` | number
`cachedInputPer1mTokensCents` | number
`perImageCents` | number
`perImageMicrocents` | number
`perMpxlMicrocents` | number
`perVideoMicrocents` | number
`perVideoSecondCents` | number
`perVideoSecondMicrocents` | number
`perInputImageMicrocents` | number
`freeInputImages` | number
`videoResolutions` | [Array&lt;ModelPricingVideoResolutionsInner&gt;](ModelPricingVideoResolutionsInner.md)
`imageSizes` | [Array&lt;ModelPricingImageSizesInner&gt;](ModelPricingImageSizesInner.md)
`perSearchMicrocents` | number
`period` | string
`peakWindowsUtc` | [Array&lt;PeakWindow&gt;](PeakWindow.md)
`peak` | [ModelRate](ModelRate.md)
`offPeak` | [ModelRate](ModelRate.md)
`batch` | [ModelBatchPricing](ModelBatchPricing.md)

## Example

```typescript
import type { ModelPricing } from '@deeprelay/sdk'

// TODO: Update the object below with actual values
const example = {
  "currency": null,
  "inputPer1mTokensCents": null,
  "outputPer1mTokensCents": null,
  "cachedInputPer1mTokensMicrocents": null,
  "cachedInputPer1mTokensCents": null,
  "perImageCents": null,
  "perImageMicrocents": null,
  "perMpxlMicrocents": null,
  "perVideoMicrocents": null,
  "perVideoSecondCents": null,
  "perVideoSecondMicrocents": null,
  "perInputImageMicrocents": null,
  "freeInputImages": null,
  "videoResolutions": null,
  "imageSizes": null,
  "perSearchMicrocents": null,
  "period": null,
  "peakWindowsUtc": null,
  "peak": null,
  "offPeak": null,
  "batch": null,
} satisfies ModelPricing

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ModelPricing
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


