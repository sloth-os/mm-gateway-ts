# VoiceDesignParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **string** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**preview_text** | **string** | What the designed voice reads in its preview. MiniMax (up to 500 characters) and DashScope (15-200) require it, ElevenLabs takes 100-1,000 and Fish Audio up to 150 or writes its own, and Gemini writes its own and accepts none. | [optional] [default to undefined]

## Example

```typescript
import { VoiceDesignParameters } from 'mm-gateway-ts';

const instance: VoiceDesignParameters = {
    language,
    name,
    preview_text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
