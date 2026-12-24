# ResourceMetrics

One process lifetime aggregate. A parent identifies the account owner or model modality.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**failed** | **number** |  | [default to undefined]
**in_flight** | **number** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**last_seen** | **number** |  | [default to undefined]
**mean_duration_s** | **number** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**parent** | **string** |  | [default to undefined]
**rejected** | **number** |  | [default to undefined]
**requests** | **number** |  | [default to undefined]
**spent_usd** | **number** |  | [default to undefined]
**succeeded** | **number** |  | [default to undefined]

## Example

```typescript
import { ResourceMetrics } from 'mm-gateway-ts';

const instance: ResourceMetrics = {
    failed,
    in_flight,
    kind,
    last_seen,
    mean_duration_s,
    name,
    parent,
    rejected,
    requests,
    spent_usd,
    succeeded,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
