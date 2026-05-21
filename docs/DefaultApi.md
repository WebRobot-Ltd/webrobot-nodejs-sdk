# DefaultApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**_delete**](DefaultApi.md#_delete) | **DELETE** /api/strapi-tables/{table}/{id} |  |
| [**addJobToProject**](DefaultApi.md#addjobtoproject) | **POST** /webrobot/api/projects/id/{projectId}/jobs |  |
| [**apply**](DefaultApi.md#apply) | **POST** /webrobot/api/manifest/apply |  |
| [**applyMigrations**](DefaultApi.md#applymigrations) | **POST** /webrobot/api/admin/bundles/{id}/apply-migrations |  |
| [**approveBundle**](DefaultApi.md#approvebundle) | **POST** /webrobot/api/admin/bundles/{id}/approve |  |
| [**assignUserToOrganization**](DefaultApi.md#assignusertoorganization) | **POST** /webrobot/api/auth/organizations/{id}/assign-user |  |
| [**bootstrapForOrganization**](DefaultApi.md#bootstrapfororganization) | **POST** /webrobot/api/ean-image-sourcing/bootstrap/organization/{organizationId} |  |
| [**cancel**](DefaultApi.md#cancel) | **DELETE** /webrobot/api/agentic/{eid} |  |
| [**cancelExecution**](DefaultApi.md#cancelexecution) | **DELETE** /webrobot/api/demo/executions/{executionId} |  |
| [**cancelExecution1**](DefaultApi.md#cancelexecution1) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId} |  |
| [**cancelTraining**](DefaultApi.md#canceltraining) | **DELETE** /webrobot/api/ai-providers/providers/{provider}/training/{jobId} |  |
| [**cmfClose**](DefaultApi.md#cmfclose) | **DELETE** /webrobot/api/demo/wizard/cmf/{sessionId} |  |
| [**cmfOpen**](DefaultApi.md#cmfopen) | **POST** /webrobot/api/demo/wizard/cmf/open |  |
| [**cmfStep**](DefaultApi.md#cmfstep) | **POST** /webrobot/api/demo/wizard/cmf/step |  |
| [**completion**](DefaultApi.md#completionoperation) | **POST** /webrobot/api/agentic/{eid}/completion |  |
| [**copyAgent**](DefaultApi.md#copyagent) | **POST** /webrobot/api/agents/{agentId}/copy |  |
| [**createAgent**](DefaultApi.md#createagent) | **POST** /webrobot/api/agents |  |
| [**createApiKey**](DefaultApi.md#createapikey) | **POST** /webrobot/api/auth/api-keys |  |
| [**createBillingPlan**](DefaultApi.md#createbillingplan) | **POST** /webrobot/api/billing/plans |  |
| [**createCategory**](DefaultApi.md#createcategory) | **POST** /webrobot/api/categories |  |
| [**createCloudCredential**](DefaultApi.md#createcloudcredential) | **POST** /webrobot/api/cloud-credentials |  |
| [**createCronJob**](DefaultApi.md#createcronjob) | **POST** /webrobot/cloud/scheduler/cronjobs |  |
| [**createCustomPlan**](DefaultApi.md#createcustomplan) | **POST** /webrobot/api/billing/custom-plan |  |
| [**createDataset**](DefaultApi.md#createdataset) | **POST** /webrobot/api/datasets |  |
| [**createOrUpdateVersion**](DefaultApi.md#createorupdateversion) | **POST** /webrobot/api/admin/etl-library-versions |  |
| [**createOrganization**](DefaultApi.md#createorganization) | **POST** /webrobot/api/auth/organizations |  |
| [**createProfile**](DefaultApi.md#createprofile) | **POST** /webrobot/api/agentic/profiles |  |
| [**createProject**](DefaultApi.md#createproject) | **POST** /webrobot/api/projects |  |
| [**createTask**](DefaultApi.md#createtask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks |  |
| [**decryptField**](DefaultApi.md#decryptfield) | **POST** /webrobot/api/cloud-credentials/id/{credentialId}/decrypt-field |  |
| [**deleteAgent**](DefaultApi.md#deleteagent) | **DELETE** /webrobot/api/agents/{agentId} |  |
| [**deleteApiKey**](DefaultApi.md#deleteapikey) | **DELETE** /webrobot/api/auth/api-keys/{key_id} |  |
| [**deleteBillingPlan**](DefaultApi.md#deletebillingplan) | **DELETE** /webrobot/api/billing/plans/{id} |  |
| [**deleteCategory**](DefaultApi.md#deletecategory) | **DELETE** /webrobot/api/categories/id/{categoryId} |  |
| [**deleteCloudCredential**](DefaultApi.md#deletecloudcredential) | **DELETE** /webrobot/api/cloud-credentials/id/{credentialId} |  |
| [**deleteCronJob**](DefaultApi.md#deletecronjob) | **DELETE** /webrobot/cloud/scheduler/cronjobs/{name} |  |
| [**deleteDataset**](DefaultApi.md#deletedataset) | **DELETE** /webrobot/api/datasets-legacy/{projectId}/{botId}/{datasetId} |  |
| [**deleteDataset1**](DefaultApi.md#deletedataset1) | **DELETE** /webrobot/api/datasets/{datasetId} |  |
| [**deleteDatasetVersion**](DefaultApi.md#deletedatasetversion) | **DELETE** /webrobot/api/datasets-legacy/version/id/{versionsetId} |  |
| [**deleteInstallation**](DefaultApi.md#deleteinstallation) | **DELETE** /webrobot/api/admin/plugin-installations/{id} |  |
| [**deleteProfile**](DefaultApi.md#deleteprofile) | **DELETE** /webrobot/api/agentic/profiles/{id} |  |
| [**deleteProject**](DefaultApi.md#deleteproject) | **DELETE** /webrobot/api/projects/id/{projectId} |  |
| [**deletePythonExtension**](DefaultApi.md#deletepythonextension) | **DELETE** /webrobot/api/python-extensions/python-extensions/{extensionId} |  |
| [**deleteTask**](DefaultApi.md#deletetask) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} |  |
| [**deleteUserInvite**](DefaultApi.md#deleteuserinvite) | **DELETE** /webrobot/api/auth/user-invites/{id} |  |
| [**deleteVersion**](DefaultApi.md#deleteversion) | **DELETE** /webrobot/api/admin/etl-library-versions/id/{id} |  |
| [**deprecateBundle**](DefaultApi.md#deprecatebundle) | **POST** /webrobot/api/admin/bundles/{id}/deprecate |  |
| [**disablePlugin**](DefaultApi.md#disableplugin) | **POST** /webrobot/api/admin/plugins/{pluginId}/disable |  |
| [**disablePlugin1**](DefaultApi.md#disableplugin1) | **POST** /webrobot/api/admin/plugin-installations/{id}/disable |  |
| [**disablePluginForOrganization**](DefaultApi.md#disablepluginfororganization) | **POST** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations/{organizationId}/disable |  |
| [**downloadBundle**](DefaultApi.md#downloadbundle) | **GET** /webrobot/api/admin/bundles/{id}/download |  |
| [**downloadCliPlugin**](DefaultApi.md#downloadcliplugin) | **GET** /webrobot/api/admin/bundles/cli-plugins/{pluginId} |  |
| [**downloadModel**](DefaultApi.md#downloadmodel) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/download |  |
| [**downloadUiZip**](DefaultApi.md#downloaduizip) | **GET** /webrobot/api/admin/plugin-installations/{pluginId}/ui/download |  |
| [**enableByPluginIdForOrganization**](DefaultApi.md#enablebypluginidfororganization) | **POST** /webrobot/api/admin/plugin-installations/by-plugin-id/{pluginId}/organizations/{organizationId}/enable |  |
| [**enablePlugin**](DefaultApi.md#enableplugin) | **POST** /webrobot/api/admin/plugins/{pluginId}/enable |  |
| [**enablePlugin1**](DefaultApi.md#enableplugin1) | **POST** /webrobot/api/admin/plugin-installations/{id}/enable |  |
| [**enablePluginForOrganization**](DefaultApi.md#enablepluginfororganization) | **POST** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations/{organizationId}/enable |  |
| [**estimateCost**](DefaultApi.md#estimatecost) | **POST** /webrobot/api/ai-providers/providers/{provider}/cost-estimate |  |
| [**executeDemo**](DefaultApi.md#executedemo) | **POST** /webrobot/api/demo/execute/{pipeline-name} |  |
| [**executeJob**](DefaultApi.md#executejob) | **POST** /webrobot/api/ean-image-sourcing/{country}/execute |  |
| [**executeJob1**](DefaultApi.md#executejob1) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/execute |  |
| [**executeQuery**](DefaultApi.md#executequery) | **POST** /webrobot/api/datasets/query |  |
| [**extractDirect**](DefaultApi.md#extractdirect) | **POST** /webrobot/api/extract/direct |  |
| [**findAll**](DefaultApi.md#findall) | **GET** /api/strapi-tables/{table} |  |
| [**generatePipeline**](DefaultApi.md#generatepipeline) | **POST** /webrobot/api/demo/generate-pipeline |  |
| [**generatePysparkCode**](DefaultApi.md#generatepysparkcode) | **POST** /webrobot/api/python-extensions/python-extensions/{extensionId}/generate-pyspark |  |
| [**getAgent**](DefaultApi.md#getagent) | **GET** /webrobot/api/agents/{categoryId}/{agentId} |  |
| [**getAgentExtensions**](DefaultApi.md#getagentextensions) | **GET** /webrobot/api/python-extensions/agents/{agentId}/extensions |  |
| [**getAgentFromName**](DefaultApi.md#getagentfromname) | **GET** /webrobot/api/agents/{categoryId}/name/{agentName} |  |
| [**getAgentPythonExtensions**](DefaultApi.md#getagentpythonextensions) | **GET** /webrobot/api/python-extensions/agents/{agentId}/python-extensions |  |
| [**getAllAgents**](DefaultApi.md#getallagents) | **GET** /webrobot/api/agents/{categoryId} |  |
| [**getAllCategories**](DefaultApi.md#getallcategories) | **GET** /webrobot/api/categories |  |
| [**getAllCloudCredentials**](DefaultApi.md#getallcloudcredentials) | **GET** /webrobot/api/cloud-credentials |  |
| [**getAllDatasetVersions**](DefaultApi.md#getalldatasetversions) | **GET** /webrobot/api/datasets-legacy/{projectId}/{botId}/versions |  |
| [**getAllDatasets**](DefaultApi.md#getalldatasets) | **GET** /webrobot/api/datasets-legacy/datasets |  |
| [**getAllDatasets1**](DefaultApi.md#getalldatasets1) | **GET** /webrobot/api/datasets |  |
| [**getAllInstallations**](DefaultApi.md#getallinstallations) | **GET** /webrobot/api/admin/plugin-installations |  |
| [**getAllProjects**](DefaultApi.md#getallprojects) | **GET** /webrobot/api/projects |  |
| [**getAllTasks**](DefaultApi.md#getalltasks) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks |  |
| [**getAllVersions**](DefaultApi.md#getallversions) | **GET** /webrobot/api/admin/etl-library-versions |  |
| [**getAllVersionsets**](DefaultApi.md#getallversionsets) | **GET** /webrobot/api/datasets-legacy/{datasetId}/versions |  |
| [**getBillingPlans**](DefaultApi.md#getbillingplans) | **GET** /webrobot/api/billing/plans |  |
| [**getBootstrapStatus**](DefaultApi.md#getbootstrapstatus) | **GET** /webrobot/api/ean-image-sourcing/bootstrap/status |  |
| [**getBundleScan**](DefaultApi.md#getbundlescan) | **GET** /webrobot/api/admin/bundles/{id}/scan |  |
| [**getById**](DefaultApi.md#getbyid) | **GET** /api/strapi-tables/{table}/{id} |  |
| [**getCapabilities**](DefaultApi.md#getcapabilities) | **GET** /webrobot/cloud/spark/capabilities |  |
| [**getCatalogStages**](DefaultApi.md#getcatalogstages) | **GET** /webrobot/api/demo/catalog/stages |  |
| [**getCategory**](DefaultApi.md#getcategory) | **GET** /webrobot/api/categories/id/{categoryId} |  |
| [**getCategoryFromName**](DefaultApi.md#getcategoryfromname) | **GET** /webrobot/api/categories/{categoryName} |  |
| [**getCloudCredentialById**](DefaultApi.md#getcloudcredentialbyid) | **GET** /webrobot/api/cloud-credentials/id/{credentialId} |  |
| [**getCloudCredentialsByProvider**](DefaultApi.md#getcloudcredentialsbyprovider) | **GET** /webrobot/api/cloud-credentials/provider/{provider} |  |
| [**getCronJob**](DefaultApi.md#getcronjob) | **GET** /webrobot/cloud/scheduler/cronjobs/{name} |  |
| [**getCurrentUser**](DefaultApi.md#getcurrentuser) | **GET** /webrobot/api/auth/me |  |
| [**getDataset**](DefaultApi.md#getdataset) | **GET** /webrobot/api/datasets-legacy/{projectId}/{botId}/{datasetId} |  |
| [**getDataset1**](DefaultApi.md#getdataset1) | **GET** /webrobot/api/datasets/{datasetId} |  |
| [**getDatasetFields**](DefaultApi.md#getdatasetfields) | **GET** /webrobot/api/datasets/{datasetId}/fields |  |
| [**getDatasetInfoByTask**](DefaultApi.md#getdatasetinfobytask) | **GET** /webrobot/api/datasets/query/task/{taskId}/info |  |
| [**getDatasetInputFile**](DefaultApi.md#getdatasetinputfile) | **GET** /webrobot/api/datasets-legacy/{projectId}/{botId}/{datasetId}/input/url |  |
| [**getDatasetInputFilePagination**](DefaultApi.md#getdatasetinputfilepagination) | **GET** /webrobot/api/datasets-legacy/{projectId}/{botId}/{datasetId}/input/{offset}/{limit} |  |
| [**getDatasetInputFileSize**](DefaultApi.md#getdatasetinputfilesize) | **GET** /webrobot/api/datasets-legacy/{datasetId}/input/size |  |
| [**getDatasetStatus**](DefaultApi.md#getdatasetstatus) | **GET** /webrobot/api/datasets-legacy/datasets/{datasetId}/status |  |
| [**getDatasetVersionInputFile**](DefaultApi.md#getdatasetversioninputfile) | **GET** /webrobot/api/datasets-legacy/{categoryId}/{jobId}/{datasetId}/versions/{versionsetId}/input/url |  |
| [**getDatasetVersionInputFilePagination**](DefaultApi.md#getdatasetversioninputfilepagination) | **GET** /webrobot/api/datasets-legacy/{datasetId}/versions/{versionsetId}/input/{offset}/{limit} |  |
| [**getEffectiveEntitlements**](DefaultApi.md#geteffectiveentitlements) | **GET** /webrobot/api/etl/entitlements |  |
| [**getExecutionLogs**](DefaultApi.md#getexecutionlogs) | **GET** /webrobot/api/demo/executions/{executionId}/logs |  |
| [**getExecutionLogs1**](DefaultApi.md#getexecutionlogs1) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId}/logs |  |
| [**getExecutionOutput**](DefaultApi.md#getexecutionoutput) | **GET** /webrobot/api/demo/executions/{executionId}/output |  |
| [**getExecutionStatus**](DefaultApi.md#getexecutionstatus) | **GET** /webrobot/api/demo/executions/{executionId}/status |  |
| [**getExecutionStatus1**](DefaultApi.md#getexecutionstatus1) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId}/status |  |
| [**getHealth**](DefaultApi.md#gethealth) | **GET** /health |  |
| [**getHtml**](DefaultApi.md#gethtml) | **GET** /webrobot/api/html/{url}/{protocol} |  |
| [**getImagesSimplified**](DefaultApi.md#getimagessimplified) | **POST** /webrobot/api/ean-image-sourcing/{country}/images |  |
| [**getInfo**](DefaultApi.md#getinfo) | **GET** /webrobot/cloud/spark/info |  |
| [**getInfo1**](DefaultApi.md#getinfo1) | **GET** /webrobot/cloud/training/info |  |
| [**getInstallationById**](DefaultApi.md#getinstallationbyid) | **GET** /webrobot/api/admin/plugin-installations/{id} |  |
| [**getJob**](DefaultApi.md#getjob) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId} |  |
| [**getJobLogs**](DefaultApi.md#getjoblogs) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/logs |  |
| [**getJobMetrics**](DefaultApi.md#getjobmetrics) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/metrics |  |
| [**getOrganization**](DefaultApi.md#getorganization) | **GET** /webrobot/api/auth/organizations/{id} |  |
| [**getOrganizationPlugins**](DefaultApi.md#getorganizationplugins) | **GET** /webrobot/api/admin/plugin-installations/../organizations/{organizationId}/plugin-installations |  |
| [**getOrganizationUsers**](DefaultApi.md#getorganizationusers) | **GET** /webrobot/api/auth/organizations/{id}/users |  |
| [**getPartnersByType**](DefaultApi.md#getpartnersbytype) | **GET** /webrobot/api/auth/partners/{type} |  |
| [**getPluginInfo**](DefaultApi.md#getplugininfo) | **GET** /webrobot/api/demo/info |  |
| [**getPluginInfo1**](DefaultApi.md#getplugininfo1) | **GET** /webrobot/api/ean-image-sourcing/info |  |
| [**getPluginInfo2**](DefaultApi.md#getplugininfo2) | **GET** /webrobot/api/python-extensions/info |  |
| [**getPluginOrganizations**](DefaultApi.md#getpluginorganizations) | **GET** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations |  |
| [**getPluginUsage**](DefaultApi.md#getpluginusage) | **GET** /webrobot/api/admin/plugins/{pluginId}/usage |  |
| [**getProfile**](DefaultApi.md#getprofile) | **GET** /webrobot/api/agentic/profiles/{id} |  |
| [**getProject**](DefaultApi.md#getproject) | **GET** /webrobot/api/projects/id/{projectId} |  |
| [**getProjectFromName**](DefaultApi.md#getprojectfromname) | **GET** /webrobot/api/projects/{projectName} |  |
| [**getProjectJobs**](DefaultApi.md#getprojectjobs) | **GET** /webrobot/api/projects/id/{projectId}/jobs |  |
| [**getProjectMetrics**](DefaultApi.md#getprojectmetrics) | **GET** /webrobot/api/projects/id/{projectId}/metrics |  |
| [**getProjectSchedule**](DefaultApi.md#getprojectschedule) | **GET** /webrobot/api/projects/id/{projectId}/schedule |  |
| [**getStage**](DefaultApi.md#getstage) | **GET** /webrobot/api/manifest/stages/{name} |  |
| [**getStatus**](DefaultApi.md#getstatus) | **GET** /webrobot/api/ean-image-sourcing/{country}/status |  |
| [**getSupportedExtensionTypes**](DefaultApi.md#getsupportedextensiontypes) | **GET** /webrobot/api/python-extensions/supported-types |  |
| [**getSupportedModels**](DefaultApi.md#getsupportedmodels) | **GET** /webrobot/api/ai-providers/providers/{provider}/models |  |
| [**getSupportedProviders**](DefaultApi.md#getsupportedproviders) | **GET** /webrobot/api/ai-providers/providers |  |
| [**getSystemLogs**](DefaultApi.md#getsystemlogs) | **GET** /webrobot/api/projects/admin/system-logs |  |
| [**getTableColumns**](DefaultApi.md#gettablecolumns) | **GET** /webrobot/api/datasets/query/columns |  |
| [**getTask**](DefaultApi.md#gettask) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} |  |
| [**getTaskByOutputDataset**](DefaultApi.md#gettaskbyoutputdataset) | **GET** /webrobot/api/datasets/query/by-dataset/{datasetId}/task |  |
| [**getTaskMetrics**](DefaultApi.md#gettaskmetrics) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/metrics |  |
| [**getTaskStatus**](DefaultApi.md#gettaskstatus) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/status |  |
| [**getTrainingLogs**](DefaultApi.md#gettraininglogs) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/logs |  |
| [**getTrainingStatus**](DefaultApi.md#gettrainingstatus) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/status |  |
| [**getUiDefinitions**](DefaultApi.md#getuidefinitions) | **GET** /webrobot/api/admin/plugin-installations/ui-definitions |  |
| [**getUploadFileUrl**](DefaultApi.md#getuploadfileurl) | **GET** /webrobot/api/datasets-legacy/{categoryId}/{jobId}/upload/{attachmentName} |  |
| [**getUrlDownload**](DefaultApi.md#geturldownload) | **GET** /webrobot/api/package/download |  |
| [**getUrlUpload**](DefaultApi.md#geturlupload) | **GET** /webrobot/api/package/upload |  |
| [**getUserInvites**](DefaultApi.md#getuserinvites) | **GET** /webrobot/api/auth/user-invites |  |
| [**getVersionByBuildTypeAndBuildNumber**](DefaultApi.md#getversionbybuildtypeandbuildnumber) | **GET** /webrobot/api/admin/etl-library-versions/build-type/{buildType}/build-number/{buildNumber} |  |
| [**getVersionById**](DefaultApi.md#getversionbyid) | **GET** /webrobot/api/admin/etl-library-versions/id/{id} |  |
| [**getVersionset**](DefaultApi.md#getversionset) | **GET** /webrobot/api/datasets-legacy/version/id/{versionsetId} |  |
| [**getVersionsetFromVersion**](DefaultApi.md#getversionsetfromversion) | **POST** /webrobot/api/datasets-legacy/{datasetId}/versions/version/{version} |  |
| [**getVersionsetFromVersionBase**](DefaultApi.md#getversionsetfromversionbase) | **GET** /webrobot/api/datasets-legacy/{datasetId}/versions/version/{version}/base |  |
| [**healthCheck**](DefaultApi.md#healthcheck) | **GET** /webrobot/cloud/spark/health |  |
| [**healthCheck1**](DefaultApi.md#healthcheck1) | **GET** /webrobot/cloud/training/health |  |
| [**indexDataset**](DefaultApi.md#indexdataset) | **POST** /webrobot/api/datasets/{datasetId}/index |  |
| [**infer**](DefaultApi.md#inferoperation) | **POST** /webrobot/api/llm/infer |  |
| [**insert**](DefaultApi.md#insert) | **POST** /api/strapi-tables/{table} |  |
| [**installBundle**](DefaultApi.md#installbundle) | **POST** /webrobot/api/admin/bundles/install |  |
| [**jobCompletionWebhook**](DefaultApi.md#jobcompletionwebhookoperation) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/completion |  |
| [**listAdapters**](DefaultApi.md#listadapters) | **GET** /webrobot/api/admin/cloud-adapters |  |
| [**listApiKeys**](DefaultApi.md#listapikeys) | **GET** /webrobot/api/auth/api-keys |  |
| [**listAvailable**](DefaultApi.md#listavailable) | **GET** /webrobot/api/admin/cloud-adapters/available |  |
| [**listBundles**](DefaultApi.md#listbundles) | **GET** /webrobot/api/admin/bundles |  |
| [**listCharges**](DefaultApi.md#listcharges) | **GET** /webrobot/api/admin/marketplace-billing/charges |  |
| [**listCliPlugins**](DefaultApi.md#listcliplugins) | **GET** /webrobot/api/admin/bundles/cli-plugins-list |  |
| [**listCronJobs**](DefaultApi.md#listcronjobs) | **GET** /webrobot/cloud/scheduler/cronjobs |  |
| [**listDemos**](DefaultApi.md#listdemos) | **GET** /webrobot/api/demo/list |  |
| [**listExecutions**](DefaultApi.md#listexecutions) | **GET** /webrobot/api/agentic/executions |  |
| [**listMyAdapters**](DefaultApi.md#listmyadapters) | **GET** /webrobot/api/admin/cloud-adapters/mine |  |
| [**listPayouts**](DefaultApi.md#listpayouts) | **GET** /webrobot/api/admin/marketplace-billing/payouts |  |
| [**listPlugins**](DefaultApi.md#listplugins) | **GET** /webrobot/api/admin/plugins |  |
| [**listProfiles**](DefaultApi.md#listprofiles) | **GET** /webrobot/api/agentic/profiles |  |
| [**listProviders**](DefaultApi.md#listproviders) | **GET** /webrobot/api/llm/providers |  |
| [**listRevenueShare**](DefaultApi.md#listrevenueshare) | **GET** /webrobot/api/admin/agency-billing/revenue-share |  |
| [**listStages**](DefaultApi.md#liststages) | **GET** /webrobot/api/catalog/stages |  |
| [**listStages1**](DefaultApi.md#liststages1) | **GET** /webrobot/api/manifest/stages |  |
| [**listTables**](DefaultApi.md#listtables) | **GET** /webrobot/api/datasets/query/tables |  |
| [**markFailed**](DefaultApi.md#markfailed) | **POST** /webrobot/api/admin/marketplace-billing/charges/by-invoice/{invoiceId}/mark-failed |  |
| [**markPaid**](DefaultApi.md#markpaid) | **POST** /webrobot/api/admin/marketplace-billing/charges/by-invoice/{invoiceId}/mark-paid |  |
| [**markZombieTasks**](DefaultApi.md#markzombietasks) | **POST** /webrobot/api/projects/admin/tasks/mark-zombies |  |
| [**probeAdapter**](DefaultApi.md#probeadapter) | **POST** /webrobot/api/admin/cloud-adapters/{providerKey}/probe |  |
| [**processYamlExtensions**](DefaultApi.md#processyamlextensions) | **POST** /webrobot/api/python-extensions/process-yaml |  |
| [**publishModel**](DefaultApi.md#publishmodel) | **POST** /webrobot/api/ai-providers/providers/huggingface/models/publish |  |
| [**queryDatasetByTask**](DefaultApi.md#querydatasetbytask) | **POST** /webrobot/api/datasets/query/task/{taskId} |  |
| [**queryImages**](DefaultApi.md#queryimages) | **POST** /webrobot/api/ean-image-sourcing/{country}/query |  |
| [**refreshOrganizationsBillingStatus**](DefaultApi.md#refreshorganizationsbillingstatus) | **POST** /webrobot/api/auth/organizations/billing/refresh |  |
| [**refund**](DefaultApi.md#refund) | **POST** /webrobot/api/admin/marketplace-billing/charges/{id}/refund |  |
| [**registerPlugin**](DefaultApi.md#registerplugin) | **POST** /webrobot/api/admin/plugin-installations |  |
| [**registerPythonExtension**](DefaultApi.md#registerpythonextension) | **POST** /webrobot/api/python-extensions/python-extensions/register |  |
| [**rejectBundle**](DefaultApi.md#rejectbundle) | **POST** /webrobot/api/admin/bundles/{id}/reject |  |
| [**reloadPipelines**](DefaultApi.md#reloadpipelines) | **POST** /webrobot/api/demo/reload-pipelines |  |
| [**reloadPlugins**](DefaultApi.md#reloadplugins) | **POST** /webrobot/api/admin/plugin-installations/reload |  |
| [**removeJobFromProject**](DefaultApi.md#removejobfromproject) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId} |  |
| [**reportHealth**](DefaultApi.md#reporthealth) | **POST** /webrobot/api/admin/cloud-adapters/{providerKey}/health |  |
| [**rescheduleEvents**](DefaultApi.md#rescheduleeventsoperation) | **POST** /webrobot/api/streaming/reschedule-events |  |
| [**rollup**](DefaultApi.md#rollup) | **POST** /webrobot/api/admin/stage-usage/rollup |  |
| [**runCharges**](DefaultApi.md#runcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-charges |  |
| [**runHealthCheck**](DefaultApi.md#runhealthcheck) | **POST** /webrobot/api/admin/cloud-adapters/run-health-check |  |
| [**runOrchestrationCharges**](DefaultApi.md#runorchestrationcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-orchestration-charges |  |
| [**runPayouts**](DefaultApi.md#runpayouts) | **POST** /webrobot/api/admin/marketplace-billing/run-payouts |  |
| [**runProviderEndpointCharges**](DefaultApi.md#runproviderendpointcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-provider-endpoint-charges |  |
| [**runRevenueShare**](DefaultApi.md#runrevenueshare) | **POST** /webrobot/api/admin/agency-billing/run-revenue-share |  |
| [**saveGeneratedPipeline**](DefaultApi.md#savegeneratedpipeline) | **POST** /webrobot/api/demo/save-generated-pipeline |  |
| [**scheduleJob**](DefaultApi.md#schedulejob) | **POST** /webrobot/api/ean-image-sourcing/{country}/schedule |  |
| [**serveDemoApp**](DefaultApi.md#servedemoapp) | **GET** /webrobot/api/demo/app |  |
| [**serveStaticFile**](DefaultApi.md#servestaticfile) | **GET** /webrobot/api/demo/app/{filename} |  |
| [**setProjectSchedule**](DefaultApi.md#setprojectschedule) | **PUT** /webrobot/api/projects/id/{projectId}/schedule |  |
| [**start**](DefaultApi.md#startoperation) | **POST** /webrobot/api/agentic/start |  |
| [**startExportAll**](DefaultApi.md#startexportall) | **GET** /webrobot/api/package/export/all |  |
| [**startExportOrganization**](DefaultApi.md#startexportorganization) | **GET** /webrobot/api/package/export/organization/{organizationId} |  |
| [**startExportOrganizationWithOptions**](DefaultApi.md#startexportorganizationwithoptions) | **POST** /webrobot/api/package/export/organization/{organizationId} |  |
| [**startExportProject**](DefaultApi.md#startexportproject) | **GET** /webrobot/api/package/export/id/{projectId} |  |
| [**startImportAll**](DefaultApi.md#startimportall) | **GET** /webrobot/api/package/import/all |  |
| [**startImportAllWithOptions**](DefaultApi.md#startimportallwithoptions) | **POST** /webrobot/api/package/import/all |  |
| [**startImportOrganization**](DefaultApi.md#startimportorganization) | **GET** /webrobot/api/package/import/organization/{organizationId} |  |
| [**startImportOrganizationWithOptions**](DefaultApi.md#startimportorganizationwithoptions) | **POST** /webrobot/api/package/import/organization/{organizationId} |  |
| [**startImportProject**](DefaultApi.md#startimportproject) | **GET** /webrobot/api/package/import/id/{projectId} |  |
| [**startImportProjectWithOptions**](DefaultApi.md#startimportprojectwithoptions) | **POST** /webrobot/api/package/import/id/{projectId} |  |
| [**startTask**](DefaultApi.md#starttask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/start |  |
| [**startTraining**](DefaultApi.md#starttraining) | **POST** /webrobot/api/ai-providers/providers/{provider}/training |  |
| [**status**](DefaultApi.md#status) | **GET** /webrobot/api/agentic/{eid} |  |
| [**stopJob**](DefaultApi.md#stopjob) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/stop |  |
| [**stopTask**](DefaultApi.md#stoptask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/stop |  |
| [**suggestStages**](DefaultApi.md#suggeststages) | **POST** /webrobot/api/demo/wizard/suggest |  |
| [**test**](DefaultApi.md#test) | **GET** /webrobot/api/categories/test |  |
| [**test1**](DefaultApi.md#test1) | **GET** /webrobot/api/projects/test |  |
| [**testCloudCredential**](DefaultApi.md#testcloudcredential) | **POST** /webrobot/api/cloud-credentials/test |  |
| [**update**](DefaultApi.md#update) | **PUT** /api/strapi-tables/{table}/{id} |  |
| [**updateAdapter**](DefaultApi.md#updateadapter) | **PUT** /webrobot/api/admin/cloud-adapters/{providerKey} |  |
| [**updateAgent**](DefaultApi.md#updateagent) | **PUT** /webrobot/api/agents/{categoryId}/{agentId} |  |
| [**updateAgentPythonExtensions**](DefaultApi.md#updateagentpythonextensions) | **POST** /webrobot/api/python-extensions/agents/{agentId}/python-extensions |  |
| [**updateBillingPlan**](DefaultApi.md#updatebillingplan) | **PUT** /webrobot/api/billing/plans/{id} |  |
| [**updateCategory**](DefaultApi.md#updatecategory) | **PUT** /webrobot/api/categories/id/{categoryId} |  |
| [**updateCloudCredential**](DefaultApi.md#updatecloudcredential) | **PUT** /webrobot/api/cloud-credentials/id/{credentialId} |  |
| [**updateDataset**](DefaultApi.md#updatedataset) | **PUT** /webrobot/api/datasets/{datasetId} |  |
| [**updateInstallation**](DefaultApi.md#updateinstallation) | **PUT** /webrobot/api/admin/plugin-installations/{id} |  |
| [**updateJob**](DefaultApi.md#updatejob) | **PUT** /webrobot/api/projects/id/{projectId}/jobs/{jobId} |  |
| [**updateOrganization**](DefaultApi.md#updateorganization) | **PUT** /webrobot/api/auth/organizations/{id} |  |
| [**updateProfile**](DefaultApi.md#updateprofile) | **PUT** /webrobot/api/agentic/profiles/{id} |  |
| [**updateProject**](DefaultApi.md#updateproject) | **PUT** /webrobot/api/projects/id/{projectId} |  |
| [**updatePythonExtension**](DefaultApi.md#updatepythonextension) | **PUT** /webrobot/api/python-extensions/python-extensions/{extensionId} |  |
| [**updateTask**](DefaultApi.md#updatetask) | **PUT** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} |  |
| [**updateVersion**](DefaultApi.md#updateversion) | **PUT** /webrobot/api/admin/etl-library-versions/id/{id} |  |
| [**uploadCsv**](DefaultApi.md#uploadcsv) | **POST** /webrobot/api/ean-image-sourcing/{country}/upload |  |
| [**uploadDataset**](DefaultApi.md#uploaddataset) | **POST** /webrobot/api/demo/upload-dataset/{pipeline-name} |  |
| [**uploadDataset1**](DefaultApi.md#uploaddataset1) | **POST** /webrobot/api/ai-providers/providers/{provider}/datasets |  |
| [**uploadDataset2**](DefaultApi.md#uploaddataset2) | **POST** /webrobot/api/datasets-legacy/{projectId}/{botId} |  |
| [**uploadDatasetFile**](DefaultApi.md#uploaddatasetfile) | **POST** /webrobot/api/datasets/upload |  |
| [**uploadFile**](DefaultApi.md#uploadfile) | **POST** /webrobot/api/package/upload |  |
| [**uploadPlugin**](DefaultApi.md#uploadplugin) | **POST** /webrobot/api/admin/plugins/upload |  |
| [**validate**](DefaultApi.md#validate) | **POST** /webrobot/api/manifest/validate |  |
| [**validatePythonExtension**](DefaultApi.md#validatepythonextension) | **POST** /webrobot/api/python-extensions/validate |  |
| [**wizardInferActions**](DefaultApi.md#wizardinferactions) | **POST** /webrobot/api/demo/wizard/infer-actions |  |
| [**wizardInferFields**](DefaultApi.md#wizardinferfields) | **POST** /webrobot/api/demo/wizard/infer-fields |  |
| [**wizardInferSegment**](DefaultApi.md#wizardinfersegment) | **POST** /webrobot/api/demo/wizard/infer-segment |  |
| [**wizardInferSelector**](DefaultApi.md#wizardinferselector) | **POST** /webrobot/api/demo/wizard/infer-selector |  |
| [**wizardProxy**](DefaultApi.md#wizardproxy) | **GET** /webrobot/api/demo/wizard/proxy |  |
| [**wizardSuggestFieldNames**](DefaultApi.md#wizardsuggestfieldnames) | **POST** /webrobot/api/demo/wizard/suggest-field-names |  |
| [**wizardValidate**](DefaultApi.md#wizardvalidate) | **POST** /webrobot/api/demo/wizard/validate |  |



## _delete

> _delete(table, id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    table: table_example,
    // string
    id: id_example,
  } satisfies DeleteRequest;

  try {
    const data = await api._delete(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **table** | `string` |  | [Defaults to `undefined`] |
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## addJobToProject

> addJobToProject(projectId, jobDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { AddJobToProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // JobDto (optional)
    jobDto: ...,
  } satisfies AddJobToProjectRequest;

  try {
    const data = await api.addJobToProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobDto** | [JobDto](JobDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## apply

> apply(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ApplyRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ApplyRequest;

  try {
    const data = await api.apply(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## applyMigrations

> applyMigrations(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ApplyMigrationsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies ApplyMigrationsRequest;

  try {
    const data = await api.applyMigrations(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## approveBundle

> approveBundle(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ApproveBundleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies ApproveBundleRequest;

  try {
    const data = await api.approveBundle(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## assignUserToOrganization

> assignUserToOrganization(id, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { AssignUserToOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    id: id_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies AssignUserToOrganizationRequest;

  try {
    const data = await api.assignUserToOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## bootstrapForOrganization

> bootstrapForOrganization(organizationId, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { BootstrapForOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies BootstrapForOrganizationRequest;

  try {
    const data = await api.bootstrapForOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cancel

> cancel(eid)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CancelRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    eid: eid_example,
  } satisfies CancelRequest;

  try {
    const data = await api.cancel(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **eid** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cancelExecution

> cancelExecution(executionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CancelExecutionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    executionId: executionId_example,
  } satisfies CancelExecutionRequest;

  try {
    const data = await api.cancelExecution(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **executionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cancelExecution1

> cancelExecution1(projectId, jobId, executionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CancelExecution1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    executionId: executionId_example,
  } satisfies CancelExecution1Request;

  try {
    const data = await api.cancelExecution1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **executionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cancelTraining

> cancelTraining(provider, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CancelTrainingRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // string
    jobId: jobId_example,
  } satisfies CancelTrainingRequest;

  try {
    const data = await api.cancelTraining(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cmfClose

> cmfClose(sessionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CmfCloseRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    sessionId: sessionId_example,
  } satisfies CmfCloseRequest;

  try {
    const data = await api.cmfClose(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **sessionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cmfOpen

> cmfOpen(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CmfOpenRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CmfOpenRequest;

  try {
    const data = await api.cmfOpen(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## cmfStep

> cmfStep(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CmfStepRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CmfStepRequest;

  try {
    const data = await api.cmfStep(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## completion

> completion(eid, completionRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CompletionOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    eid: eid_example,
    // CompletionRequest (optional)
    completionRequest: ...,
  } satisfies CompletionOperationRequest;

  try {
    const data = await api.completion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **eid** | `string` |  | [Defaults to `undefined`] |
| **completionRequest** | [CompletionRequest](CompletionRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## copyAgent

> copyAgent(agentId, copyToOrganizationsDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CopyAgentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    agentId: agentId_example,
    // CopyToOrganizationsDto (optional)
    copyToOrganizationsDto: ...,
  } satisfies CopyAgentRequest;

  try {
    const data = await api.copyAgent(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentId** | `string` |  | [Defaults to `undefined`] |
| **copyToOrganizationsDto** | [CopyToOrganizationsDto](CopyToOrganizationsDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createAgent

> createAgent(agentDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateAgentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // AgentDto (optional)
    agentDto: ...,
  } satisfies CreateAgentRequest;

  try {
    const data = await api.createAgent(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentDto** | [AgentDto](AgentDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createApiKey

> createApiKey(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateApiKeyRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CreateApiKeyRequest;

  try {
    const data = await api.createApiKey(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBillingPlan

> createBillingPlan(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateBillingPlanRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CreateBillingPlanRequest;

  try {
    const data = await api.createBillingPlan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCategory

> createCategory(jobCategoryDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateCategoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // JobCategoryDto (optional)
    jobCategoryDto: ...,
  } satisfies CreateCategoryRequest;

  try {
    const data = await api.createCategory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **jobCategoryDto** | [JobCategoryDto](JobCategoryDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCloudCredential

> createCloudCredential(cloudCredential)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateCloudCredentialRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // CloudCredential (optional)
    cloudCredential: ...,
  } satisfies CreateCloudCredentialRequest;

  try {
    const data = await api.createCloudCredential(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **cloudCredential** | [CloudCredential](CloudCredential.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCronJob

> createCronJob(cronJobRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateCronJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // CronJobRequest (optional)
    cronJobRequest: ...,
  } satisfies CreateCronJobRequest;

  try {
    const data = await api.createCronJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **cronJobRequest** | [CronJobRequest](CronJobRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCustomPlan

> createCustomPlan(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateCustomPlanRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CreateCustomPlanRequest;

  try {
    const data = await api.createCustomPlan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createDataset

> createDataset(datasetDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // DatasetDto (optional)
    datasetDto: ...,
  } satisfies CreateDatasetRequest;

  try {
    const data = await api.createDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetDto** | [DatasetDto](DatasetDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createOrUpdateVersion

> createOrUpdateVersion(etlLibraryVersionApiDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateOrUpdateVersionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // EtlLibraryVersionApiDto (optional)
    etlLibraryVersionApiDto: ...,
  } satisfies CreateOrUpdateVersionRequest;

  try {
    const data = await api.createOrUpdateVersion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **etlLibraryVersionApiDto** | [EtlLibraryVersionApiDto](EtlLibraryVersionApiDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createOrganization

> createOrganization(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies CreateOrganizationRequest;

  try {
    const data = await api.createOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createProfile

> createProfile(agenticProfile)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateProfileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // AgenticProfile (optional)
    agenticProfile: ...,
  } satisfies CreateProfileRequest;

  try {
    const data = await api.createProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agenticProfile** | [AgenticProfile](AgenticProfile.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createProject

> createProject(jobProjectDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // JobProjectDto (optional)
    jobProjectDto: ...,
  } satisfies CreateProjectRequest;

  try {
    const data = await api.createProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **jobProjectDto** | [JobProjectDto](JobProjectDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createTask

> createTask(projectId, jobId, taskDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { CreateTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // TaskDto (optional)
    taskDto: ...,
  } satisfies CreateTaskRequest;

  try {
    const data = await api.createTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskDto** | [TaskDto](TaskDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## decryptField

> decryptField(credentialId, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DecryptFieldRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    credentialId: credentialId_example,
    // { [key: string]: string; } (optional)
    requestBody: ...,
  } satisfies DecryptFieldRequest;

  try {
    const data = await api.decryptField(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **credentialId** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: string; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteAgent

> deleteAgent(agentId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteAgentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    agentId: agentId_example,
  } satisfies DeleteAgentRequest;

  try {
    const data = await api.deleteAgent(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteApiKey

> deleteApiKey(keyId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteApiKeyRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    keyId: keyId_example,
  } satisfies DeleteApiKeyRequest;

  try {
    const data = await api.deleteApiKey(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **keyId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteBillingPlan

> deleteBillingPlan(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteBillingPlanRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 56,
  } satisfies DeleteBillingPlanRequest;

  try {
    const data = await api.deleteBillingPlan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCategory

> deleteCategory(categoryId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteCategoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
  } satisfies DeleteCategoryRequest;

  try {
    const data = await api.deleteCategory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCloudCredential

> deleteCloudCredential(credentialId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteCloudCredentialRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    credentialId: credentialId_example,
  } satisfies DeleteCloudCredentialRequest;

  try {
    const data = await api.deleteCloudCredential(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **credentialId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCronJob

> deleteCronJob(name, namespace)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteCronJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    name: name_example,
    // string (optional)
    namespace: namespace_example,
  } satisfies DeleteCronJobRequest;

  try {
    const data = await api.deleteCronJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **name** | `string` |  | [Defaults to `undefined`] |
| **namespace** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDataset

> deleteDataset(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies DeleteDatasetRequest;

  try {
    const data = await api.deleteDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDataset1

> deleteDataset1(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteDataset1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies DeleteDataset1Request;

  try {
    const data = await api.deleteDataset1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDatasetVersion

> deleteDatasetVersion(versionsetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteDatasetVersionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    versionsetId: versionsetId_example,
  } satisfies DeleteDatasetVersionRequest;

  try {
    const data = await api.deleteDatasetVersion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **versionsetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteInstallation

> deleteInstallation(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteInstallationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies DeleteInstallationRequest;

  try {
    const data = await api.deleteInstallation(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteProfile

> deleteProfile(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteProfileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 56,
  } satisfies DeleteProfileRequest;

  try {
    const data = await api.deleteProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteProject

> deleteProject(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies DeleteProjectRequest;

  try {
    const data = await api.deleteProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deletePythonExtension

> deletePythonExtension(extensionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeletePythonExtensionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    extensionId: extensionId_example,
  } satisfies DeletePythonExtensionRequest;

  try {
    const data = await api.deletePythonExtension(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extensionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteTask

> deleteTask(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies DeleteTaskRequest;

  try {
    const data = await api.deleteTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteUserInvite

> deleteUserInvite(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteUserInviteRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    id: id_example,
  } satisfies DeleteUserInviteRequest;

  try {
    const data = await api.deleteUserInvite(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteVersion

> deleteVersion(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeleteVersionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies DeleteVersionRequest;

  try {
    const data = await api.deleteVersion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deprecateBundle

> deprecateBundle(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DeprecateBundleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies DeprecateBundleRequest;

  try {
    const data = await api.deprecateBundle(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## disablePlugin

> disablePlugin(pluginId, buildType)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DisablePluginRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string (optional)
    buildType: buildType_example,
  } satisfies DisablePluginRequest;

  try {
    const data = await api.disablePlugin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **buildType** | `string` |  | [Optional] [Defaults to `&#39;development&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## disablePlugin1

> disablePlugin1(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DisablePlugin1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies DisablePlugin1Request;

  try {
    const data = await api.disablePlugin1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## disablePluginForOrganization

> disablePluginForOrganization(pluginInstallationId, organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DisablePluginForOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    pluginInstallationId: 789,
    // string
    organizationId: organizationId_example,
  } satisfies DisablePluginForOrganizationRequest;

  try {
    const data = await api.disablePluginForOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginInstallationId** | `number` |  | [Defaults to `undefined`] |
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## downloadBundle

> downloadBundle(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DownloadBundleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies DownloadBundleRequest;

  try {
    const data = await api.downloadBundle(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/zip`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## downloadCliPlugin

> downloadCliPlugin(pluginId, version)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DownloadCliPluginRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string (optional)
    version: version_example,
  } satisfies DownloadCliPluginRequest;

  try {
    const data = await api.downloadCliPlugin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **version** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/java-archive`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## downloadModel

> downloadModel(provider, jobId, outputPath)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DownloadModelRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // string
    jobId: jobId_example,
    // string (optional)
    outputPath: outputPath_example,
  } satisfies DownloadModelRequest;

  try {
    const data = await api.downloadModel(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **outputPath** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## downloadUiZip

> downloadUiZip(pluginId, buildType)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { DownloadUiZipRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string (optional)
    buildType: buildType_example,
  } satisfies DownloadUiZipRequest;

  try {
    const data = await api.downloadUiZip(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **buildType** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/zip`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## enableByPluginIdForOrganization

> enableByPluginIdForOrganization(pluginId, organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { EnableByPluginIdForOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string
    organizationId: organizationId_example,
  } satisfies EnableByPluginIdForOrganizationRequest;

  try {
    const data = await api.enableByPluginIdForOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## enablePlugin

> enablePlugin(pluginId, buildType)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { EnablePluginRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string (optional)
    buildType: buildType_example,
  } satisfies EnablePluginRequest;

  try {
    const data = await api.enablePlugin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **buildType** | `string` |  | [Optional] [Defaults to `&#39;development&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## enablePlugin1

> enablePlugin1(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { EnablePlugin1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies EnablePlugin1Request;

  try {
    const data = await api.enablePlugin1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## enablePluginForOrganization

> enablePluginForOrganization(pluginInstallationId, organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { EnablePluginForOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    pluginInstallationId: 789,
    // string
    organizationId: organizationId_example,
  } satisfies EnablePluginForOrganizationRequest;

  try {
    const data = await api.enablePluginForOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginInstallationId** | `number` |  | [Defaults to `undefined`] |
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## estimateCost

> estimateCost(provider, trainingRequestBean)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { EstimateCostRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // TrainingRequestBean (optional)
    trainingRequestBean: ...,
  } satisfies EstimateCostRequest;

  try {
    const data = await api.estimateCost(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **trainingRequestBean** | [TrainingRequestBean](TrainingRequestBean.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## executeDemo

> executeDemo(pipelineName, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ExecuteDemoRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pipelineName: pipelineName_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ExecuteDemoRequest;

  try {
    const data = await api.executeDemo(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pipelineName** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## executeJob

> executeJob(country, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ExecuteJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ExecuteJobRequest;

  try {
    const data = await api.executeJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## executeJob1

> executeJob1(projectId, jobId, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ExecuteJob1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ExecuteJob1Request;

  try {
    const data = await api.executeJob1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## executeQuery

> executeQuery(prestoQueryRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ExecuteQueryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // PrestoQueryRequest (optional)
    prestoQueryRequest: ...,
  } satisfies ExecuteQueryRequest;

  try {
    const data = await api.executeQuery(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **prestoQueryRequest** | [PrestoQueryRequest](PrestoQueryRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## extractDirect

> extractDirect(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ExtractDirectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ExtractDirectRequest;

  try {
    const data = await api.extractDirect(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## findAll

> findAll(table, page, pageSize)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { FindAllRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    table: table_example,
    // number (optional)
    page: 56,
    // number (optional)
    pageSize: 56,
  } satisfies FindAllRequest;

  try {
    const data = await api.findAll(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **table** | `string` |  | [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `0`] |
| **pageSize** | `number` |  | [Optional] [Defaults to `50`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## generatePipeline

> generatePipeline(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GeneratePipelineRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies GeneratePipelineRequest;

  try {
    const data = await api.generatePipeline(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## generatePysparkCode

> generatePysparkCode(extensionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GeneratePysparkCodeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    extensionId: extensionId_example,
  } satisfies GeneratePysparkCodeRequest;

  try {
    const data = await api.generatePysparkCode(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extensionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgent

> getAgent(categoryId, agentId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAgentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
    // string
    agentId: agentId_example,
  } satisfies GetAgentRequest;

  try {
    const data = await api.getAgent(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |
| **agentId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentExtensions

> getAgentExtensions(agentId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAgentExtensionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    agentId: agentId_example,
  } satisfies GetAgentExtensionsRequest;

  try {
    const data = await api.getAgentExtensions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentFromName

> getAgentFromName(categoryId, agentName)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAgentFromNameRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
    // string
    agentName: agentName_example,
  } satisfies GetAgentFromNameRequest;

  try {
    const data = await api.getAgentFromName(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |
| **agentName** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentPythonExtensions

> getAgentPythonExtensions(agentId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAgentPythonExtensionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    agentId: agentId_example,
  } satisfies GetAgentPythonExtensionsRequest;

  try {
    const data = await api.getAgentPythonExtensions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllAgents

> getAllAgents(categoryId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllAgentsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
  } satisfies GetAllAgentsRequest;

  try {
    const data = await api.getAllAgents(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllCategories

> getAllCategories()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllCategoriesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getAllCategories();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllCloudCredentials

> getAllCloudCredentials(provider, page, pageSize)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllCloudCredentialsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    provider: provider_example,
    // number (optional)
    page: 56,
    // number (optional)
    pageSize: 56,
  } satisfies GetAllCloudCredentialsRequest;

  try {
    const data = await api.getAllCloudCredentials(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `0`] |
| **pageSize** | `number` |  | [Optional] [Defaults to `50`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllDatasetVersions

> getAllDatasetVersions()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllDatasetVersionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getAllDatasetVersions();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllDatasets

> getAllDatasets(status)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllDatasetsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    status: status_example,
  } satisfies GetAllDatasetsRequest;

  try {
    const data = await api.getAllDatasets(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **status** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllDatasets1

> getAllDatasets1(type, indexed, format)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllDatasets1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    type: type_example,
    // string (optional)
    indexed: indexed_example,
    // string (optional)
    format: format_example,
  } satisfies GetAllDatasets1Request;

  try {
    const data = await api.getAllDatasets1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **type** | `string` |  | [Optional] [Defaults to `undefined`] |
| **indexed** | `string` |  | [Optional] [Defaults to `undefined`] |
| **format** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllInstallations

> getAllInstallations(organizationId, enabledOnly)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllInstallationsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    organizationId: organizationId_example,
    // boolean (optional)
    enabledOnly: true,
  } satisfies GetAllInstallationsRequest;

  try {
    const data = await api.getAllInstallations(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **enabledOnly** | `boolean` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllProjects

> getAllProjects()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllProjectsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getAllProjects();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllTasks

> getAllTasks(projectId, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllTasksRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
  } satisfies GetAllTasksRequest;

  try {
    const data = await api.getAllTasks(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllVersions

> getAllVersions(buildType, activeOnly)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllVersionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    buildType: buildType_example,
    // boolean (optional)
    activeOnly: true,
  } satisfies GetAllVersionsRequest;

  try {
    const data = await api.getAllVersions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **buildType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **activeOnly** | `boolean` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAllVersionsets

> getAllVersionsets(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetAllVersionsetsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetAllVersionsetsRequest;

  try {
    const data = await api.getAllVersionsets(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getBillingPlans

> getBillingPlans(organizationId, standard)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetBillingPlansRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number (optional)
    organizationId: 56,
    // boolean (optional)
    standard: true,
  } satisfies GetBillingPlansRequest;

  try {
    const data = await api.getBillingPlans(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **standard** | `boolean` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getBootstrapStatus

> getBootstrapStatus()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetBootstrapStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getBootstrapStatus();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getBundleScan

> getBundleScan(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetBundleScanRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies GetBundleScanRequest;

  try {
    const data = await api.getBundleScan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getById

> getById(table, id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetByIdRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    table: table_example,
    // string
    id: id_example,
  } satisfies GetByIdRequest;

  try {
    const data = await api.getById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **table** | `string` |  | [Defaults to `undefined`] |
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCapabilities

> getCapabilities()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCapabilitiesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getCapabilities();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCatalogStages

> getCatalogStages(search)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCatalogStagesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    search: search_example,
  } satisfies GetCatalogStagesRequest;

  try {
    const data = await api.getCatalogStages(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **search** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCategory

> getCategory(categoryId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCategoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
  } satisfies GetCategoryRequest;

  try {
    const data = await api.getCategory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCategoryFromName

> getCategoryFromName(categoryName)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCategoryFromNameRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryName: categoryName_example,
  } satisfies GetCategoryFromNameRequest;

  try {
    const data = await api.getCategoryFromName(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryName** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCloudCredentialById

> getCloudCredentialById(credentialId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCloudCredentialByIdRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    credentialId: credentialId_example,
  } satisfies GetCloudCredentialByIdRequest;

  try {
    const data = await api.getCloudCredentialById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **credentialId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCloudCredentialsByProvider

> getCloudCredentialsByProvider(provider)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCloudCredentialsByProviderRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
  } satisfies GetCloudCredentialsByProviderRequest;

  try {
    const data = await api.getCloudCredentialsByProvider(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCronJob

> getCronJob(name, namespace)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCronJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    name: name_example,
    // string (optional)
    namespace: namespace_example,
  } satisfies GetCronJobRequest;

  try {
    const data = await api.getCronJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **name** | `string` |  | [Defaults to `undefined`] |
| **namespace** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCurrentUser

> getCurrentUser()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetCurrentUserRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getCurrentUser();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDataset

> getDataset(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetRequest;

  try {
    const data = await api.getDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDataset1

> getDataset1(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDataset1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDataset1Request;

  try {
    const data = await api.getDataset1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetFields

> getDatasetFields(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetFieldsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetFieldsRequest;

  try {
    const data = await api.getDatasetFields(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetInfoByTask

> getDatasetInfoByTask(taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetInfoByTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    taskId: taskId_example,
  } satisfies GetDatasetInfoByTaskRequest;

  try {
    const data = await api.getDatasetInfoByTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetInputFile

> getDatasetInputFile(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetInputFileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetInputFileRequest;

  try {
    const data = await api.getDatasetInputFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetInputFilePagination

> getDatasetInputFilePagination(offset, datasetId, limit)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetInputFilePaginationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    offset: 56,
    // string
    datasetId: datasetId_example,
    // number
    limit: 56,
  } satisfies GetDatasetInputFilePaginationRequest;

  try {
    const data = await api.getDatasetInputFilePagination(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **offset** | `number` |  | [Defaults to `undefined`] |
| **datasetId** | `string` |  | [Defaults to `undefined`] |
| **limit** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetInputFileSize

> getDatasetInputFileSize(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetInputFileSizeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetInputFileSizeRequest;

  try {
    const data = await api.getDatasetInputFileSize(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetStatus

> getDatasetStatus(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetStatusRequest;

  try {
    const data = await api.getDatasetStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetVersionInputFile

> getDatasetVersionInputFile(categoryId, jobId, versionsetId, datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetVersionInputFileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
    // string
    jobId: jobId_example,
    // string
    versionsetId: versionsetId_example,
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetVersionInputFileRequest;

  try {
    const data = await api.getDatasetVersionInputFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **versionsetId** | `string` |  | [Defaults to `undefined`] |
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDatasetVersionInputFilePagination

> getDatasetVersionInputFilePagination(projectId, botId, offset, limit, versionsetId, datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetDatasetVersionInputFilePaginationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    botId: botId_example,
    // number
    offset: 56,
    // number
    limit: 56,
    // string
    versionsetId: versionsetId_example,
    // string
    datasetId: datasetId_example,
  } satisfies GetDatasetVersionInputFilePaginationRequest;

  try {
    const data = await api.getDatasetVersionInputFilePagination(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **botId** | `string` |  | [Defaults to `undefined`] |
| **offset** | `number` |  | [Defaults to `undefined`] |
| **limit** | `number` |  | [Defaults to `undefined`] |
| **versionsetId** | `string` |  | [Defaults to `undefined`] |
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getEffectiveEntitlements

> getEffectiveEntitlements(organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetEffectiveEntitlementsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number (optional)
    organizationId: 56,
  } satisfies GetEffectiveEntitlementsRequest;

  try {
    const data = await api.getEffectiveEntitlements(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getExecutionLogs

> getExecutionLogs(executionId, tail, podType, executorIndex)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetExecutionLogsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    executionId: executionId_example,
    // number (optional)
    tail: 56,
    // string (optional)
    podType: podType_example,
    // number (optional)
    executorIndex: 56,
  } satisfies GetExecutionLogsRequest;

  try {
    const data = await api.getExecutionLogs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **executionId** | `string` |  | [Defaults to `undefined`] |
| **tail** | `number` |  | [Optional] [Defaults to `undefined`] |
| **podType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **executorIndex** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getExecutionLogs1

> getExecutionLogs1(projectId, jobId, executionId, podType, executorIndex, podName, tail)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetExecutionLogs1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    executionId: executionId_example,
    // string (optional)
    podType: podType_example,
    // number (optional)
    executorIndex: 56,
    // string (optional)
    podName: podName_example,
    // number (optional)
    tail: 56,
  } satisfies GetExecutionLogs1Request;

  try {
    const data = await api.getExecutionLogs1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **executionId** | `string` |  | [Defaults to `undefined`] |
| **podType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **executorIndex** | `number` |  | [Optional] [Defaults to `undefined`] |
| **podName** | `string` |  | [Optional] [Defaults to `undefined`] |
| **tail** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getExecutionOutput

> getExecutionOutput(executionId, limit, datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetExecutionOutputRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    executionId: executionId_example,
    // number (optional)
    limit: 56,
    // number (optional)
    datasetId: 789,
  } satisfies GetExecutionOutputRequest;

  try {
    const data = await api.getExecutionOutput(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **executionId** | `string` |  | [Defaults to `undefined`] |
| **limit** | `number` |  | [Optional] [Defaults to `undefined`] |
| **datasetId** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getExecutionStatus

> getExecutionStatus(executionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetExecutionStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    executionId: executionId_example,
  } satisfies GetExecutionStatusRequest;

  try {
    const data = await api.getExecutionStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **executionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getExecutionStatus1

> getExecutionStatus1(projectId, jobId, executionId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetExecutionStatus1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    executionId: executionId_example,
  } satisfies GetExecutionStatus1Request;

  try {
    const data = await api.getExecutionStatus1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **executionId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getHealth

> getHealth()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetHealthRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getHealth();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getHtml

> getHtml(protocol, url)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetHtmlRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    protocol: protocol_example,
    // string
    url: url_example,
  } satisfies GetHtmlRequest;

  try {
    const data = await api.getHtml(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **protocol** | `string` |  | [Defaults to `undefined`] |
| **url** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/html`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getImagesSimplified

> getImagesSimplified(country, organizationCode, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetImagesSimplifiedRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
    // string (optional)
    organizationCode: organizationCode_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies GetImagesSimplifiedRequest;

  try {
    const data = await api.getImagesSimplified(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |
| **organizationCode** | `string` |  | [Optional] [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getInfo

> getInfo()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetInfoRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getInfo();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getInfo1

> getInfo1()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetInfo1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getInfo1();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getInstallationById

> getInstallationById(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetInstallationByIdRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies GetInstallationByIdRequest;

  try {
    const data = await api.getInstallationById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getJob

> getJob(projectId, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
  } satisfies GetJobRequest;

  try {
    const data = await api.getJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getJobLogs

> getJobLogs(projectId, jobId, taskId, podType, executorIndex, podName, tail)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetJobLogsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // number (optional)
    taskId: 789,
    // string (optional)
    podType: podType_example,
    // number (optional)
    executorIndex: 56,
    // string (optional)
    podName: podName_example,
    // number (optional)
    tail: 56,
  } satisfies GetJobLogsRequest;

  try {
    const data = await api.getJobLogs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **podType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **executorIndex** | `number` |  | [Optional] [Defaults to `undefined`] |
| **podName** | `string` |  | [Optional] [Defaults to `undefined`] |
| **tail** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getJobMetrics

> getJobMetrics(projectId, jobId, startTime, endTime)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetJobMetricsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string (optional)
    startTime: startTime_example,
    // string (optional)
    endTime: endTime_example,
  } satisfies GetJobMetricsRequest;

  try {
    const data = await api.getJobMetrics(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **startTime** | `string` |  | [Optional] [Defaults to `undefined`] |
| **endTime** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOrganization

> getOrganization(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    id: id_example,
  } satisfies GetOrganizationRequest;

  try {
    const data = await api.getOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOrganizationPlugins

> getOrganizationPlugins(organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetOrganizationPluginsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
  } satisfies GetOrganizationPluginsRequest;

  try {
    const data = await api.getOrganizationPlugins(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOrganizationUsers

> getOrganizationUsers(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetOrganizationUsersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    id: id_example,
  } satisfies GetOrganizationUsersRequest;

  try {
    const data = await api.getOrganizationUsers(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPartnersByType

> getPartnersByType(type)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPartnersByTypeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    type: type_example,
  } satisfies GetPartnersByTypeRequest;

  try {
    const data = await api.getPartnersByType(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **type** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPluginInfo

> getPluginInfo()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPluginInfoRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getPluginInfo();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPluginInfo1

> getPluginInfo1()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPluginInfo1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getPluginInfo1();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPluginInfo2

> getPluginInfo2()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPluginInfo2Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getPluginInfo2();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPluginOrganizations

> getPluginOrganizations(pluginInstallationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPluginOrganizationsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    pluginInstallationId: 789,
  } satisfies GetPluginOrganizationsRequest;

  try {
    const data = await api.getPluginOrganizations(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginInstallationId** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPluginUsage

> getPluginUsage(pluginId, from, to, organizationId, groupBy)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetPluginUsageRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pluginId: pluginId_example,
    // string (optional)
    from: from_example,
    // string (optional)
    to: to_example,
    // string (optional)
    organizationId: organizationId_example,
    // string (optional)
    groupBy: groupBy_example,
  } satisfies GetPluginUsageRequest;

  try {
    const data = await api.getPluginUsage(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Defaults to `undefined`] |
| **from** | `string` |  | [Optional] [Defaults to `undefined`] |
| **to** | `string` |  | [Optional] [Defaults to `undefined`] |
| **organizationId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **groupBy** | `string` |  | [Optional] [Defaults to `&#39;stage&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProfile

> getProfile(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProfileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 56,
  } satisfies GetProfileRequest;

  try {
    const data = await api.getProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProject

> getProject(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies GetProjectRequest;

  try {
    const data = await api.getProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProjectFromName

> getProjectFromName(projectName)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProjectFromNameRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectName: projectName_example,
  } satisfies GetProjectFromNameRequest;

  try {
    const data = await api.getProjectFromName(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectName** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProjectJobs

> getProjectJobs(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProjectJobsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies GetProjectJobsRequest;

  try {
    const data = await api.getProjectJobs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProjectMetrics

> getProjectMetrics(projectId, startTime, endTime)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProjectMetricsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string (optional)
    startTime: startTime_example,
    // string (optional)
    endTime: endTime_example,
  } satisfies GetProjectMetricsRequest;

  try {
    const data = await api.getProjectMetrics(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **startTime** | `string` |  | [Optional] [Defaults to `undefined`] |
| **endTime** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getProjectSchedule

> getProjectSchedule(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetProjectScheduleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies GetProjectScheduleRequest;

  try {
    const data = await api.getProjectSchedule(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStage

> getStage(name)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetStageRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    name: name_example,
  } satisfies GetStageRequest;

  try {
    const data = await api.getStage(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **name** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStatus

> getStatus(country)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
  } satisfies GetStatusRequest;

  try {
    const data = await api.getStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSupportedExtensionTypes

> getSupportedExtensionTypes()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetSupportedExtensionTypesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getSupportedExtensionTypes();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSupportedModels

> getSupportedModels(provider)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetSupportedModelsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
  } satisfies GetSupportedModelsRequest;

  try {
    const data = await api.getSupportedModels(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSupportedProviders

> getSupportedProviders()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetSupportedProvidersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getSupportedProviders();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSystemLogs

> getSystemLogs(service, level, tail, startTime, endTime)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetSystemLogsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    service: service_example,
    // string (optional)
    level: level_example,
    // number (optional)
    tail: 56,
    // number (optional)
    startTime: 789,
    // number (optional)
    endTime: 789,
  } satisfies GetSystemLogsRequest;

  try {
    const data = await api.getSystemLogs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **service** | `string` |  | [Optional] [Defaults to `undefined`] |
| **level** | `string` |  | [Optional] [Defaults to `undefined`] |
| **tail** | `number` |  | [Optional] [Defaults to `undefined`] |
| **startTime** | `number` |  | [Optional] [Defaults to `undefined`] |
| **endTime** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTableColumns

> getTableColumns(catalog, schema, table)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTableColumnsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    catalog: catalog_example,
    // string (optional)
    schema: schema_example,
    // string (optional)
    table: table_example,
  } satisfies GetTableColumnsRequest;

  try {
    const data = await api.getTableColumns(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **catalog** | `string` |  | [Optional] [Defaults to `&#39;minio&#39;`] |
| **schema** | `string` |  | [Optional] [Defaults to `&#39;default&#39;`] |
| **table** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTask

> getTask(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies GetTaskRequest;

  try {
    const data = await api.getTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTaskByOutputDataset

> getTaskByOutputDataset(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTaskByOutputDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies GetTaskByOutputDatasetRequest;

  try {
    const data = await api.getTaskByOutputDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTaskMetrics

> getTaskMetrics(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTaskMetricsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies GetTaskMetricsRequest;

  try {
    const data = await api.getTaskMetrics(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTaskStatus

> getTaskStatus(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTaskStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies GetTaskStatusRequest;

  try {
    const data = await api.getTaskStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTrainingLogs

> getTrainingLogs(provider, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTrainingLogsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // string
    jobId: jobId_example,
  } satisfies GetTrainingLogsRequest;

  try {
    const data = await api.getTrainingLogs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTrainingStatus

> getTrainingStatus(provider, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetTrainingStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // string
    jobId: jobId_example,
  } satisfies GetTrainingStatusRequest;

  try {
    const data = await api.getTrainingStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUiDefinitions

> getUiDefinitions(organizationId, buildType)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetUiDefinitionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    organizationId: organizationId_example,
    // string (optional)
    buildType: buildType_example,
  } satisfies GetUiDefinitionsRequest;

  try {
    const data = await api.getUiDefinitions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **buildType** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUploadFileUrl

> getUploadFileUrl(projectId, botId, attachmentName)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetUploadFileUrlRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    botId: botId_example,
    // string
    attachmentName: attachmentName_example,
  } satisfies GetUploadFileUrlRequest;

  try {
    const data = await api.getUploadFileUrl(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **botId** | `string` |  | [Defaults to `undefined`] |
| **attachmentName** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUrlDownload

> getUrlDownload()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetUrlDownloadRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getUrlDownload();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUrlUpload

> getUrlUpload()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetUrlUploadRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getUrlUpload();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUserInvites

> getUserInvites()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetUserInvitesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.getUserInvites();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVersionByBuildTypeAndBuildNumber

> getVersionByBuildTypeAndBuildNumber(buildType, buildNumber)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetVersionByBuildTypeAndBuildNumberRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    buildType: buildType_example,
    // number
    buildNumber: 56,
  } satisfies GetVersionByBuildTypeAndBuildNumberRequest;

  try {
    const data = await api.getVersionByBuildTypeAndBuildNumber(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **buildType** | `string` |  | [Defaults to `undefined`] |
| **buildNumber** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVersionById

> getVersionById(id)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetVersionByIdRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
  } satisfies GetVersionByIdRequest;

  try {
    const data = await api.getVersionById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVersionset

> getVersionset(versionsetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetVersionsetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    versionsetId: versionsetId_example,
  } satisfies GetVersionsetRequest;

  try {
    const data = await api.getVersionset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **versionsetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVersionsetFromVersion

> getVersionsetFromVersion(datasetId, version, timePeriod)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetVersionsetFromVersionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
    // string
    version: version_example,
    // TimePeriod (optional)
    timePeriod: ...,
  } satisfies GetVersionsetFromVersionRequest;

  try {
    const data = await api.getVersionsetFromVersion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |
| **version** | `string` |  | [Defaults to `undefined`] |
| **timePeriod** | [TimePeriod](TimePeriod.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVersionsetFromVersionBase

> getVersionsetFromVersionBase(datasetId, version)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { GetVersionsetFromVersionBaseRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
    // string
    version: version_example,
  } satisfies GetVersionsetFromVersionBaseRequest;

  try {
    const data = await api.getVersionsetFromVersionBase(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |
| **version** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## healthCheck

> healthCheck()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { HealthCheckRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.healthCheck();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## healthCheck1

> healthCheck1()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { HealthCheck1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.healthCheck1();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## indexDataset

> indexDataset(datasetId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { IndexDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
  } satisfies IndexDatasetRequest;

  try {
    const data = await api.indexDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## infer

> infer(inferRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { InferOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // InferRequest (optional)
    inferRequest: ...,
  } satisfies InferOperationRequest;

  try {
    const data = await api.infer(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **inferRequest** | [InferRequest](InferRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## insert

> insert(table, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { InsertRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    table: table_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies InsertRequest;

  try {
    const data = await api.insert(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **table** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## installBundle

> installBundle(buildType, bundle, buildType2, force)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { InstallBundleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    buildType: buildType_example,
    // FormDataContentDisposition (optional)
    bundle: ...,
    // string (optional)
    buildType2: buildType_example,
    // boolean (optional)
    force: true,
  } satisfies InstallBundleRequest;

  try {
    const data = await api.installBundle(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **buildType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **bundle** | [FormDataContentDisposition](FormDataContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |
| **buildType2** | `string` |  | [Optional] [Defaults to `undefined`] |
| **force** | `boolean` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## jobCompletionWebhook

> jobCompletionWebhook(projectId, jobId, jobCompletionWebhookRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { JobCompletionWebhookOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // JobCompletionWebhookRequest (optional)
    jobCompletionWebhookRequest: ...,
  } satisfies JobCompletionWebhookOperationRequest;

  try {
    const data = await api.jobCompletionWebhook(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **jobCompletionWebhookRequest** | [JobCompletionWebhookRequest](JobCompletionWebhookRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAdapters

> listAdapters()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListAdaptersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listAdapters();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listApiKeys

> listApiKeys(organization, organizationCode)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListApiKeysRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    organization: organization_example,
    // string (optional)
    organizationCode: organizationCode_example,
  } satisfies ListApiKeysRequest;

  try {
    const data = await api.listApiKeys(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organization** | `string` |  | [Optional] [Defaults to `undefined`] |
| **organizationCode** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAvailable

> listAvailable()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListAvailableRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listAvailable();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listBundles

> listBundles(status)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListBundlesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    status: status_example,
  } satisfies ListBundlesRequest;

  try {
    const data = await api.listBundles(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **status** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCharges

> listCharges(period)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListChargesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
  } satisfies ListChargesRequest;

  try {
    const data = await api.listCharges(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCliPlugins

> listCliPlugins()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListCliPluginsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listCliPlugins();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCronJobs

> listCronJobs(namespace)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListCronJobsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    namespace: namespace_example,
  } satisfies ListCronJobsRequest;

  try {
    const data = await api.listCronJobs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **namespace** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listDemos

> listDemos()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListDemosRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listDemos();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listExecutions

> listExecutions(limit, organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListExecutionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number (optional)
    limit: 56,
    // string (optional)
    organizationId: organizationId_example,
  } satisfies ListExecutionsRequest;

  try {
    const data = await api.listExecutions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **organizationId** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listMyAdapters

> listMyAdapters()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListMyAdaptersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listMyAdapters();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listPayouts

> listPayouts(period)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListPayoutsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
  } satisfies ListPayoutsRequest;

  try {
    const data = await api.listPayouts(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listPlugins

> listPlugins(buildType)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListPluginsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    buildType: buildType_example,
  } satisfies ListPluginsRequest;

  try {
    const data = await api.listPlugins(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **buildType** | `string` |  | [Optional] [Defaults to `&#39;development&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listProfiles

> listProfiles(enabledOnly, organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListProfilesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // boolean (optional)
    enabledOnly: true,
    // string (optional)
    organizationId: organizationId_example,
  } satisfies ListProfilesRequest;

  try {
    const data = await api.listProfiles(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **enabledOnly** | `boolean` |  | [Optional] [Defaults to `false`] |
| **organizationId** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listProviders

> listProviders()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListProvidersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.listProviders();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listRevenueShare

> listRevenueShare(period)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListRevenueShareRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
  } satisfies ListRevenueShareRequest;

  try {
    const data = await api.listRevenueShare(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStages

> listStages(pluginId, stageName, pluginType, scope)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListStagesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    pluginId: pluginId_example,
    // string (optional)
    stageName: stageName_example,
    // string (optional)
    pluginType: pluginType_example,
    // string (optional)
    scope: scope_example,
  } satisfies ListStagesRequest;

  try {
    const data = await api.listStages(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **stageName** | `string` |  | [Optional] [Defaults to `undefined`] |
| **pluginType** | `string` |  | [Optional] [Defaults to `undefined`] |
| **scope** | `string` |  | [Optional] [Defaults to `&#39;org&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStages1

> listStages1(category, type, search)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListStages1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    category: category_example,
    // string (optional)
    type: type_example,
    // string (optional)
    search: search_example,
  } satisfies ListStages1Request;

  try {
    const data = await api.listStages1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **category** | `string` |  | [Optional] [Defaults to `undefined`] |
| **type** | `string` |  | [Optional] [Defaults to `undefined`] |
| **search** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listTables

> listTables(catalog, schema)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ListTablesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    catalog: catalog_example,
    // string (optional)
    schema: schema_example,
  } satisfies ListTablesRequest;

  try {
    const data = await api.listTables(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **catalog** | `string` |  | [Optional] [Defaults to `&#39;minio&#39;`] |
| **schema** | `string` |  | [Optional] [Defaults to `&#39;default&#39;`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## markFailed

> markFailed(invoiceId, reason)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { MarkFailedRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    invoiceId: invoiceId_example,
    // string (optional)
    reason: reason_example,
  } satisfies MarkFailedRequest;

  try {
    const data = await api.markFailed(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **invoiceId** | `string` |  | [Defaults to `undefined`] |
| **reason** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## markPaid

> markPaid(invoiceId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { MarkPaidRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    invoiceId: invoiceId_example,
  } satisfies MarkPaidRequest;

  try {
    const data = await api.markPaid(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **invoiceId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## markZombieTasks

> markZombieTasks(timeoutHours)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { MarkZombieTasksRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number (optional)
    timeoutHours: 789,
  } satisfies MarkZombieTasksRequest;

  try {
    const data = await api.markZombieTasks(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **timeoutHours** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## probeAdapter

> probeAdapter(providerKey)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ProbeAdapterRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    providerKey: providerKey_example,
  } satisfies ProbeAdapterRequest;

  try {
    const data = await api.probeAdapter(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **providerKey** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## processYamlExtensions

> processYamlExtensions(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ProcessYamlExtensionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ProcessYamlExtensionsRequest;

  try {
    const data = await api.processYamlExtensions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## publishModel

> publishModel(modelPublishRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { PublishModelRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // ModelPublishRequest (optional)
    modelPublishRequest: ...,
  } satisfies PublishModelRequest;

  try {
    const data = await api.publishModel(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **modelPublishRequest** | [ModelPublishRequest](ModelPublishRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## queryDatasetByTask

> queryDatasetByTask(taskId, prestoQueryRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { QueryDatasetByTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    taskId: taskId_example,
    // PrestoQueryRequest (optional)
    prestoQueryRequest: ...,
  } satisfies QueryDatasetByTaskRequest;

  try {
    const data = await api.queryDatasetByTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **taskId** | `string` |  | [Defaults to `undefined`] |
| **prestoQueryRequest** | [PrestoQueryRequest](PrestoQueryRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## queryImages

> queryImages(country, organizationCode, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { QueryImagesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
    // string (optional)
    organizationCode: organizationCode_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies QueryImagesRequest;

  try {
    const data = await api.queryImages(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |
| **organizationCode** | `string` |  | [Optional] [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## refreshOrganizationsBillingStatus

> refreshOrganizationsBillingStatus()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RefreshOrganizationsBillingStatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.refreshOrganizationsBillingStatus();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## refund

> refund(id, amountCents, reason)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RefundRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
    // number (optional)
    amountCents: 789,
    // string (optional)
    reason: reason_example,
  } satisfies RefundRequest;

  try {
    const data = await api.refund(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **amountCents** | `number` |  | [Optional] [Defaults to `undefined`] |
| **reason** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## registerPlugin

> registerPlugin(pluginInstallation)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RegisterPluginRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // PluginInstallation (optional)
    pluginInstallation: ...,
  } satisfies RegisterPluginRequest;

  try {
    const data = await api.registerPlugin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pluginInstallation** | [PluginInstallation](PluginInstallation.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## registerPythonExtension

> registerPythonExtension(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RegisterPythonExtensionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies RegisterPythonExtensionRequest;

  try {
    const data = await api.registerPythonExtension(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rejectBundle

> rejectBundle(id, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RejectBundleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies RejectBundleRequest;

  try {
    const data = await api.rejectBundle(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reloadPipelines

> reloadPipelines()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ReloadPipelinesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.reloadPipelines();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reloadPlugins

> reloadPlugins()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ReloadPluginsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.reloadPlugins();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## removeJobFromProject

> removeJobFromProject(projectId, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RemoveJobFromProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
  } satisfies RemoveJobFromProjectRequest;

  try {
    const data = await api.removeJobFromProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reportHealth

> reportHealth(providerKey, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ReportHealthRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    providerKey: providerKey_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ReportHealthRequest;

  try {
    const data = await api.reportHealth(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **providerKey** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rescheduleEvents

> rescheduleEvents(rescheduleEventsRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RescheduleEventsOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // RescheduleEventsRequest (optional)
    rescheduleEventsRequest: ...,
  } satisfies RescheduleEventsOperationRequest;

  try {
    const data = await api.rescheduleEvents(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rescheduleEventsRequest** | [RescheduleEventsRequest](RescheduleEventsRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rollup

> rollup(day)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RollupRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    day: day_example,
  } satisfies RollupRequest;

  try {
    const data = await api.rollup(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **day** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runCharges

> runCharges(period, dryRun)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunChargesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
    // boolean (optional)
    dryRun: true,
  } satisfies RunChargesRequest;

  try {
    const data = await api.runCharges(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |
| **dryRun** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runHealthCheck

> runHealthCheck()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunHealthCheckRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.runHealthCheck();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runOrchestrationCharges

> runOrchestrationCharges(period, dryRun)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunOrchestrationChargesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
    // boolean (optional)
    dryRun: true,
  } satisfies RunOrchestrationChargesRequest;

  try {
    const data = await api.runOrchestrationCharges(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |
| **dryRun** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runPayouts

> runPayouts(period, dryRun)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunPayoutsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
    // boolean (optional)
    dryRun: true,
  } satisfies RunPayoutsRequest;

  try {
    const data = await api.runPayouts(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |
| **dryRun** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runProviderEndpointCharges

> runProviderEndpointCharges(period, dryRun)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunProviderEndpointChargesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
    // boolean (optional)
    dryRun: true,
  } satisfies RunProviderEndpointChargesRequest;

  try {
    const data = await api.runProviderEndpointCharges(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |
| **dryRun** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runRevenueShare

> runRevenueShare(period, dryRun)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { RunRevenueShareRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    period: period_example,
    // boolean (optional)
    dryRun: true,
  } satisfies RunRevenueShareRequest;

  try {
    const data = await api.runRevenueShare(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **period** | `string` |  | [Optional] [Defaults to `undefined`] |
| **dryRun** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## saveGeneratedPipeline

> saveGeneratedPipeline(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { SaveGeneratedPipelineRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies SaveGeneratedPipelineRequest;

  try {
    const data = await api.saveGeneratedPipeline(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## scheduleJob

> scheduleJob(country, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ScheduleJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ScheduleJobRequest;

  try {
    const data = await api.scheduleJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## serveDemoApp

> serveDemoApp()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ServeDemoAppRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.serveDemoApp();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## serveStaticFile

> serveStaticFile(filename)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ServeStaticFileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    filename: filename_example,
  } satisfies ServeStaticFileRequest;

  try {
    const data = await api.serveStaticFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **filename** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setProjectSchedule

> setProjectSchedule(projectId, projectScheduleRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { SetProjectScheduleRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // ProjectScheduleRequest (optional)
    projectScheduleRequest: ...,
  } satisfies SetProjectScheduleRequest;

  try {
    const data = await api.setProjectSchedule(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **projectScheduleRequest** | [ProjectScheduleRequest](ProjectScheduleRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## start

> start(startRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // StartRequest (optional)
    startRequest: ...,
  } satisfies StartOperationRequest;

  try {
    const data = await api.start(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **startRequest** | [StartRequest](StartRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startExportAll

> startExportAll()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartExportAllRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.startExportAll();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startExportOrganization

> startExportOrganization(organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartExportOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
  } satisfies StartExportOrganizationRequest;

  try {
    const data = await api.startExportOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startExportOrganizationWithOptions

> startExportOrganizationWithOptions(organizationId, exportOptionsDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartExportOrganizationWithOptionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
    // ExportOptionsDto (optional)
    exportOptionsDto: ...,
  } satisfies StartExportOrganizationWithOptionsRequest;

  try {
    const data = await api.startExportOrganizationWithOptions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |
| **exportOptionsDto** | [ExportOptionsDto](ExportOptionsDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startExportProject

> startExportProject(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartExportProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies StartExportProjectRequest;

  try {
    const data = await api.startExportProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportAll

> startImportAll()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportAllRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.startImportAll();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportAllWithOptions

> startImportAllWithOptions(importOptionsDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportAllWithOptionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // ImportOptionsDto (optional)
    importOptionsDto: ...,
  } satisfies StartImportAllWithOptionsRequest;

  try {
    const data = await api.startImportAllWithOptions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **importOptionsDto** | [ImportOptionsDto](ImportOptionsDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportOrganization

> startImportOrganization(organizationId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
  } satisfies StartImportOrganizationRequest;

  try {
    const data = await api.startImportOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportOrganizationWithOptions

> startImportOrganizationWithOptions(organizationId, filename, importOptionsDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportOrganizationWithOptionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    organizationId: organizationId_example,
    // string (optional)
    filename: filename_example,
    // ImportOptionsDto (optional)
    importOptionsDto: ...,
  } satisfies StartImportOrganizationWithOptionsRequest;

  try {
    const data = await api.startImportOrganizationWithOptions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | `string` |  | [Defaults to `undefined`] |
| **filename** | `string` |  | [Optional] [Defaults to `undefined`] |
| **importOptionsDto** | [ImportOptionsDto](ImportOptionsDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportProject

> startImportProject(projectId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
  } satisfies StartImportProjectRequest;

  try {
    const data = await api.startImportProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startImportProjectWithOptions

> startImportProjectWithOptions(projectId, filename, importOptionsDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartImportProjectWithOptionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string (optional)
    filename: filename_example,
    // ImportOptionsDto (optional)
    importOptionsDto: ...,
  } satisfies StartImportProjectWithOptionsRequest;

  try {
    const data = await api.startImportProjectWithOptions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **filename** | `string` |  | [Optional] [Defaults to `undefined`] |
| **importOptionsDto** | [ImportOptionsDto](ImportOptionsDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startTask

> startTask(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies StartTaskRequest;

  try {
    const data = await api.startTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startTraining

> startTraining(provider, trainingRequestBean)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StartTrainingRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // TrainingRequestBean (optional)
    trainingRequestBean: ...,
  } satisfies StartTrainingRequest;

  try {
    const data = await api.startTraining(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **trainingRequestBean** | [TrainingRequestBean](TrainingRequestBean.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## status

> status(eid)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StatusRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    eid: eid_example,
  } satisfies StatusRequest;

  try {
    const data = await api.status(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **eid** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## stopJob

> stopJob(projectId, jobId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StopJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
  } satisfies StopJobRequest;

  try {
    const data = await api.stopJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## stopTask

> stopTask(projectId, jobId, taskId)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { StopTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
  } satisfies StopTaskRequest;

  try {
    const data = await api.stopTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## suggestStages

> suggestStages(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { SuggestStagesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies SuggestStagesRequest;

  try {
    const data = await api.suggestStages(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## test

> test()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { TestRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.test();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## test1

> test1()



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { Test1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  try {
    const data = await api.test1();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## testCloudCredential

> testCloudCredential(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { TestCloudCredentialRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies TestCloudCredentialRequest;

  try {
    const data = await api.testCloudCredential(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## update

> update(table, id, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    table: table_example,
    // string
    id: id_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdateRequest;

  try {
    const data = await api.update(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **table** | `string` |  | [Defaults to `undefined`] |
| **id** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAdapter

> updateAdapter(providerKey, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateAdapterRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    providerKey: providerKey_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdateAdapterRequest;

  try {
    const data = await api.updateAdapter(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **providerKey** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAgent

> updateAgent(categoryId, agentId, agentDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateAgentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
    // string
    agentId: agentId_example,
    // AgentDto (optional)
    agentDto: ...,
  } satisfies UpdateAgentRequest;

  try {
    const data = await api.updateAgent(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |
| **agentId** | `string` |  | [Defaults to `undefined`] |
| **agentDto** | [AgentDto](AgentDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAgentPythonExtensions

> updateAgentPythonExtensions(agentId, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateAgentPythonExtensionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    agentId: agentId_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdateAgentPythonExtensionsRequest;

  try {
    const data = await api.updateAgentPythonExtensions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **agentId** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateBillingPlan

> updateBillingPlan(id, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateBillingPlanRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 56,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdateBillingPlanRequest;

  try {
    const data = await api.updateBillingPlan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCategory

> updateCategory(categoryId, jobCategoryDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateCategoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    categoryId: categoryId_example,
    // JobCategoryDto (optional)
    jobCategoryDto: ...,
  } satisfies UpdateCategoryRequest;

  try {
    const data = await api.updateCategory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **categoryId** | `string` |  | [Defaults to `undefined`] |
| **jobCategoryDto** | [JobCategoryDto](JobCategoryDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCloudCredential

> updateCloudCredential(credentialId, cloudCredential)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateCloudCredentialRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    credentialId: credentialId_example,
    // CloudCredential (optional)
    cloudCredential: ...,
  } satisfies UpdateCloudCredentialRequest;

  try {
    const data = await api.updateCloudCredential(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **credentialId** | `string` |  | [Defaults to `undefined`] |
| **cloudCredential** | [CloudCredential](CloudCredential.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateDataset

> updateDataset(datasetId, datasetDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    datasetId: datasetId_example,
    // DatasetDto (optional)
    datasetDto: ...,
  } satisfies UpdateDatasetRequest;

  try {
    const data = await api.updateDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetId** | `string` |  | [Defaults to `undefined`] |
| **datasetDto** | [DatasetDto](DatasetDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateInstallation

> updateInstallation(id, pluginInstallation)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateInstallationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
    // PluginInstallation (optional)
    pluginInstallation: ...,
  } satisfies UpdateInstallationRequest;

  try {
    const data = await api.updateInstallation(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **pluginInstallation** | [PluginInstallation](PluginInstallation.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateJob

> updateJob(projectId, jobId, jobDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateJobRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // JobDto (optional)
    jobDto: ...,
  } satisfies UpdateJobRequest;

  try {
    const data = await api.updateJob(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **jobDto** | [JobDto](JobDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateOrganization

> updateOrganization(id, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateOrganizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    id: id_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdateOrganizationRequest;

  try {
    const data = await api.updateOrganization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateProfile

> updateProfile(id, agenticProfile)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateProfileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 56,
    // AgenticProfile (optional)
    agenticProfile: ...,
  } satisfies UpdateProfileRequest;

  try {
    const data = await api.updateProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **agenticProfile** | [AgenticProfile](AgenticProfile.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateProject

> updateProject(projectId, jobProjectDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateProjectRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // JobProjectDto (optional)
    jobProjectDto: ...,
  } satisfies UpdateProjectRequest;

  try {
    const data = await api.updateProject(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobProjectDto** | [JobProjectDto](JobProjectDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updatePythonExtension

> updatePythonExtension(extensionId, requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdatePythonExtensionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    extensionId: extensionId_example,
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies UpdatePythonExtensionRequest;

  try {
    const data = await api.updatePythonExtension(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extensionId** | `string` |  | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateTask

> updateTask(projectId, jobId, taskId, taskDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateTaskRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    projectId: projectId_example,
    // string
    jobId: jobId_example,
    // string
    taskId: taskId_example,
    // TaskDto (optional)
    taskDto: ...,
  } satisfies UpdateTaskRequest;

  try {
    const data = await api.updateTask(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `string` |  | [Defaults to `undefined`] |
| **jobId** | `string` |  | [Defaults to `undefined`] |
| **taskId** | `string` |  | [Defaults to `undefined`] |
| **taskDto** | [TaskDto](TaskDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateVersion

> updateVersion(id, etlLibraryVersionApiDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UpdateVersionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // number
    id: 789,
    // EtlLibraryVersionApiDto (optional)
    etlLibraryVersionApiDto: ...,
  } satisfies UpdateVersionRequest;

  try {
    const data = await api.updateVersion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `number` |  | [Defaults to `undefined`] |
| **etlLibraryVersionApiDto** | [EtlLibraryVersionApiDto](EtlLibraryVersionApiDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadCsv

> uploadCsv(country, organizationCode, contentDisposition, entity, headers, mediaType, messageBodyWorkers, parent, providers, bodyParts, fields, parameterizedHeaders)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadCsvRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    country: country_example,
    // string (optional)
    organizationCode: organizationCode_example,
    // ContentDisposition (optional)
    contentDisposition: ...,
    // object (optional)
    entity: Object,
    // { [key: string]: Array<string>; } (optional)
    headers: ...,
    // BodyPartMediaType (optional)
    mediaType: ...,
    // object (optional)
    messageBodyWorkers: Object,
    // MultiPart (optional)
    parent: ...,
    // object (optional)
    providers: Object,
    // Array<BodyPart> (optional)
    bodyParts: ...,
    // { [key: string]: Array<FormDataBodyPart>; } (optional)
    fields: ...,
    // { [key: string]: Array<ParameterizedHeader>; } (optional)
    parameterizedHeaders: ...,
  } satisfies UploadCsvRequest;

  try {
    const data = await api.uploadCsv(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **country** | `string` |  | [Defaults to `undefined`] |
| **organizationCode** | `string` |  | [Optional] [Defaults to `undefined`] |
| **contentDisposition** | [ContentDisposition](ContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |
| **entity** | `object` |  | [Optional] [Defaults to `undefined`] |
| **headers** | `{ [key: string]: Array<string>; }` |  | [Optional] |
| **mediaType** | [BodyPartMediaType](BodyPartMediaType.md) |  | [Optional] [Defaults to `undefined`] |
| **messageBodyWorkers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **parent** | [MultiPart](MultiPart.md) |  | [Optional] [Defaults to `undefined`] |
| **providers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **bodyParts** | `Array<BodyPart>` |  | [Optional] |
| **fields** | `{ [key: string]: Array<FormDataBodyPart>; }` |  | [Optional] |
| **parameterizedHeaders** | `{ [key: string]: Array<ParameterizedHeader>; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadDataset

> uploadDataset(pipelineName, contentDisposition, entity, headers, mediaType, messageBodyWorkers, parent, providers, bodyParts, fields, parameterizedHeaders)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadDatasetRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    pipelineName: pipelineName_example,
    // ContentDisposition (optional)
    contentDisposition: ...,
    // object (optional)
    entity: Object,
    // { [key: string]: Array<string>; } (optional)
    headers: ...,
    // BodyPartMediaType (optional)
    mediaType: ...,
    // object (optional)
    messageBodyWorkers: Object,
    // MultiPart (optional)
    parent: ...,
    // object (optional)
    providers: Object,
    // Array<BodyPart> (optional)
    bodyParts: ...,
    // { [key: string]: Array<FormDataBodyPart>; } (optional)
    fields: ...,
    // { [key: string]: Array<ParameterizedHeader>; } (optional)
    parameterizedHeaders: ...,
  } satisfies UploadDatasetRequest;

  try {
    const data = await api.uploadDataset(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pipelineName** | `string` |  | [Defaults to `undefined`] |
| **contentDisposition** | [ContentDisposition](ContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |
| **entity** | `object` |  | [Optional] [Defaults to `undefined`] |
| **headers** | `{ [key: string]: Array<string>; }` |  | [Optional] |
| **mediaType** | [BodyPartMediaType](BodyPartMediaType.md) |  | [Optional] [Defaults to `undefined`] |
| **messageBodyWorkers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **parent** | [MultiPart](MultiPart.md) |  | [Optional] [Defaults to `undefined`] |
| **providers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **bodyParts** | `Array<BodyPart>` |  | [Optional] |
| **fields** | `{ [key: string]: Array<FormDataBodyPart>; }` |  | [Optional] |
| **parameterizedHeaders** | `{ [key: string]: Array<ParameterizedHeader>; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadDataset1

> uploadDataset1(provider, datasetUploadRequest)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadDataset1Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string
    provider: provider_example,
    // DatasetUploadRequest (optional)
    datasetUploadRequest: ...,
  } satisfies UploadDataset1Request;

  try {
    const data = await api.uploadDataset1(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` |  | [Defaults to `undefined`] |
| **datasetUploadRequest** | [DatasetUploadRequest](DatasetUploadRequest.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadDataset2

> uploadDataset2(datasetUploadApiDto)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadDataset2Request } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // DatasetUploadApiDto (optional)
    datasetUploadApiDto: ...,
  } satisfies UploadDataset2Request;

  try {
    const data = await api.uploadDataset2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **datasetUploadApiDto** | [DatasetUploadApiDto](DatasetUploadApiDto.md) |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadDatasetFile

> uploadDatasetFile(contentDisposition, entity, headers, mediaType, messageBodyWorkers, parent, providers, bodyParts, fields, parameterizedHeaders)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadDatasetFileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // ContentDisposition (optional)
    contentDisposition: ...,
    // object (optional)
    entity: Object,
    // { [key: string]: Array<string>; } (optional)
    headers: ...,
    // BodyPartMediaType (optional)
    mediaType: ...,
    // object (optional)
    messageBodyWorkers: Object,
    // MultiPart (optional)
    parent: ...,
    // object (optional)
    providers: Object,
    // Array<BodyPart> (optional)
    bodyParts: ...,
    // { [key: string]: Array<FormDataBodyPart>; } (optional)
    fields: ...,
    // { [key: string]: Array<ParameterizedHeader>; } (optional)
    parameterizedHeaders: ...,
  } satisfies UploadDatasetFileRequest;

  try {
    const data = await api.uploadDatasetFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **contentDisposition** | [ContentDisposition](ContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |
| **entity** | `object` |  | [Optional] [Defaults to `undefined`] |
| **headers** | `{ [key: string]: Array<string>; }` |  | [Optional] |
| **mediaType** | [BodyPartMediaType](BodyPartMediaType.md) |  | [Optional] [Defaults to `undefined`] |
| **messageBodyWorkers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **parent** | [MultiPart](MultiPart.md) |  | [Optional] [Defaults to `undefined`] |
| **providers** | `object` |  | [Optional] [Defaults to `undefined`] |
| **bodyParts** | `Array<BodyPart>` |  | [Optional] |
| **fields** | `{ [key: string]: Array<FormDataBodyPart>; }` |  | [Optional] |
| **parameterizedHeaders** | `{ [key: string]: Array<ParameterizedHeader>; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadFile

> uploadFile(file)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadFileRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // FormDataContentDisposition (optional)
    file: ...,
  } satisfies UploadFileRequest;

  try {
    const data = await api.uploadFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **file** | [FormDataContentDisposition](FormDataContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadPlugin

> uploadPlugin(file, pluginId, pluginType, buildType, buildNumber, organizationIds)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { UploadPluginRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // FormDataContentDisposition (optional)
    file: ...,
    // string (optional)
    pluginId: pluginId_example,
    // string (optional)
    pluginType: pluginType_example,
    // string (optional)
    buildType: buildType_example,
    // number (optional)
    buildNumber: 56,
    // string (optional)
    organizationIds: organizationIds_example,
  } satisfies UploadPluginRequest;

  try {
    const data = await api.uploadPlugin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **file** | [FormDataContentDisposition](FormDataContentDisposition.md) |  | [Optional] [Defaults to `undefined`] |
| **pluginId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **pluginType** | `string` |  | [Optional] [Defaults to `&#39;api&#39;`] |
| **buildType** | `string` |  | [Optional] [Defaults to `&#39;development&#39;`] |
| **buildNumber** | `number` |  | [Optional] [Defaults to `undefined`] |
| **organizationIds** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## validate

> validate(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ValidateRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ValidateRequest;

  try {
    const data = await api.validate(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## validatePythonExtension

> validatePythonExtension(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { ValidatePythonExtensionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies ValidatePythonExtensionRequest;

  try {
    const data = await api.validatePythonExtension(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardInferActions

> wizardInferActions(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardInferActionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardInferActionsRequest;

  try {
    const data = await api.wizardInferActions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardInferFields

> wizardInferFields(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardInferFieldsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardInferFieldsRequest;

  try {
    const data = await api.wizardInferFields(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardInferSegment

> wizardInferSegment(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardInferSegmentRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardInferSegmentRequest;

  try {
    const data = await api.wizardInferSegment(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardInferSelector

> wizardInferSelector(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardInferSelectorRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardInferSelectorRequest;

  try {
    const data = await api.wizardInferSelector(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardProxy

> wizardProxy(url, strategy)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardProxyRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // string (optional)
    url: url_example,
    // string (optional)
    strategy: strategy_example,
  } satisfies WizardProxyRequest;

  try {
    const data = await api.wizardProxy(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **url** | `string` |  | [Optional] [Defaults to `undefined`] |
| **strategy** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/html`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardSuggestFieldNames

> wizardSuggestFieldNames(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardSuggestFieldNamesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardSuggestFieldNamesRequest;

  try {
    const data = await api.wizardSuggestFieldNames(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## wizardValidate

> wizardValidate(requestBody)



### Example

```ts
import {
  Configuration,
  DefaultApi,
} from '';
import type { WizardValidateRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const api = new DefaultApi();

  const body = {
    // { [key: string]: object; } (optional)
    requestBody: Object,
  } satisfies WizardValidateRequest;

  try {
    const data = await api.wizardValidate(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **requestBody** | `{ [key: string]: object; }` |  | [Optional] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

