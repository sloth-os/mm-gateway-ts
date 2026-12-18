# TranscriptionOutput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_seconds** | **number** | The recording\&#39;s length. | [optional] [default to undefined]
**language** | **string** | The language spoken, as the provider detected or was told. | [optional] [default to undefined]
**segments** | [**Array&lt;TranscriptSegment&gt;**](TranscriptSegment.md) | With &#x60;timestamps&#x60; or &#x60;diarization&#x60;: the transcript in timed segments. | [optional] [default to undefined]
**text** | **string** | The whole transcript. | [default to undefined]
**words** | [**Array&lt;TranscriptWord&gt;**](TranscriptWord.md) | With &#x60;timestamps: word&#x60;: each word, timed. | [optional] [default to undefined]

## Example

```typescript
import { TranscriptionOutput } from 'mm-gateway-ts';

const instance: TranscriptionOutput = {
    duration_seconds,
    language,
    segments,
    text,
    words,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
