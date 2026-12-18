# TranscriptionParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**diarization** | **boolean** | Label each segment (and word) with its speaker (&#x60;speaker_0&#x60;, &#x60;speaker_1&#x60;, ...). | [optional] [default to undefined]
**keyterms** | **Array&lt;string&gt;** | Words and phrases to recognize: names, products, jargon. | [optional] [default to undefined]
**language** | **string** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] [default to undefined]
**max_speakers** | **number** | The most speakers to tell apart; needs &#x60;diarization&#x60;. | [optional] [default to undefined]
**prompt** | **string** | Context for the transcript: the topic, names and their spelling, or the style to follow. | [optional] [default to undefined]
**timestamps** | **string** | &#x60;segment&#x60;: the transcript in timed segments; &#x60;word&#x60;: timed segments and words. | [optional] [default to undefined]

## Example

```typescript
import { TranscriptionParameters } from 'mm-gateway-ts';

const instance: TranscriptionParameters = {
    diarization,
    keyterms,
    language,
    max_speakers,
    prompt,
    timestamps,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
