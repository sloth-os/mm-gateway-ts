# BackendModelCatalog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**models** | **{ [key: string]: Array&lt;string&gt;; }** |  | [default to undefined]
**voice_design_models** | **Array&lt;string&gt;** | Upstream IDs for extra.voice_design_model. Omitted when voice design is unsupported. An empty list means the provider has no named built-in design model. | [optional] [default to undefined]

## Example

```typescript
import { BackendModelCatalog } from 'mm-gateway-ts';

const instance: BackendModelCatalog = {
    models,
    voice_design_models,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
