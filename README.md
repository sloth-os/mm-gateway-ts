## mm-gateway-ts@0.1.0

This generator creates TypeScript/JavaScript client that utilizes [axios](https://github.com/axios/axios). The generated Node module can be used in the following environments:

Environment
* Node.js
* Webpack
* Browserify

Language level
* ES5 - you must have a Promises/A+ library installed
* ES6

Module system
* CommonJS
* ES6 module system

It can be used in both TypeScript and JavaScript. In TypeScript, the definition will be automatically resolved via `package.json`. ([Reference](https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html))

### Building

To build and compile the typescript sources to javascript use:
```
npm install
npm run build
```

### Publishing

First build the package then run `npm publish`

### Consuming

navigate to the folder of your consuming project and run one of the following commands.

_published:_

```
npm install mm-gateway-ts@0.1.0 --save
```

_unPublished (not recommended):_

```
npm install PATH_TO_GENERATED_PACKAGE --save
```

### Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AudioApi* | [**createAudio**](docs/AudioApi.md#createaudio) | **POST** /v1/audio | Create a speech task
*AudioApi* | [**createVoice**](docs/AudioApi.md#createvoice) | **POST** /v1/voices | Clone a reusable voice
*AudioApi* | [**createVoiceDesign**](docs/AudioApi.md#createvoicedesign) | **POST** /v1/voices/designs | Design a reusable voice from a description
*AudioApi* | [**estimateAudio**](docs/AudioApi.md#estimateaudio) | **POST** /v1/audio/estimate | Estimate a speech request
*AudioApi* | [**estimateVoice**](docs/AudioApi.md#estimatevoice) | **POST** /v1/voices/estimate | Estimate voice cloning
*AudioApi* | [**estimateVoiceDesign**](docs/AudioApi.md#estimatevoicedesign) | **POST** /v1/voices/designs/estimate | Estimate voice design
*AudioApi* | [**getAudio**](docs/AudioApi.md#getaudio) | **GET** /v1/audio/{audio_id} | Retrieve a speech task
*AudioApi* | [**getVoice**](docs/AudioApi.md#getvoice) | **GET** /v1/voices/{voice_id} | Retrieve a voice, or its clone or design task
*AudioApi* | [**listVoices**](docs/AudioApi.md#listvoices) | **GET** /v1/voices | List usable voice presets and owned clones
*ImagesApi* | [**createImage**](docs/ImagesApi.md#createimage) | **POST** /v1/images | Create an image task
*ImagesApi* | [**estimateImage**](docs/ImagesApi.md#estimateimage) | **POST** /v1/images/estimate | Estimate an image request
*ImagesApi* | [**getImage**](docs/ImagesApi.md#getimage) | **GET** /v1/images/{image_id} | Retrieve an image task
*ManagementApi* | [**deleteManagementBackend**](docs/ManagementApi.md#deletemanagementbackend) | **DELETE** /v1/management/backends/{name} | Delete Backend
*ManagementApi* | [**deleteManagementKey**](docs/ManagementApi.md#deletemanagementkey) | **DELETE** /v1/management/keys/{key_id} | Delete Key
*ManagementApi* | [**deleteManagementPlugin**](docs/ManagementApi.md#deletemanagementplugin) | **DELETE** /v1/management/plugins/{plugin_id} | Delete Plugin
*ManagementApi* | [**deleteManagementProxy**](docs/ManagementApi.md#deletemanagementproxy) | **DELETE** /v1/management/proxies/{domain} | Delete Proxy
*ManagementApi* | [**discoverManagementBackendModels**](docs/ManagementApi.md#discovermanagementbackendmodels) | **POST** /v1/management/backends/discover-models | Discover Backend Models
*ManagementApi* | [**getManagementBuiltinModels**](docs/ManagementApi.md#getmanagementbuiltinmodels) | **GET** /v1/management/backend-types/{provider_type}/models | Get Builtin Models
*ManagementApi* | [**getManagementConfig**](docs/ManagementApi.md#getmanagementconfig) | **GET** /v1/management/config | Get Config
*ManagementApi* | [**getManagementMetrics**](docs/ManagementApi.md#getmanagementmetrics) | **GET** /v1/management/metrics | Get Metrics
*ManagementApi* | [**getManagementPluginStore**](docs/ManagementApi.md#getmanagementpluginstore) | **GET** /v1/management/plugins | Get Store
*ManagementApi* | [**getManagementStatus**](docs/ManagementApi.md#getmanagementstatus) | **GET** /v1/management/status | Get Status
*ManagementApi* | [**installManagementGitHubPlugin**](docs/ManagementApi.md#installmanagementgithubplugin) | **POST** /v1/management/plugins/install | Install Github
*ManagementApi* | [**listManagementTasks**](docs/ManagementApi.md#listmanagementtasks) | **GET** /v1/management/tasks | List Tasks
*ManagementApi* | [**listManagementUsage**](docs/ManagementApi.md#listmanagementusage) | **GET** /v1/management/usage | List Usage
*ManagementApi* | [**putManagementBackend**](docs/ManagementApi.md#putmanagementbackend) | **PUT** /v1/management/backends/{name} | Put Backend
*ManagementApi* | [**putManagementKey**](docs/ManagementApi.md#putmanagementkey) | **PUT** /v1/management/keys/{key_id} | Put Key
*ManagementApi* | [**putManagementPlugin**](docs/ManagementApi.md#putmanagementplugin) | **PUT** /v1/management/plugins/{plugin_id} | Put Plugin
*ManagementApi* | [**putManagementProxy**](docs/ManagementApi.md#putmanagementproxy) | **PUT** /v1/management/proxies/{domain} | Put Proxy
*ManagementApi* | [**reloadManagementPlugin**](docs/ManagementApi.md#reloadmanagementplugin) | **POST** /v1/management/plugins/{plugin_id}/reload | Reload Plugin
*ManagementApi* | [**replaceManagementConfig**](docs/ManagementApi.md#replacemanagementconfig) | **PUT** /v1/management/config | Replace Config
*ManagementApi* | [**updateManagementGitHubPlugin**](docs/ManagementApi.md#updatemanagementgithubplugin) | **POST** /v1/management/plugins/{plugin_id}/update | Update Plugin
*MetaApi* | [**getHealth**](docs/MetaApi.md#gethealth) | **GET** /health | Health
*MetaApi* | [**getMetrics**](docs/MetaApi.md#getmetrics) | **GET** /metrics | Metrics
*MetaApi* | [**listModelLimits**](docs/MetaApi.md#listmodellimits) | **GET** /v1/models/limits | List Model Limits
*MetaApi* | [**listModels**](docs/MetaApi.md#listmodels) | **GET** /v1/models | List Models
*MusicApi* | [**createMusic**](docs/MusicApi.md#createmusic) | **POST** /v1/music | Create a music task
*MusicApi* | [**estimateMusic**](docs/MusicApi.md#estimatemusic) | **POST** /v1/music/estimate | Estimate a music request
*MusicApi* | [**getMusic**](docs/MusicApi.md#getmusic) | **GET** /v1/music/{music_id} | Retrieve a music task
*ProxyApi* | [**proxyRequestDelete**](docs/ProxyApi.md#proxyrequestdelete) | **DELETE** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestGet**](docs/ProxyApi.md#proxyrequestget) | **GET** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestHead**](docs/ProxyApi.md#proxyrequesthead) | **HEAD** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestOptions**](docs/ProxyApi.md#proxyrequestoptions) | **OPTIONS** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestPatch**](docs/ProxyApi.md#proxyrequestpatch) | **PATCH** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestPost**](docs/ProxyApi.md#proxyrequestpost) | **POST** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*ProxyApi* | [**proxyRequestPut**](docs/ProxyApi.md#proxyrequestput) | **PUT** /proxy/{domain}/{path} | Forward a request through a domain-matched proxy
*TranscriptionApi* | [**createTranscription**](docs/TranscriptionApi.md#createtranscription) | **POST** /v1/transcriptions | Create a transcription task
*TranscriptionApi* | [**estimateTranscription**](docs/TranscriptionApi.md#estimatetranscription) | **POST** /v1/transcriptions/estimate | Estimate a transcription request
*TranscriptionApi* | [**getTranscription**](docs/TranscriptionApi.md#gettranscription) | **GET** /v1/transcriptions/{transcription_id} | Retrieve a transcription task
*UsageApi* | [**getUsage**](docs/UsageApi.md#getusage) | **GET** /v1/usage | Spend and request quotas of the authenticated key
*VideosApi* | [**createVideo**](docs/VideosApi.md#createvideo) | **POST** /v1/videos | Create a video task
*VideosApi* | [**estimateVideo**](docs/VideosApi.md#estimatevideo) | **POST** /v1/videos/estimate | Estimate a video request
*VideosApi* | [**getVideo**](docs/VideosApi.md#getvideo) | **GET** /v1/videos/{video_id} | Retrieve a video task


### Documentation For Models

 - [AudioOutput](docs/AudioOutput.md)
 - [AudioParameters](docs/AudioParameters.md)
 - [AudioRequest](docs/AudioRequest.md)
 - [AudioTaskResponse](docs/AudioTaskResponse.md)
 - [BackendCredential](docs/BackendCredential.md)
 - [BackendModelCatalog](docs/BackendModelCatalog.md)
 - [BackendModelDiscovery](docs/BackendModelDiscovery.md)
 - [BackendRuntime](docs/BackendRuntime.md)
 - [BudgetDirective](docs/BudgetDirective.md)
 - [BudgetState](docs/BudgetState.md)
 - [CounterSample](docs/CounterSample.md)
 - [Dimensions](docs/Dimensions.md)
 - [DiscoveredModel](docs/DiscoveredModel.md)
 - [EstimateCandidate](docs/EstimateCandidate.md)
 - [EstimateResponse](docs/EstimateResponse.md)
 - [GitHubPluginInstall](docs/GitHubPluginInstall.md)
 - [HealthResponse](docs/HealthResponse.md)
 - [HistogramSample](docs/HistogramSample.md)
 - [ImageInput](docs/ImageInput.md)
 - [ImageOutput](docs/ImageOutput.md)
 - [ImageParameters](docs/ImageParameters.md)
 - [ImageRequest](docs/ImageRequest.md)
 - [ImageTaskResponse](docs/ImageTaskResponse.md)
 - [InputInner](docs/InputInner.md)
 - [InputInner1](docs/InputInner1.md)
 - [InputInner2](docs/InputInner2.md)
 - [LyricsInput](docs/LyricsInput.md)
 - [ManagedBackend](docs/ManagedBackend.md)
 - [ManagedBudget](docs/ManagedBudget.md)
 - [ManagedKey](docs/ManagedKey.md)
 - [ManagedProxy](docs/ManagedProxy.md)
 - [ManagedRoutingProfile](docs/ManagedRoutingProfile.md)
 - [ManagedTask](docs/ManagedTask.md)
 - [ManagedUsage](docs/ManagedUsage.md)
 - [ManagementConfig](docs/ManagementConfig.md)
 - [ManagementConfigResponse](docs/ManagementConfigResponse.md)
 - [ManagementMetrics](docs/ManagementMetrics.md)
 - [ManagementStatus](docs/ManagementStatus.md)
 - [ManagementTaskList](docs/ManagementTaskList.md)
 - [ManagementUsageList](docs/ManagementUsageList.md)
 - [ModelEntry](docs/ModelEntry.md)
 - [ModelLimitsEntry](docs/ModelLimitsEntry.md)
 - [ModelLimitsListResponse](docs/ModelLimitsListResponse.md)
 - [ModelListResponse](docs/ModelListResponse.md)
 - [ModelSpend](docs/ModelSpend.md)
 - [MusicAudioInput](docs/MusicAudioInput.md)
 - [MusicImageInput](docs/MusicImageInput.md)
 - [MusicOutput](docs/MusicOutput.md)
 - [MusicParameters](docs/MusicParameters.md)
 - [MusicRequest](docs/MusicRequest.md)
 - [MusicTaskResponse](docs/MusicTaskResponse.md)
 - [PluginDiscoveryError](docs/PluginDiscoveryError.md)
 - [PluginEntry](docs/PluginEntry.md)
 - [PluginManifest](docs/PluginManifest.md)
 - [PluginOptions](docs/PluginOptions.md)
 - [PluginSource](docs/PluginSource.md)
 - [PluginStore](docs/PluginStore.md)
 - [ProblemDetail](docs/ProblemDetail.md)
 - [ProxyAccount](docs/ProxyAccount.md)
 - [ProxyRuntime](docs/ProxyRuntime.md)
 - [RequestUsage](docs/RequestUsage.md)
 - [ResourceLinks](docs/ResourceLinks.md)
 - [ResourceMetrics](docs/ResourceMetrics.md)
 - [RoutingAdjustment](docs/RoutingAdjustment.md)
 - [RoutingDirective](docs/RoutingDirective.md)
 - [RoutingInfo](docs/RoutingInfo.md)
 - [SelectionHealth](docs/SelectionHealth.md)
 - [SpokenWord](docs/SpokenWord.md)
 - [TaskError](docs/TaskError.md)
 - [TextInput](docs/TextInput.md)
 - [TranscriptSegment](docs/TranscriptSegment.md)
 - [TranscriptWord](docs/TranscriptWord.md)
 - [TranscriptionAudioInput](docs/TranscriptionAudioInput.md)
 - [TranscriptionOutput](docs/TranscriptionOutput.md)
 - [TranscriptionParameters](docs/TranscriptionParameters.md)
 - [TranscriptionRequest](docs/TranscriptionRequest.md)
 - [TranscriptionTaskResponse](docs/TranscriptionTaskResponse.md)
 - [Usage](docs/Usage.md)
 - [UsagePeriod](docs/UsagePeriod.md)
 - [UsageResponse](docs/UsageResponse.md)
 - [VideoAudioInput](docs/VideoAudioInput.md)
 - [VideoImageInput](docs/VideoImageInput.md)
 - [VideoInput](docs/VideoInput.md)
 - [VideoOutput](docs/VideoOutput.md)
 - [VideoParameters](docs/VideoParameters.md)
 - [VideoRequest](docs/VideoRequest.md)
 - [VideoTaskResponse](docs/VideoTaskResponse.md)
 - [VoiceCloneRequest](docs/VoiceCloneRequest.md)
 - [VoiceConsent](docs/VoiceConsent.md)
 - [VoiceDesignParameters](docs/VoiceDesignParameters.md)
 - [VoiceDesignRequest](docs/VoiceDesignRequest.md)
 - [VoiceListResponse](docs/VoiceListResponse.md)
 - [VoiceParameters](docs/VoiceParameters.md)
 - [VoiceResponse](docs/VoiceResponse.md)
 - [VoiceSampleInput](docs/VoiceSampleInput.md)


<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="BearerAuth"></a>
### BearerAuth

- **Type**: Bearer authentication (API key)

<a id="ManagementAuth"></a>
### ManagementAuth

- **Type**: Bearer authentication (Management API key)

