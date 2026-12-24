# ManagedKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_backends** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**allow_tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**budget** | [**ManagedBudget**](ManagedBudget.md) |  | [optional] [default to undefined]
**default_audio_backend** | **string** |  | [optional] [default to undefined]
**default_audio_tag** | **string** |  | [optional] [default to undefined]
**default_image_backend** | **string** |  | [optional] [default to undefined]
**default_image_tag** | **string** |  | [optional] [default to undefined]
**default_music_backend** | **string** |  | [optional] [default to undefined]
**default_music_tag** | **string** |  | [optional] [default to undefined]
**default_transcription_backend** | **string** |  | [optional] [default to undefined]
**default_transcription_tag** | **string** |  | [optional] [default to undefined]
**default_video_backend** | **string** |  | [optional] [default to undefined]
**default_video_tag** | **string** |  | [optional] [default to undefined]
**deny_tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [optional] [default to true]
**expires_at** | **string** | Reject new requests at or after this timestamp. Include Z or a UTC offset. | [optional] [default to undefined]
**extra** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**id** | **string** |  | [default to undefined]
**key** | **string** |  | [default to undefined]
**rate_limit_rpm** | **number** | Maximum requests in a rolling 60-second window. | [optional] [default to undefined]
**total_cost_limit_usd** | **number** | Lifetime generation spend cap, including reservations. | [optional] [default to undefined]
**total_request_limit** | **number** | Lifetime number of generation and proxy requests. | [optional] [default to undefined]

## Example

```typescript
import { ManagedKey } from 'mm-gateway-ts';

const instance: ManagedKey = {
    allow_backends,
    allow_tags,
    budget,
    default_audio_backend,
    default_audio_tag,
    default_image_backend,
    default_image_tag,
    default_music_backend,
    default_music_tag,
    default_transcription_backend,
    default_transcription_tag,
    default_video_backend,
    default_video_tag,
    deny_tags,
    enabled,
    expires_at,
    extra,
    id,
    key,
    rate_limit_rpm,
    total_cost_limit_usd,
    total_request_limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
