# Usage

Provider-neutral usage fields shared by all three modalities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost** | **number** |  | [optional] [default to undefined]
**cost_source** | **string** | &#x60;provider&#x60;: the provider reported the cost; &#x60;usage&#x60;: what the task reports it made (a video\&#39;s seconds, and the seconds of input video it read) at the model\&#39;s list price for its size; &#x60;estimate&#x60;: the routing estimate. | [optional] [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**duration_seconds** | **number** |  | [optional] [default to undefined]
**input_characters** | **number** |  | [optional] [default to undefined]
**input_duration_seconds** | **number** |  | [optional] [default to undefined]
**input_tokens** | **number** |  | [optional] [default to undefined]
**output_count** | **number** |  | [optional] [default to undefined]
**output_tokens** | **number** |  | [optional] [default to undefined]
**total_tokens** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { Usage } from 'mm-gateway-ts';

const instance: Usage = {
    cost,
    cost_source,
    currency,
    duration_seconds,
    input_characters,
    input_duration_seconds,
    input_tokens,
    output_count,
    output_tokens,
    total_tokens,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
