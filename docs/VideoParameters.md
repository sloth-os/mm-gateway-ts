# VideoParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**camera_motion** | **string** |  | [optional] [default to undefined]
**dimensions** | [**Dimensions**](Dimensions.md) |  | [optional] [default to undefined]
**duration_seconds** | **number** |  | [optional] [default to undefined]
**enhance_prompt** | **boolean** |  | [optional] [default to undefined]
**file_format** | **string** |  | [optional] [default to undefined]
**fps** | **number** |  | [optional] [default to undefined]
**frame_count** | **number** |  | [optional] [default to undefined]
**guidance_scale** | **number** |  | [optional] [default to undefined]
**include_audio** | **boolean** |  | [optional] [default to undefined]
**include_last_frame** | **boolean** |  | [optional] [default to undefined]
**motion_intensity** | **number** |  | [optional] [default to undefined]
**negative_prompt** | **string** |  | [optional] [default to undefined]
**operation** | **string** |  | [optional] [default to undefined]
**seed** | **number** |  | [optional] [default to undefined]
**watermark** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { VideoParameters } from 'mm-gateway-ts';

const instance: VideoParameters = {
    camera_motion,
    dimensions,
    duration_seconds,
    enhance_prompt,
    file_format,
    fps,
    frame_count,
    guidance_scale,
    include_audio,
    include_last_frame,
    motion_intensity,
    negative_prompt,
    operation,
    seed,
    watermark,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
