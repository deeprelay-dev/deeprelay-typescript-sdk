
# ImagesEditsRequest


## Properties

Name | Type
------------ | -------------
`model` | string
`prompt` | string
`images` | [Array&lt;ImageInputReference&gt;](ImageInputReference.md)
`image` | Array&lt;string&gt;
`n` | number
`size` | string
`responseFormat` | string

## Example

```typescript
import type { ImagesEditsRequest } from '@deeprelay/sdk'

// TODO: Update the object below with actual values
const example = {
  "model": null,
  "prompt": null,
  "images": null,
  "image": null,
  "n": null,
  "size": null,
  "responseFormat": null,
} satisfies ImagesEditsRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ImagesEditsRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


