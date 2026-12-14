# VoiceParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **string** |  | [optional] [default to undefined]
**language** | **string** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**normalize_volume** | **boolean** | Level the sample\&#39;s loudness before cloning. | [optional] [default to undefined]
**preview_text** | **string** | Text the new voice reads once, returned as the voice\&#39;s &#x60;preview&#x60; (billed as speech). | [optional] [default to undefined]
**remove_background_noise** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { VoiceParameters } from 'mm-gateway-ts';

const instance: VoiceParameters = {
    description,
    language,
    name,
    normalize_volume,
    preview_text,
    remove_background_noise,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
