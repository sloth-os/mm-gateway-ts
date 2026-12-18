# TranscriptionAudioInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_seconds** | **number** | The recording\&#39;s length in seconds, when known. The gateway measures inline WAV, MP3, FLAC, Ogg and MP4/M4A recordings itself. The length rules out models whose limit it exceeds and prices the estimate; the provider\&#39;s reported length settles the cost. | [optional] [default to undefined]
**type** | **string** |  | [default to undefined]
**uri** | **string** | The recording: an HTTP(S) URL, or a base64 audio (or video) data URI of up to 100 MiB. | [default to undefined]

## Example

```typescript
import { TranscriptionAudioInput } from 'mm-gateway-ts';

const instance: TranscriptionAudioInput = {
    duration_seconds,
    type,
    uri,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
