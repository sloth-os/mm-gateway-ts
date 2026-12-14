# VoiceSampleInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role** | **string** | &#x60;sample&#x60;: a recording of the speaker to clone. &#x60;prompt&#x60;: one short extra clip of the same speaker, with its &#x60;transcript&#x60;, that steers similarity and stability (MiniMax: under 8 s). | [optional] [default to RoleEnum_Sample]
**transcript** | **string** | What the clip says. On a &#x60;sample&#x60;, providers that check it (MiniMax: up to 200 characters) reject a recording whose speech does not match; a &#x60;prompt&#x60; clip requires it. | [optional] [default to undefined]
**type** | **string** |  | [default to undefined]
**uri** | **string** | Absolute media URI. Inline media uses a base64 data URI. | [default to undefined]

## Example

```typescript
import { VoiceSampleInput } from 'mm-gateway-ts';

const instance: VoiceSampleInput = {
    role,
    transcript,
    type,
    uri,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
