# RequestUsage

Admitted creates and proxy requests, counted once across upstream retries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_minute** | **number** |  | [default to undefined]
**limit** | **number** |  | [optional] [default to undefined]
**rate_limit_rpm** | **number** |  | [optional] [default to undefined]
**rate_remaining** | **number** |  | [optional] [default to undefined]
**remaining** | **number** |  | [optional] [default to undefined]
**retry_after_seconds** | **number** |  | [optional] [default to undefined]
**used** | **number** |  | [default to undefined]

## Example

```typescript
import { RequestUsage } from 'mm-gateway-ts';

const instance: RequestUsage = {
    last_minute,
    limit,
    rate_limit_rpm,
    rate_remaining,
    remaining,
    retry_after_seconds,
    used,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
