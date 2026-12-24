# UsageResponse

Period and lifetime spend, reservations and request quotas of the authenticated key.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **string** |  | [optional] [default to CurrencyEnum_Usd]
**expired** | **boolean** |  | [optional] [default to false]
**expires_at** | **string** | The key\&#39;s expiry time in UTC, when configured. | [optional] [default to undefined]
**key** | [**BudgetState**](BudgetState.md) |  | [default to undefined]
**models** | [**Array&lt;ModelSpend&gt;**](ModelSpend.md) |  | [optional] [default to undefined]
**object** | **string** |  | [optional] [default to ObjectEnum_Usage]
**period** | [**UsagePeriod**](UsagePeriod.md) |  | [default to undefined]
**requests** | [**RequestUsage**](RequestUsage.md) |  | [default to undefined]
**scopes** | [**Array&lt;BudgetState&gt;**](BudgetState.md) |  | [optional] [default to undefined]
**total** | [**BudgetState**](BudgetState.md) |  | [default to undefined]

## Example

```typescript
import { UsageResponse } from 'mm-gateway-ts';

const instance: UsageResponse = {
    currency,
    expired,
    expires_at,
    key,
    models,
    object,
    period,
    requests,
    scopes,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
