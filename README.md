# WebRobot SDK for TypeScript and Node.js

The official client for the [WebRobot](https://www.webrobot.eu) API.

## Install

```bash
npm install github:WebRobot-Ltd/webrobot-nodejs-sdk
```

Node.js 18 or later (it uses the built-in `fetch`).

## Your API key

Create it in the [WebRobot console](https://www.webrobot.eu), under **API keys**. It is written as `key_id:secret`.
Keep it out of your code: the examples read it from the `WEBROBOT_API_KEY` environment variable.

## First call

```typescript
import { Configuration, DefaultApi } from "@webrobot/sdk";

const api = new DefaultApi(new Configuration({ apiKey: process.env.WEBROBOT_API_KEY }));

const projects = await api.getAllProjects();
console.log(projects);
```

## Good to know

- Every operation of the [WebRobot API](https://docs.webrobot.eu) is a method of `DefaultApi`: projects, pipelines and
  jobs, datasets and SQL, agents, schedules, vertical apps, fine-tuning and model serving, credits.
- The client is generated from the [API description](https://api.webrobot.eu/api/openapi.json). Please don't edit it by
  hand: report a problem in [WebRobot-Ltd/sdks](https://github.com/WebRobot-Ltd/sdks/issues).
- Some operations start machines or model runs that you pay for. Their prices are in the console.

### Coming from 1.x

Version 2.0.0 follows the current API, which has about three times as many operations. The `datasets-legacy` operations
are gone, a few methods have a new name, and answers without a fixed shape are returned as plain JSON values.

## All operations


### API Endpoints

All URIs are relative to *https://api.webrobot.eu/api*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*DefaultApi* | [**_delete**](docs/DefaultApi.md#_delete) | **DELETE** /webrobot/api/blog/posts/{id} | 
*DefaultApi* | [**acceptInvite**](docs/DefaultApi.md#acceptinvite) | **POST** /webrobot/api/auth/user-invites/accept/{token} | 
*DefaultApi* | [**accessRequests**](docs/DefaultApi.md#accessrequests) | **GET** /webrobot/api/investor-relations/access-requests | 
*DefaultApi* | [**accoda**](docs/DefaultApi.md#accoda) | **POST** /webrobot/api/trading/backtests | 
*DefaultApi* | [**action**](docs/DefaultApi.md#action) | **POST** /webrobot/api/agentic/marketplace/listings/{id}/{action} | 
*DefaultApi* | [**addClass**](docs/DefaultApi.md#addclass) | **POST** /webrobot/api/cap-table/classes | 
*DefaultApi* | [**addEvent**](docs/DefaultApi.md#addevent) | **POST** /webrobot/api/cap-table/events | 
*DefaultApi* | [**addHolder**](docs/DefaultApi.md#addholder) | **POST** /webrobot/api/cap-table/holders | 
*DefaultApi* | [**addInvestor**](docs/DefaultApi.md#addinvestor) | **POST** /webrobot/api/investor-onboarding/investors | 
*DefaultApi* | [**addJobToProject**](docs/DefaultApi.md#addjobtoproject) | **POST** /webrobot/api/projects/id/{projectId}/jobs | 
*DefaultApi* | [**addMember**](docs/DefaultApi.md#addmember) | **POST** /webrobot/api/investor-relations/members | 
*DefaultApi* | [**addSocialMedia**](docs/DefaultApi.md#addsocialmedia) | **POST** /webrobot/api/social/media | 
*DefaultApi* | [**addThreadMembers**](docs/DefaultApi.md#addthreadmembers) | **POST** /webrobot/api/investor-relations/threads/{id}/members | 
*DefaultApi* | [**adminList**](docs/DefaultApi.md#adminlist) | **GET** /webrobot/api/vertical-catalog/admin | 
*DefaultApi* | [**agentProfileDraftDelete**](docs/DefaultApi.md#agentprofiledraftdelete) | **DELETE** /webrobot/api/agentic/profile-draft | 
*DefaultApi* | [**agentProfileDraftGet**](docs/DefaultApi.md#agentprofiledraftget) | **GET** /webrobot/api/agentic/profile-draft | 
*DefaultApi* | [**agentProfileDraftPut**](docs/DefaultApi.md#agentprofiledraftput) | **PUT** /webrobot/api/agentic/profile-draft | 
*DefaultApi* | [**analyze**](docs/DefaultApi.md#analyze) | **POST** /webrobot/api/sentiment/analyze | 
*DefaultApi* | [**answer**](docs/DefaultApi.md#answer) | **POST** /webrobot/api/hpc/sessions/{credentialId}/answer | 
*DefaultApi* | [**answerByChat**](docs/DefaultApi.md#answerbychat) | **POST** /webrobot/api/hitl/answer-by-chat | 
*DefaultApi* | [**answerForm**](docs/DefaultApi.md#answerform) | **GET** /webrobot/api/demo/hitl/{id}/answer | 
*DefaultApi* | [**appUserTrial**](docs/DefaultApi.md#appusertrial) | **GET** /webrobot/api/billing/byoc-trial/app-user | 
*DefaultApi* | [**appendAuditEvent**](docs/DefaultApi.md#appendauditevent) | **POST** /webrobot/api/billing/plans/audit-events | 
*DefaultApi* | [**apply**](docs/DefaultApi.md#apply) | **POST** /webrobot/api/manifest/apply | 
*DefaultApi* | [**applyMigrations**](docs/DefaultApi.md#applymigrations) | **POST** /webrobot/api/admin/bundles/{id}/apply-migrations | 
*DefaultApi* | [**applyVariables**](docs/DefaultApi.md#applyvariables) | **POST** /webrobot/api/demo/wizard/apply-variables | 
*DefaultApi* | [**applyVariables1**](docs/DefaultApi.md#applyvariables1) | **POST** /webrobot/api/tenant/wizard/apply-variables | 
*DefaultApi* | [**approve**](docs/DefaultApi.md#approve) | **POST** /webrobot/api/oauth/authorize/approve | 
*DefaultApi* | [**approveAccessRequest**](docs/DefaultApi.md#approveaccessrequest) | **POST** /webrobot/api/investor-relations/access-requests/{id}/approve | 
*DefaultApi* | [**approveBundle**](docs/DefaultApi.md#approvebundle) | **POST** /webrobot/api/admin/bundles/{id}/approve | 
*DefaultApi* | [**approveRefundRequest**](docs/DefaultApi.md#approverefundrequest) | **POST** /webrobot/api/refunds/{id}/approve | 
*DefaultApi* | [**approveSocialPost**](docs/DefaultApi.md#approvesocialpost) | **POST** /webrobot/api/social/posts/{id}/approve | 
*DefaultApi* | [**archive**](docs/DefaultApi.md#archive) | **POST** /webrobot/api/investor-relations/threads/{id}/archive | 
*DefaultApi* | [**archiveOrgMessageThread**](docs/DefaultApi.md#archiveorgmessagethread) | **POST** /webrobot/api/org-messages/threads/{id}/archive | 
*DefaultApi* | [**ask**](docs/DefaultApi.md#ask) | **POST** /webrobot/api/hitl/ask | 
*DefaultApi* | [**assign**](docs/DefaultApi.md#assign) | **POST** /webrobot/api/projects/id/{projectId}/assignees | 
*DefaultApi* | [**assignUserToOrganization**](docs/DefaultApi.md#assignusertoorganization) | **POST** /webrobot/api/auth/organizations/{id}/assign-user | 
*DefaultApi* | [**assistant**](docs/DefaultApi.md#assistant) | **POST** /webrobot/api/public/investor-relations/assistant | 
*DefaultApi* | [**assistantSettings**](docs/DefaultApi.md#assistantsettings) | **GET** /webrobot/api/investor-relations/assistant | 
*DefaultApi* | [**assistantStatus**](docs/DefaultApi.md#assistantstatus) | **POST** /webrobot/api/public/investor-relations/assistant-status | 
*DefaultApi* | [**avvia**](docs/DefaultApi.md#avvia) | **POST** /webrobot/api/trading/bots | 
*DefaultApi* | [**awaitAnswer**](docs/DefaultApi.md#awaitanswer) | **POST** /webrobot/api/hitl/{id}/await | 
*DefaultApi* | [**balance**](docs/DefaultApi.md#balance) | **GET** /webrobot/api/credits/balance | 
*DefaultApi* | [**bootstrap**](docs/DefaultApi.md#bootstrap) | **POST** /webrobot/api/sentiment/bootstrap | 
*DefaultApi* | [**bootstrapForOrganization**](docs/DefaultApi.md#bootstrapfororganization) | **POST** /webrobot/api/ean-image-sourcing/bootstrap/organization/{organizationId} | 
*DefaultApi* | [**byPath**](docs/DefaultApi.md#bypath) | **GET** /webrobot/api/public/blog/{site}/resolve | 
*DefaultApi* | [**bySlug**](docs/DefaultApi.md#byslug) | **GET** /webrobot/api/public/blog/{site}/posts/{slug} | 
*DefaultApi* | [**callMcpTool**](docs/DefaultApi.md#callmcptool) | **POST** /webrobot/api/agentic/mcp-servers/{id}/call | 
*DefaultApi* | [**camoufoxAdmission**](docs/DefaultApi.md#camoufoxadmission) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/camoufox-admission | 
*DefaultApi* | [**cancel**](docs/DefaultApi.md#cancel) | **DELETE** /webrobot/api/agentic/{eid} | 
*DefaultApi* | [**cancel1**](docs/DefaultApi.md#cancel1) | **POST** /webrobot/api/fine-tuning/{id}/cancel | 
*DefaultApi* | [**cancel2**](docs/DefaultApi.md#cancel2) | **POST** /webrobot/api/cap-table/certificates/{id}/cancel | 
*DefaultApi* | [**cancelExecution**](docs/DefaultApi.md#cancelexecution) | **DELETE** /webrobot/api/demo/executions/{executionId} | 
*DefaultApi* | [**cancelExecution1**](docs/DefaultApi.md#cancelexecution1) | **DELETE** /webrobot/api/tenant/executions/{executionId} | 
*DefaultApi* | [**cancelExecution2**](docs/DefaultApi.md#cancelexecution2) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId} | 
*DefaultApi* | [**cancelSocialPost**](docs/DefaultApi.md#cancelsocialpost) | **POST** /webrobot/api/social/posts/{id}/cancel | 
*DefaultApi* | [**cancelTraining**](docs/DefaultApi.md#canceltraining) | **DELETE** /webrobot/api/ai-providers/providers/{provider}/training/{jobId} | 
*DefaultApi* | [**catalog**](docs/DefaultApi.md#catalog) | **GET** /webrobot/api/crawlability/catalog | 
*DefaultApi* | [**catalogStages**](docs/DefaultApi.md#catalogstages) | **GET** /webrobot/api/tenant/catalog/stages | 
*DefaultApi* | [**chatAllowance**](docs/DefaultApi.md#chatallowance) | **GET** /webrobot/api/credits/chat-allowance | 
*DefaultApi* | [**chatCompletions**](docs/DefaultApi.md#chatcompletions) | **POST** /webrobot/api/llm-broker/v1/chat/completions | 
*DefaultApi* | [**chatHost**](docs/DefaultApi.md#chathost) | **POST** /webrobot/api/vertical-apps/runtime/chat-host | 
*DefaultApi* | [**chatSessionDelete**](docs/DefaultApi.md#chatsessiondelete) | **DELETE** /webrobot/api/demo/chat-session | 
*DefaultApi* | [**chatSessionDelete1**](docs/DefaultApi.md#chatsessiondelete1) | **DELETE** /webrobot/api/tenant/chat-session | 
*DefaultApi* | [**chatSessionGet**](docs/DefaultApi.md#chatsessionget) | **GET** /webrobot/api/demo/chat-session | 
*DefaultApi* | [**chatSessionGet1**](docs/DefaultApi.md#chatsessionget1) | **GET** /webrobot/api/tenant/chat-session | 
*DefaultApi* | [**chatSessionPut**](docs/DefaultApi.md#chatsessionput) | **POST** /webrobot/api/demo/chat-session | 
*DefaultApi* | [**chatSessionPut1**](docs/DefaultApi.md#chatsessionput1) | **POST** /webrobot/api/tenant/chat-session | 
*DefaultApi* | [**chatUsage**](docs/DefaultApi.md#chatusage) | **POST** /webrobot/api/credits/chat-usage | 
*DefaultApi* | [**check**](docs/DefaultApi.md#check) | **POST** /webrobot/api/oauth/authorize/check | 
*DefaultApi* | [**checkout**](docs/DefaultApi.md#checkout) | **POST** /webrobot/api/credits/checkout | 
*DefaultApi* | [**checkoutByocTrial**](docs/DefaultApi.md#checkoutbyoctrial) | **POST** /webrobot/api/billing/byoc-trial/checkout | 
*DefaultApi* | [**claimEvent**](docs/DefaultApi.md#claimevent) | **POST** /webrobot/api/billing-sync/events/{eventId}/claim | 
*DefaultApi* | [**classes**](docs/DefaultApi.md#classes) | **GET** /webrobot/api/cap-table/classes | 
*DefaultApi* | [**cleanupFinishedJobs**](docs/DefaultApi.md#cleanupfinishedjobs) | **POST** /webrobot/api/agentic/admin/finished-jobs/cleanup | 
*DefaultApi* | [**cleanupStaleByocSecrets**](docs/DefaultApi.md#cleanupstalebyocsecrets) | **POST** /webrobot/api/demo/agentic/byoc/cleanup-stale-secrets | 
*DefaultApi* | [**cloneListing**](docs/DefaultApi.md#clonelisting) | **POST** /webrobot/api/agentic/marketplace/listings/{id}/clone | 
*DefaultApi* | [**cmfAwaitResolution**](docs/DefaultApi.md#cmfawaitresolution) | **POST** /webrobot/api/demo/wizard/cmf/{sessionId}/await-resolution | 
*DefaultApi* | [**cmfAwaitResolution1**](docs/DefaultApi.md#cmfawaitresolution1) | **POST** /webrobot/api/tenant/wizard/cmf/{sessionId}/await-resolution | 
*DefaultApi* | [**cmfClose**](docs/DefaultApi.md#cmfclose) | **DELETE** /webrobot/api/demo/wizard/cmf/{sessionId} | 
*DefaultApi* | [**cmfClose1**](docs/DefaultApi.md#cmfclose1) | **DELETE** /webrobot/api/tenant/wizard/cmf/{sessionId} | 
*DefaultApi* | [**cmfOpen**](docs/DefaultApi.md#cmfopen) | **POST** /webrobot/api/demo/wizard/cmf/open | 
*DefaultApi* | [**cmfOpen1**](docs/DefaultApi.md#cmfopen1) | **POST** /webrobot/api/tenant/wizard/cmf/open | 
*DefaultApi* | [**cmfResume**](docs/DefaultApi.md#cmfresume) | **POST** /webrobot/api/demo/wizard/cmf/{sessionId}/resume | 
*DefaultApi* | [**cmfResume1**](docs/DefaultApi.md#cmfresume1) | **POST** /webrobot/api/tenant/wizard/cmf/{sessionId}/resume | 
*DefaultApi* | [**cmfStatus**](docs/DefaultApi.md#cmfstatus) | **GET** /webrobot/api/demo/wizard/cmf/{sessionId}/status | 
*DefaultApi* | [**cmfStatus1**](docs/DefaultApi.md#cmfstatus1) | **GET** /webrobot/api/tenant/wizard/cmf/{sessionId}/status | 
*DefaultApi* | [**cmfStep**](docs/DefaultApi.md#cmfstep) | **POST** /webrobot/api/demo/wizard/cmf/step | 
*DefaultApi* | [**cmfStep1**](docs/DefaultApi.md#cmfstep1) | **POST** /webrobot/api/tenant/wizard/cmf/step | 
*DefaultApi* | [**compare**](docs/DefaultApi.md#compare) | **GET** /webrobot/api/sentiment/compare | 
*DefaultApi* | [**completeOnboarding**](docs/DefaultApi.md#completeonboarding) | **POST** /webrobot/api/auth/onboarding/complete | 
*DefaultApi* | [**completeSocialMedia**](docs/DefaultApi.md#completesocialmedia) | **POST** /webrobot/api/social/media/{id}/complete | 
*DefaultApi* | [**completion**](docs/DefaultApi.md#completion) | **POST** /webrobot/api/agentic/{eid}/completion | 
*DefaultApi* | [**confirm**](docs/DefaultApi.md#confirm) | **POST** /webrobot/api/cap-table/events/{id}/confirm | 
*DefaultApi* | [**confirm1**](docs/DefaultApi.md#confirm1) | **POST** /webrobot/api/credits/confirm | 
*DefaultApi* | [**confirmByocTrial**](docs/DefaultApi.md#confirmbyoctrial) | **POST** /webrobot/api/billing/byoc-trial/confirm | 
*DefaultApi* | [**connect**](docs/DefaultApi.md#connect) | **POST** /webrobot/api/hpc/sessions/{credentialId}/connect | 
*DefaultApi* | [**connections**](docs/DefaultApi.md#connections) | **GET** /webrobot/api/oauth/connections | 
*DefaultApi* | [**cooccurrence**](docs/DefaultApi.md#cooccurrence) | **GET** /webrobot/api/sentiment/cooccurrence | 
*DefaultApi* | [**copyAgent**](docs/DefaultApi.md#copyagent) | **POST** /webrobot/api/agents/{agentId}/copy | 
*DefaultApi* | [**counts**](docs/DefaultApi.md#counts) | **GET** /webrobot/api/admin/stats/counts | 
*DefaultApi* | [**create**](docs/DefaultApi.md#create) | **POST** /webrobot/api/blog/posts | 
*DefaultApi* | [**create1**](docs/DefaultApi.md#create1) | **POST** /webrobot/api/byoc/hard-clusters | 
*DefaultApi* | [**create2**](docs/DefaultApi.md#create2) | **POST** /webrobot/api/byoc/stacks | 
*DefaultApi* | [**create3**](docs/DefaultApi.md#create3) | **POST** /webrobot/api/end-customers | 
*DefaultApi* | [**create4**](docs/DefaultApi.md#create4) | **POST** /webrobot/api/data/{collection} | 
*DefaultApi* | [**create5**](docs/DefaultApi.md#create5) | **POST** /webrobot/api/strategies | 
*DefaultApi* | [**create6**](docs/DefaultApi.md#create6) | **POST** /webrobot/api/tenant-chat | 
*DefaultApi* | [**create7**](docs/DefaultApi.md#create7) | **POST** /webrobot/api/auth/users | 
*DefaultApi* | [**createAccessRequest**](docs/DefaultApi.md#createaccessrequest) | **POST** /webrobot/api/auth/access-requests | 
*DefaultApi* | [**createAgent**](docs/DefaultApi.md#createagent) | **POST** /webrobot/api/agents | 
*DefaultApi* | [**createAnalyticsReport**](docs/DefaultApi.md#createanalyticsreport) | **POST** /webrobot/api/analytics/reports | 
*DefaultApi* | [**createApiKey**](docs/DefaultApi.md#createapikey) | **POST** /webrobot/api/auth/api-keys | 
*DefaultApi* | [**createBillingPlan**](docs/DefaultApi.md#createbillingplan) | **POST** /webrobot/api/billing/plans | 
*DefaultApi* | [**createCategory**](docs/DefaultApi.md#createcategory) | **POST** /webrobot/api/categories | 
*DefaultApi* | [**createCloudCredential**](docs/DefaultApi.md#createcloudcredential) | **POST** /webrobot/api/cloud-credentials | 
*DefaultApi* | [**createCronJob**](docs/DefaultApi.md#createcronjob) | **POST** /webrobot/cloud/scheduler/cronjobs | 
*DefaultApi* | [**createCustomPlan**](docs/DefaultApi.md#createcustomplan) | **POST** /webrobot/api/billing/custom-plan | 
*DefaultApi* | [**createDataset**](docs/DefaultApi.md#createdataset) | **POST** /webrobot/api/demo/create-dataset | 
*DefaultApi* | [**createDataset1**](docs/DefaultApi.md#createdataset1) | **POST** /webrobot/api/tenant/create-dataset | 
*DefaultApi* | [**createDataset2**](docs/DefaultApi.md#createdataset2) | **POST** /webrobot/api/datasets | 
*DefaultApi* | [**createMcpServer**](docs/DefaultApi.md#createmcpserver) | **POST** /webrobot/api/agentic/mcp-servers | 
*DefaultApi* | [**createOrUpdateVersion**](docs/DefaultApi.md#createorupdateversion) | **POST** /webrobot/api/admin/etl-library-versions | 
*DefaultApi* | [**createOrgMessageThread**](docs/DefaultApi.md#createorgmessagethread) | **POST** /webrobot/api/org-messages/threads | 
*DefaultApi* | [**createOrganization**](docs/DefaultApi.md#createorganization) | **POST** /webrobot/api/auth/organizations | 
*DefaultApi* | [**createProfile**](docs/DefaultApi.md#createprofile) | **POST** /webrobot/api/agentic/profiles | 
*DefaultApi* | [**createProject**](docs/DefaultApi.md#createproject) | **POST** /webrobot/api/projects | 
*DefaultApi* | [**createRound**](docs/DefaultApi.md#createround) | **POST** /webrobot/api/investor-onboarding/rounds | 
*DefaultApi* | [**createSocialAutomation**](docs/DefaultApi.md#createsocialautomation) | **POST** /webrobot/api/social/automations | 
*DefaultApi* | [**createSocialChatbot**](docs/DefaultApi.md#createsocialchatbot) | **POST** /webrobot/api/social/chatbots | 
*DefaultApi* | [**createSocialConnection**](docs/DefaultApi.md#createsocialconnection) | **POST** /webrobot/api/social/connections | 
*DefaultApi* | [**createSocialPost**](docs/DefaultApi.md#createsocialpost) | **POST** /webrobot/api/social/posts | 
*DefaultApi* | [**createTask**](docs/DefaultApi.md#createtask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks | 
*DefaultApi* | [**createThread**](docs/DefaultApi.md#createthread) | **POST** /webrobot/api/investor-relations/threads | 
*DefaultApi* | [**createTrigger**](docs/DefaultApi.md#createtrigger) | **POST** /webrobot/api/agentic/triggers | 
*DefaultApi* | [**createUserInvite**](docs/DefaultApi.md#createuserinvite) | **POST** /webrobot/api/auth/user-invites | 
*DefaultApi* | [**csv**](docs/DefaultApi.md#csv) | **GET** /webrobot/api/cap-table/export.csv | 
*DefaultApi* | [**decommission**](docs/DefaultApi.md#decommission) | **POST** /webrobot/api/byoc/hard-clusters/{id}/decommission | 
*DefaultApi* | [**decryptField**](docs/DefaultApi.md#decryptfield) | **POST** /webrobot/api/cloud-credentials/id/{credentialId}/decrypt-field | 
*DefaultApi* | [**delete1**](docs/DefaultApi.md#delete1) | **DELETE** /webrobot/api/cap-table/events/{id} | 
*DefaultApi* | [**delete2**](docs/DefaultApi.md#delete2) | **DELETE** /webrobot/api/data/{collection}/{id} | 
*DefaultApi* | [**delete3**](docs/DefaultApi.md#delete3) | **DELETE** /api/strapi-tables/{table}/{id} | 
*DefaultApi* | [**delete4**](docs/DefaultApi.md#delete4) | **DELETE** /webrobot/api/strategies/{id} | 
*DefaultApi* | [**delete5**](docs/DefaultApi.md#delete5) | **DELETE** /webrobot/api/tenant-chat/{tenantId} | 
*DefaultApi* | [**delete6**](docs/DefaultApi.md#delete6) | **DELETE** /webrobot/api/auth/users/{id} | 
*DefaultApi* | [**delete7**](docs/DefaultApi.md#delete7) | **DELETE** /webrobot/api/vertical-apps/{slug} | 
*DefaultApi* | [**deleteAgent**](docs/DefaultApi.md#deleteagent) | **DELETE** /webrobot/api/agents/{agentId} | 
*DefaultApi* | [**deleteAgenticSchedule**](docs/DefaultApi.md#deleteagenticschedule) | **DELETE** /webrobot/api/agentic/schedule/{name} | 
*DefaultApi* | [**deleteAnalyticsReport**](docs/DefaultApi.md#deleteanalyticsreport) | **DELETE** /webrobot/api/analytics/reports/{id} | 
*DefaultApi* | [**deleteApiKey**](docs/DefaultApi.md#deleteapikey) | **DELETE** /webrobot/api/auth/api-keys/{key_id} | 
*DefaultApi* | [**deleteBillingPlan**](docs/DefaultApi.md#deletebillingplan) | **DELETE** /webrobot/api/billing/plans/{id} | 
*DefaultApi* | [**deleteCategory**](docs/DefaultApi.md#deletecategory) | **DELETE** /webrobot/api/categories/id/{categoryId} | 
*DefaultApi* | [**deleteCloudCredential**](docs/DefaultApi.md#deletecloudcredential) | **DELETE** /webrobot/api/cloud-credentials/id/{credentialId} | 
*DefaultApi* | [**deleteCronJob**](docs/DefaultApi.md#deletecronjob) | **DELETE** /webrobot/cloud/scheduler/cronjobs/{name} | 
*DefaultApi* | [**deleteDataset**](docs/DefaultApi.md#deletedataset) | **DELETE** /webrobot/api/datasets/{datasetId} | 
*DefaultApi* | [**deleteInstallation**](docs/DefaultApi.md#deleteinstallation) | **DELETE** /webrobot/api/admin/plugin-installations/{id} | 
*DefaultApi* | [**deleteJobById**](docs/DefaultApi.md#deletejobbyid) | **DELETE** /webrobot/api/jobs/{jobId} | 
*DefaultApi* | [**deleteMcpServer**](docs/DefaultApi.md#deletemcpserver) | **DELETE** /webrobot/api/agentic/mcp-servers/{id} | 
*DefaultApi* | [**deleteOrganization**](docs/DefaultApi.md#deleteorganization) | **DELETE** /webrobot/api/auth/organizations/{id} | 
*DefaultApi* | [**deleteProfile**](docs/DefaultApi.md#deleteprofile) | **DELETE** /webrobot/api/agentic/profiles/{id} | 
*DefaultApi* | [**deleteProject**](docs/DefaultApi.md#deleteproject) | **DELETE** /webrobot/api/projects/id/{projectId} | 
*DefaultApi* | [**deletePythonExtension**](docs/DefaultApi.md#deletepythonextension) | **DELETE** /webrobot/api/python-extensions/python-extensions/{extensionId} | 
*DefaultApi* | [**deleteSocialAutomation**](docs/DefaultApi.md#deletesocialautomation) | **DELETE** /webrobot/api/social/automations/{id} | 
*DefaultApi* | [**deleteSocialChatbot**](docs/DefaultApi.md#deletesocialchatbot) | **DELETE** /webrobot/api/social/chatbots/{id} | 
*DefaultApi* | [**deleteSocialConnection**](docs/DefaultApi.md#deletesocialconnection) | **DELETE** /webrobot/api/social/connections/{id} | 
*DefaultApi* | [**deleteSocialMedia**](docs/DefaultApi.md#deletesocialmedia) | **DELETE** /webrobot/api/social/media/{id} | 
*DefaultApi* | [**deleteSocialPost**](docs/DefaultApi.md#deletesocialpost) | **DELETE** /webrobot/api/social/posts/{id} | 
*DefaultApi* | [**deleteTask**](docs/DefaultApi.md#deletetask) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} | 
*DefaultApi* | [**deleteTrigger**](docs/DefaultApi.md#deletetrigger) | **DELETE** /webrobot/api/agentic/triggers/{id} | 
*DefaultApi* | [**deleteUserInvite**](docs/DefaultApi.md#deleteuserinvite) | **DELETE** /webrobot/api/auth/user-invites/{id} | 
*DefaultApi* | [**deleteVersion**](docs/DefaultApi.md#deleteversion) | **DELETE** /webrobot/api/admin/etl-library-versions/id/{id} | 
*DefaultApi* | [**deploy**](docs/DefaultApi.md#deploy) | **POST** /webrobot/api/byoc/stacks/deploy | 
*DefaultApi* | [**deploymentStatus**](docs/DefaultApi.md#deploymentstatus) | **GET** /webrobot/api/byoc/stacks/deployments/{id}/status | 
*DefaultApi* | [**deployments**](docs/DefaultApi.md#deployments) | **GET** /webrobot/api/byoc/stacks/deployments | 
*DefaultApi* | [**deployments1**](docs/DefaultApi.md#deployments1) | **GET** /webrobot/api/llm-gateway/deployments | 
*DefaultApi* | [**deprecateBundle**](docs/DefaultApi.md#deprecatebundle) | **POST** /webrobot/api/admin/bundles/{id}/deprecate | 
*DefaultApi* | [**deregisterRemote**](docs/DefaultApi.md#deregisterremote) | **DELETE** /webrobot/api/demo/wizard/register-remote/{sessionId} | 
*DefaultApi* | [**deregisterRemote1**](docs/DefaultApi.md#deregisterremote1) | **DELETE** /webrobot/api/tenant/wizard/register-remote/{sessionId} | 
*DefaultApi* | [**detail**](docs/DefaultApi.md#detail) | **GET** /webrobot/api/agentic/marketplace/listings/{id} | 
*DefaultApi* | [**detail1**](docs/DefaultApi.md#detail1) | **GET** /webrobot/api/bugs/{id} | 
*DefaultApi* | [**disablePlugin**](docs/DefaultApi.md#disableplugin) | **POST** /webrobot/api/admin/plugins/{pluginId}/disable | 
*DefaultApi* | [**disablePlugin1**](docs/DefaultApi.md#disableplugin1) | **POST** /webrobot/api/admin/plugin-installations/{id}/disable | 
*DefaultApi* | [**disablePluginForOrganization**](docs/DefaultApi.md#disablepluginfororganization) | **POST** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations/{organizationId}/disable | 
*DefaultApi* | [**disconnect**](docs/DefaultApi.md#disconnect) | **DELETE** /webrobot/api/hpc/sessions/{credentialId} | 
*DefaultApi* | [**disconnect1**](docs/DefaultApi.md#disconnect1) | **DELETE** /webrobot/api/oauth/connections/{id} | 
*DefaultApi* | [**distributeSocialDrafts**](docs/DefaultApi.md#distributesocialdrafts) | **POST** /webrobot/api/social/connections/{id}/distribute | 
*DefaultApi* | [**distribution**](docs/DefaultApi.md#distribution) | **GET** /webrobot/api/sentiment/distribution | 
*DefaultApi* | [**documents**](docs/DefaultApi.md#documents) | **GET** /webrobot/api/sentiment/documents | 
*DefaultApi* | [**downloadBundle**](docs/DefaultApi.md#downloadbundle) | **GET** /webrobot/api/admin/bundles/{id}/download | 
*DefaultApi* | [**downloadCliPlugin**](docs/DefaultApi.md#downloadcliplugin) | **GET** /webrobot/api/admin/bundles/cli-plugins/{pluginId} | 
*DefaultApi* | [**downloadModel**](docs/DefaultApi.md#downloadmodel) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/download | 
*DefaultApi* | [**downloadUiZip**](docs/DefaultApi.md#downloaduizip) | **GET** /webrobot/api/admin/plugin-installations/{pluginId}/ui/download | 
*DefaultApi* | [**elenca**](docs/DefaultApi.md#elenca) | **GET** /webrobot/api/trading/bots | 
*DefaultApi* | [**elimina**](docs/DefaultApi.md#elimina) | **DELETE** /webrobot/api/trading/bots/{id} | 
*DefaultApi* | [**email**](docs/DefaultApi.md#email) | **POST** /webrobot/api/cap-table/certificates/{id}/email | 
*DefaultApi* | [**emotions**](docs/DefaultApi.md#emotions) | **GET** /webrobot/api/sentiment/emotions | 
*DefaultApi* | [**enableByPluginIdForOrganization**](docs/DefaultApi.md#enablebypluginidfororganization) | **POST** /webrobot/api/admin/plugin-installations/by-plugin-id/{pluginId}/organizations/{organizationId}/enable | 
*DefaultApi* | [**enablePlugin**](docs/DefaultApi.md#enableplugin) | **POST** /webrobot/api/admin/plugins/{pluginId}/enable | 
*DefaultApi* | [**enablePlugin1**](docs/DefaultApi.md#enableplugin1) | **POST** /webrobot/api/admin/plugin-installations/{id}/enable | 
*DefaultApi* | [**enablePluginForOrganization**](docs/DefaultApi.md#enablepluginfororganization) | **POST** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations/{organizationId}/enable | 
*DefaultApi* | [**ensureIndex**](docs/DefaultApi.md#ensureindex) | **POST** /webrobot/api/rag/index | 
*DefaultApi* | [**estimate**](docs/DefaultApi.md#estimate) | **POST** /webrobot/api/credits/estimate | 
*DefaultApi* | [**estimateCost**](docs/DefaultApi.md#estimatecost) | **POST** /webrobot/api/ai-providers/providers/{provider}/cost-estimate | 
*DefaultApi* | [**eventi**](docs/DefaultApi.md#eventi) | **GET** /webrobot/api/trading/bots/{id}/events | 
*DefaultApi* | [**events**](docs/DefaultApi.md#events) | **GET** /webrobot/api/cap-table/events | 
*DefaultApi* | [**execute**](docs/DefaultApi.md#execute) | **POST** /webrobot/api/tenant/execute/{pipeline-name} | 
*DefaultApi* | [**execute1**](docs/DefaultApi.md#execute1) | **POST** /webrobot/api/agents/{agentId}/execute | 
*DefaultApi* | [**executeDemo**](docs/DefaultApi.md#executedemo) | **POST** /webrobot/api/demo/execute/{pipeline-name} | 
*DefaultApi* | [**executeJob**](docs/DefaultApi.md#executejob) | **POST** /webrobot/api/ean-image-sourcing/{country}/execute | 
*DefaultApi* | [**executeJob1**](docs/DefaultApi.md#executejob1) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/execute | 
*DefaultApi* | [**executeQuery**](docs/DefaultApi.md#executequery) | **POST** /webrobot/api/datasets/query | 
*DefaultApi* | [**executionDetail**](docs/DefaultApi.md#executiondetail) | **GET** /webrobot/api/demo/agentic/executions/{eid} | 
*DefaultApi* | [**executionLogs**](docs/DefaultApi.md#executionlogs) | **GET** /webrobot/api/tenant/executions/{executionId}/logs | 
*DefaultApi* | [**executionLogs1**](docs/DefaultApi.md#executionlogs1) | **GET** /webrobot/api/agentic/{eid}/logs | 
*DefaultApi* | [**executionOutput**](docs/DefaultApi.md#executionoutput) | **GET** /webrobot/api/tenant/executions/{executionId}/output | 
*DefaultApi* | [**executionStatus**](docs/DefaultApi.md#executionstatus) | **GET** /webrobot/api/tenant/executions/{executionId}/status | 
*DefaultApi* | [**extractDirect**](docs/DefaultApi.md#extractdirect) | **POST** /webrobot/api/extract/direct | 
*DefaultApi* | [**facets**](docs/DefaultApi.md#facets) | **GET** /webrobot/api/catalog/sources/facets | 
*DefaultApi* | [**failed**](docs/DefaultApi.md#failed) | **POST** /webrobot/api/llm-gateway/deployments/{executionId}/failed | 
*DefaultApi* | [**ferma**](docs/DefaultApi.md#ferma) | **POST** /webrobot/api/trading/bots/{id}/stop | 
*DefaultApi* | [**fetch**](docs/DefaultApi.md#fetch) | **POST** /webrobot/api/email/fetch | 
*DefaultApi* | [**fileRefundRequest**](docs/DefaultApi.md#filerefundrequest) | **POST** /webrobot/api/public/refunds | 
*DefaultApi* | [**findAll**](docs/DefaultApi.md#findall) | **GET** /api/strapi-tables/{table} | 
*DefaultApi* | [**fissaPesi**](docs/DefaultApi.md#fissapesi) | **PUT** /webrobot/api/trading/bots/{id}/weights | 
*DefaultApi* | [**fleet**](docs/DefaultApi.md#fleet) | **GET** /webrobot/api/admin/vm-fleet | 
*DefaultApi* | [**forgotPassword**](docs/DefaultApi.md#forgotpassword) | **POST** /webrobot/api/auth/forgot-password | 
*DefaultApi* | [**form**](docs/DefaultApi.md#form) | **POST** /webrobot/api/public/investor-onboarding/form | 
*DefaultApi* | [**generatePipeline**](docs/DefaultApi.md#generatepipeline) | **POST** /webrobot/api/demo/generate-pipeline | 
*DefaultApi* | [**generatePipeline1**](docs/DefaultApi.md#generatepipeline1) | **POST** /webrobot/api/tenant/generate-pipeline | 
*DefaultApi* | [**generatePysparkCode**](docs/DefaultApi.md#generatepysparkcode) | **POST** /webrobot/api/python-extensions/python-extensions/{extensionId}/generate-pyspark | 
*DefaultApi* | [**generatePythonTransform**](docs/DefaultApi.md#generatepythontransform) | **POST** /webrobot/api/demo/wizard/generate-python-transform | 
*DefaultApi* | [**generatePythonTransform1**](docs/DefaultApi.md#generatepythontransform1) | **POST** /webrobot/api/tenant/wizard/generate-python-transform | 
*DefaultApi* | [**get**](docs/DefaultApi.md#get) | **GET** /webrobot/api/blog/posts/{id} | 
*DefaultApi* | [**get1**](docs/DefaultApi.md#get1) | **GET** /webrobot/api/byoc/hard-clusters/{id} | 
*DefaultApi* | [**get2**](docs/DefaultApi.md#get2) | **GET** /webrobot/api/byoc/stacks/{id} | 
*DefaultApi* | [**get3**](docs/DefaultApi.md#get3) | **GET** /webrobot/api/fine-tuning/{id} | 
*DefaultApi* | [**get4**](docs/DefaultApi.md#get4) | **GET** /webrobot/api/admin/platform-autoscaler | 
*DefaultApi* | [**get5**](docs/DefaultApi.md#get5) | **GET** /webrobot/api/admin/platform-capacity | 
*DefaultApi* | [**get6**](docs/DefaultApi.md#get6) | **GET** /webrobot/api/strategies/{id} | 
*DefaultApi* | [**get7**](docs/DefaultApi.md#get7) | **GET** /webrobot/api/tenant-chat/{tenantId} | 
*DefaultApi* | [**get8**](docs/DefaultApi.md#get8) | **GET** /webrobot/api/vertical-apps/{slug} | 
*DefaultApi* | [**getAgent**](docs/DefaultApi.md#getagent) | **GET** /webrobot/api/agents/{categoryId}/{agentId} | 
*DefaultApi* | [**getAgentById**](docs/DefaultApi.md#getagentbyid) | **GET** /webrobot/api/agents/id/{agentId} | 
*DefaultApi* | [**getAgentExtensions**](docs/DefaultApi.md#getagentextensions) | **GET** /webrobot/api/python-extensions/agents/{agentId}/extensions | 
*DefaultApi* | [**getAgentFromName**](docs/DefaultApi.md#getagentfromname) | **GET** /webrobot/api/agents/{categoryId}/name/{agentName} | 
*DefaultApi* | [**getAgentProfile**](docs/DefaultApi.md#getagentprofile) | **GET** /webrobot/api/public/marketplace/agent-profiles/{id} | 
*DefaultApi* | [**getAgentPythonExtensions**](docs/DefaultApi.md#getagentpythonextensions) | **GET** /webrobot/api/python-extensions/agents/{agentId}/python-extensions | 
*DefaultApi* | [**getAgenticProfileLink**](docs/DefaultApi.md#getagenticprofilelink) | **GET** /webrobot/api/agents/{agentId}/agentic-profile | 
*DefaultApi* | [**getAllAgents**](docs/DefaultApi.md#getallagents) | **GET** /webrobot/api/agents/{categoryId} | 
*DefaultApi* | [**getAllAgentsAcrossCategories**](docs/DefaultApi.md#getallagentsacrosscategories) | **GET** /webrobot/api/agents | 
*DefaultApi* | [**getAllCategories**](docs/DefaultApi.md#getallcategories) | **GET** /webrobot/api/categories | 
*DefaultApi* | [**getAllCloudCredentials**](docs/DefaultApi.md#getallcloudcredentials) | **GET** /webrobot/api/cloud-credentials | 
*DefaultApi* | [**getAllDatasets**](docs/DefaultApi.md#getalldatasets) | **GET** /webrobot/api/datasets | 
*DefaultApi* | [**getAllInstallations**](docs/DefaultApi.md#getallinstallations) | **GET** /webrobot/api/admin/plugin-installations | 
*DefaultApi* | [**getAllJobs**](docs/DefaultApi.md#getalljobs) | **GET** /webrobot/api/jobs | 
*DefaultApi* | [**getAllProjects**](docs/DefaultApi.md#getallprojects) | **GET** /webrobot/api/projects | 
*DefaultApi* | [**getAllTasks**](docs/DefaultApi.md#getalltasks) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks | 
*DefaultApi* | [**getAllVersions**](docs/DefaultApi.md#getallversions) | **GET** /webrobot/api/admin/etl-library-versions | 
*DefaultApi* | [**getAnalyticsReport**](docs/DefaultApi.md#getanalyticsreport) | **GET** /webrobot/api/analytics/reports/{id} | 
*DefaultApi* | [**getBillingPlans**](docs/DefaultApi.md#getbillingplans) | **GET** /webrobot/api/billing/plans | 
*DefaultApi* | [**getBootstrapStatus**](docs/DefaultApi.md#getbootstrapstatus) | **GET** /webrobot/api/ean-image-sourcing/bootstrap/status | 
*DefaultApi* | [**getBundleScan**](docs/DefaultApi.md#getbundlescan) | **GET** /webrobot/api/admin/bundles/{id}/scan | 
*DefaultApi* | [**getById**](docs/DefaultApi.md#getbyid) | **GET** /api/strapi-tables/{table}/{id} | 
*DefaultApi* | [**getCachedPipeline**](docs/DefaultApi.md#getcachedpipeline) | **GET** /webrobot/api/agentic/profiles/{id}/cached-pipeline | 
*DefaultApi* | [**getCapabilities**](docs/DefaultApi.md#getcapabilities) | **GET** /webrobot/cloud/spark/capabilities | 
*DefaultApi* | [**getCatalogStages**](docs/DefaultApi.md#getcatalogstages) | **GET** /webrobot/api/demo/catalog/stages | 
*DefaultApi* | [**getCategory**](docs/DefaultApi.md#getcategory) | **GET** /webrobot/api/categories/id/{categoryId} | 
*DefaultApi* | [**getCategoryFromName**](docs/DefaultApi.md#getcategoryfromname) | **GET** /webrobot/api/categories/{categoryName} | 
*DefaultApi* | [**getCloudCredentialById**](docs/DefaultApi.md#getcloudcredentialbyid) | **GET** /webrobot/api/cloud-credentials/id/{credentialId} | 
*DefaultApi* | [**getCloudCredentialsByProvider**](docs/DefaultApi.md#getcloudcredentialsbyprovider) | **GET** /webrobot/api/cloud-credentials/provider/{provider} | 
*DefaultApi* | [**getCronJob**](docs/DefaultApi.md#getcronjob) | **GET** /webrobot/cloud/scheduler/cronjobs/{name} | 
*DefaultApi* | [**getCurrentUser**](docs/DefaultApi.md#getcurrentuser) | **GET** /webrobot/api/auth/me | 
*DefaultApi* | [**getDataset**](docs/DefaultApi.md#getdataset) | **GET** /webrobot/api/datasets/{datasetId} | 
*DefaultApi* | [**getDatasetFields**](docs/DefaultApi.md#getdatasetfields) | **GET** /webrobot/api/datasets/{datasetId}/fields | 
*DefaultApi* | [**getDatasetInfoByTask**](docs/DefaultApi.md#getdatasetinfobytask) | **GET** /webrobot/api/datasets/query/task/{taskId}/info | 
*DefaultApi* | [**getEffectiveEntitlements**](docs/DefaultApi.md#geteffectiveentitlements) | **GET** /webrobot/api/etl/entitlements | 
*DefaultApi* | [**getEndCustomer**](docs/DefaultApi.md#getendcustomer) | **GET** /webrobot/api/projects/id/{projectId}/end-customer | 
*DefaultApi* | [**getExecutionLogs**](docs/DefaultApi.md#getexecutionlogs) | **GET** /webrobot/api/demo/executions/{executionId}/logs | 
*DefaultApi* | [**getExecutionLogs1**](docs/DefaultApi.md#getexecutionlogs1) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId}/logs | 
*DefaultApi* | [**getExecutionOutput**](docs/DefaultApi.md#getexecutionoutput) | **GET** /webrobot/api/demo/executions/{executionId}/output | 
*DefaultApi* | [**getExecutionStatus**](docs/DefaultApi.md#getexecutionstatus) | **GET** /webrobot/api/demo/executions/{executionId}/status | 
*DefaultApi* | [**getExecutionStatus1**](docs/DefaultApi.md#getexecutionstatus1) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId}/status | 
*DefaultApi* | [**getHealth**](docs/DefaultApi.md#gethealth) | **GET** /health | 
*DefaultApi* | [**getHfRepoStats**](docs/DefaultApi.md#gethfrepostats) | **GET** /webrobot/api/ai-providers/providers/huggingface/{type}/{owner}/{repo}/stats | 
*DefaultApi* | [**getHtml**](docs/DefaultApi.md#gethtml) | **GET** /webrobot/api/html/{url}/{protocol} | 
*DefaultApi* | [**getImagesSimplified**](docs/DefaultApi.md#getimagessimplified) | **POST** /webrobot/api/ean-image-sourcing/{country}/images | 
*DefaultApi* | [**getInfo**](docs/DefaultApi.md#getinfo) | **GET** /webrobot/cloud/spark/info | 
*DefaultApi* | [**getInfo1**](docs/DefaultApi.md#getinfo1) | **GET** /webrobot/cloud/training/info | 
*DefaultApi* | [**getInfo2**](docs/DefaultApi.md#getinfo2) | **GET** /webrobot/api/tenant/info | 
*DefaultApi* | [**getInstallationById**](docs/DefaultApi.md#getinstallationbyid) | **GET** /webrobot/api/admin/plugin-installations/{id} | 
*DefaultApi* | [**getJob**](docs/DefaultApi.md#getjob) | **GET** /webrobot/api/ai-providers/jobs/{id} | 
*DefaultApi* | [**getJob1**](docs/DefaultApi.md#getjob1) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId} | 
*DefaultApi* | [**getJobById**](docs/DefaultApi.md#getjobbyid) | **GET** /webrobot/api/jobs/{jobId} | 
*DefaultApi* | [**getJobLogs**](docs/DefaultApi.md#getjoblogs) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/logs | 
*DefaultApi* | [**getJobMetrics**](docs/DefaultApi.md#getjobmetrics) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/metrics | 
*DefaultApi* | [**getLatestJobOutput**](docs/DefaultApi.md#getlatestjoboutput) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/latest-output | 
*DefaultApi* | [**getLatestPipelineOutput**](docs/DefaultApi.md#getlatestpipelineoutput) | **GET** /webrobot/api/projects/latest-output | 
*DefaultApi* | [**getMarketplaceSellerPayout**](docs/DefaultApi.md#getmarketplacesellerpayout) | **GET** /webrobot/api/billing/plans/marketplace-seller/{kind}/{itemId} | 
*DefaultApi* | [**getMcpServer**](docs/DefaultApi.md#getmcpserver) | **GET** /webrobot/api/agentic/mcp-servers/{id} | 
*DefaultApi* | [**getOne**](docs/DefaultApi.md#getone) | **GET** /webrobot/api/data/{collection}/{id} | 
*DefaultApi* | [**getOne1**](docs/DefaultApi.md#getone1) | **GET** /webrobot/api/tasks/{taskId} | 
*DefaultApi* | [**getOne2**](docs/DefaultApi.md#getone2) | **GET** /webrobot/api/auth/users/{id} | 
*DefaultApi* | [**getOrganization**](docs/DefaultApi.md#getorganization) | **GET** /webrobot/api/auth/organizations/{id} | 
*DefaultApi* | [**getOrganizationPlugins**](docs/DefaultApi.md#getorganizationplugins) | **GET** /webrobot/api/admin/plugin-installations/../organizations/{organizationId}/plugin-installations | 
*DefaultApi* | [**getOrganizationUsers**](docs/DefaultApi.md#getorganizationusers) | **GET** /webrobot/api/auth/organizations/{id}/users | 
*DefaultApi* | [**getPartnerBillingSplit**](docs/DefaultApi.md#getpartnerbillingsplit) | **GET** /webrobot/api/billing/plans/partner-split/{orgId} | 
*DefaultApi* | [**getPartnerTenants**](docs/DefaultApi.md#getpartnertenants) | **GET** /webrobot/api/billing/plans/partner-tenants/{orgId} | 
*DefaultApi* | [**getPartnersByType**](docs/DefaultApi.md#getpartnersbytype) | **GET** /webrobot/api/auth/partners/{type} | 
*DefaultApi* | [**getPipeline**](docs/DefaultApi.md#getpipeline) | **GET** /webrobot/api/public/marketplace/pipelines/{id} | 
*DefaultApi* | [**getPluginInfo**](docs/DefaultApi.md#getplugininfo) | **GET** /webrobot/api/demo/info | 
*DefaultApi* | [**getPluginInfo1**](docs/DefaultApi.md#getplugininfo1) | **GET** /webrobot/api/ean-image-sourcing/info | 
*DefaultApi* | [**getPluginInfo2**](docs/DefaultApi.md#getplugininfo2) | **GET** /webrobot/api/python-extensions/info | 
*DefaultApi* | [**getPluginOrganizations**](docs/DefaultApi.md#getpluginorganizations) | **GET** /webrobot/api/admin/plugin-installations/{pluginInstallationId}/organizations | 
*DefaultApi* | [**getPluginUsage**](docs/DefaultApi.md#getpluginusage) | **GET** /webrobot/api/admin/plugins/{pluginId}/usage | 
*DefaultApi* | [**getProfile**](docs/DefaultApi.md#getprofile) | **GET** /webrobot/api/agentic/profiles/{id} | 
*DefaultApi* | [**getProject**](docs/DefaultApi.md#getproject) | **GET** /webrobot/api/projects/id/{projectId} | 
*DefaultApi* | [**getProjectFromName**](docs/DefaultApi.md#getprojectfromname) | **GET** /webrobot/api/projects/{projectName} | 
*DefaultApi* | [**getProjectJobs**](docs/DefaultApi.md#getprojectjobs) | **GET** /webrobot/api/projects/id/{projectId}/jobs | 
*DefaultApi* | [**getProjectMetrics**](docs/DefaultApi.md#getprojectmetrics) | **GET** /webrobot/api/projects/id/{projectId}/metrics | 
*DefaultApi* | [**getProjectSchedule**](docs/DefaultApi.md#getprojectschedule) | **GET** /webrobot/api/projects/id/{projectId}/schedule | 
*DefaultApi* | [**getRegisteredRemote**](docs/DefaultApi.md#getregisteredremote) | **GET** /webrobot/api/demo/wizard/register-remote/{sessionId} | 
*DefaultApi* | [**getRegisteredRemote1**](docs/DefaultApi.md#getregisteredremote1) | **GET** /webrobot/api/tenant/wizard/register-remote/{sessionId} | 
*DefaultApi* | [**getRenderedProfile**](docs/DefaultApi.md#getrenderedprofile) | **GET** /webrobot/api/agentic/profiles/{id}/rendered | 
*DefaultApi* | [**getResolvedPipelineYaml**](docs/DefaultApi.md#getresolvedpipelineyaml) | **GET** /webrobot/api/agents/{agentId}/pipeline-yaml | 
*DefaultApi* | [**getSocialPost**](docs/DefaultApi.md#getsocialpost) | **GET** /webrobot/api/social/posts/{id} | 
*DefaultApi* | [**getStage**](docs/DefaultApi.md#getstage) | **GET** /webrobot/api/manifest/stages/{name} | 
*DefaultApi* | [**getStatus**](docs/DefaultApi.md#getstatus) | **GET** /webrobot/api/ean-image-sourcing/{country}/status | 
*DefaultApi* | [**getSupportedExtensionTypes**](docs/DefaultApi.md#getsupportedextensiontypes) | **GET** /webrobot/api/python-extensions/supported-types | 
*DefaultApi* | [**getSupportedModels**](docs/DefaultApi.md#getsupportedmodels) | **GET** /webrobot/api/ai-providers/providers/{provider}/models | 
*DefaultApi* | [**getSupportedProviders**](docs/DefaultApi.md#getsupportedproviders) | **GET** /webrobot/api/ai-providers/providers | 
*DefaultApi* | [**getSystemLogs**](docs/DefaultApi.md#getsystemlogs) | **GET** /webrobot/api/projects/admin/system-logs | 
*DefaultApi* | [**getTableColumns**](docs/DefaultApi.md#gettablecolumns) | **GET** /webrobot/api/datasets/query/columns | 
*DefaultApi* | [**getTask**](docs/DefaultApi.md#gettask) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} | 
*DefaultApi* | [**getTaskByOutputDataset**](docs/DefaultApi.md#gettaskbyoutputdataset) | **GET** /webrobot/api/datasets/query/by-dataset/{datasetId}/task | 
*DefaultApi* | [**getTaskMetrics**](docs/DefaultApi.md#gettaskmetrics) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/metrics | 
*DefaultApi* | [**getTaskStatus**](docs/DefaultApi.md#gettaskstatus) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/status | 
*DefaultApi* | [**getTenantPricing**](docs/DefaultApi.md#gettenantpricing) | **GET** /webrobot/api/billing/plans/tenant-pricing/{orgId} | 
*DefaultApi* | [**getTerms**](docs/DefaultApi.md#getterms) | **GET** /webrobot/api/public/marketplace/terms | 
*DefaultApi* | [**getTourState**](docs/DefaultApi.md#gettourstate) | **GET** /webrobot/api/auth/me/tour | 
*DefaultApi* | [**getTrainingLogs**](docs/DefaultApi.md#gettraininglogs) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/logs | 
*DefaultApi* | [**getTrainingStatus**](docs/DefaultApi.md#gettrainingstatus) | **GET** /webrobot/api/ai-providers/providers/{provider}/training/{jobId}/status | 
*DefaultApi* | [**getUiDefinitions**](docs/DefaultApi.md#getuidefinitions) | **GET** /webrobot/api/admin/plugin-installations/ui-definitions | 
*DefaultApi* | [**getUrlDownload**](docs/DefaultApi.md#geturldownload) | **GET** /webrobot/api/package/download | 
*DefaultApi* | [**getUrlUpload**](docs/DefaultApi.md#geturlupload) | **GET** /webrobot/api/package/upload | 
*DefaultApi* | [**getUserInvite**](docs/DefaultApi.md#getuserinvite) | **GET** /webrobot/api/auth/user-invites/{id} | 
*DefaultApi* | [**getUserInvites**](docs/DefaultApi.md#getuserinvites) | **GET** /webrobot/api/auth/user-invites | 
*DefaultApi* | [**getVersionByBuildTypeAndBuildNumber**](docs/DefaultApi.md#getversionbybuildtypeandbuildnumber) | **GET** /webrobot/api/admin/etl-library-versions/build-type/{buildType}/build-number/{buildNumber} | 
*DefaultApi* | [**getVersionById**](docs/DefaultApi.md#getversionbyid) | **GET** /webrobot/api/admin/etl-library-versions/id/{id} | 
*DefaultApi* | [**grant**](docs/DefaultApi.md#grant) | **POST** /webrobot/api/credits/grant | 
*DefaultApi* | [**grantUserCredits**](docs/DefaultApi.md#grantusercredits) | **POST** /webrobot/api/vertical-apps/{slug}/credits/grant | 
*DefaultApi* | [**healthCheck**](docs/DefaultApi.md#healthcheck) | **GET** /webrobot/cloud/spark/health | 
*DefaultApi* | [**healthCheck1**](docs/DefaultApi.md#healthcheck1) | **GET** /webrobot/cloud/training/health | 
*DefaultApi* | [**heartbeat**](docs/DefaultApi.md#heartbeat) | **POST** /webrobot/api/byoc/hard-clusters/heartbeat | 
*DefaultApi* | [**holders**](docs/DefaultApi.md#holders) | **GET** /webrobot/api/cap-table/holders | 
*DefaultApi* | [**hookSecret**](docs/DefaultApi.md#hooksecret) | **GET** /webrobot/api/vertical-apps/{slug}/hook-secret | 
*DefaultApi* | [**importMembers**](docs/DefaultApi.md#importmembers) | **POST** /webrobot/api/investor-relations/members/import | 
*DefaultApi* | [**impostaLimiti**](docs/DefaultApi.md#impostalimiti) | **PUT** /webrobot/api/trading/bots/limits | 
*DefaultApi* | [**indexDataset**](docs/DefaultApi.md#indexdataset) | **POST** /webrobot/api/datasets/{datasetId}/index | 
*DefaultApi* | [**indexDatasetToElasticsearch**](docs/DefaultApi.md#indexdatasettoelasticsearch) | **POST** /webrobot/api/datasets/query/{datasetId}/index/elasticsearch | 
*DefaultApi* | [**infer**](docs/DefaultApi.md#infer) | **POST** /webrobot/api/llm/infer | 
*DefaultApi* | [**inferVariables**](docs/DefaultApi.md#infervariables) | **POST** /webrobot/api/demo/wizard/infer-variables | 
*DefaultApi* | [**inferVariables1**](docs/DefaultApi.md#infervariables1) | **POST** /webrobot/api/tenant/wizard/infer-variables | 
*DefaultApi* | [**inferenceStatus**](docs/DefaultApi.md#inferencestatus) | **GET** /webrobot/api/ai-providers/providers/eurohpc/inference/{jobId} | 
*DefaultApi* | [**ingest**](docs/DefaultApi.md#ingest) | **POST** /webrobot/api/rag/ingest | 
*DefaultApi* | [**insert**](docs/DefaultApi.md#insert) | **POST** /api/strapi-tables/{table} | 
*DefaultApi* | [**install**](docs/DefaultApi.md#install) | **POST** /webrobot/api/vertical-catalog/{source}/install | 
*DefaultApi* | [**installBundle**](docs/DefaultApi.md#installbundle) | **POST** /webrobot/api/admin/bundles/install | 
*DefaultApi* | [**invite**](docs/DefaultApi.md#invite) | **POST** /webrobot/api/investor-onboarding/investors/{id}/invite | 
*DefaultApi* | [**inviteByToken**](docs/DefaultApi.md#invitebytoken) | **GET** /webrobot/api/auth/user-invites/token/{token} | 
*DefaultApi* | [**issue**](docs/DefaultApi.md#issue) | **POST** /webrobot/api/cap-table/certificates/issue | 
*DefaultApi* | [**issueAll**](docs/DefaultApi.md#issueall) | **POST** /webrobot/api/cap-table/certificates/issue-all | 
*DefaultApi* | [**jobCompletionWebhook**](docs/DefaultApi.md#jobcompletionwebhook) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/completion | 
*DefaultApi* | [**jobCredentials**](docs/DefaultApi.md#jobcredentials) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/credentials | 
*DefaultApi* | [**joinKey**](docs/DefaultApi.md#joinkey) | **POST** /webrobot/api/byoc/hard-clusters/{id}/join-key | 
*DefaultApi* | [**launchOfferStatus**](docs/DefaultApi.md#launchofferstatus) | **GET** /webrobot/api/vertical-catalog/launch-offer | 
*DefaultApi* | [**leggiLimiti**](docs/DefaultApi.md#leggilimiti) | **GET** /webrobot/api/trading/bots/limits | 
*DefaultApi* | [**leggiPesi**](docs/DefaultApi.md#leggipesi) | **GET** /webrobot/api/trading/bots/{id}/weights | 
*DefaultApi* | [**licenseCollected**](docs/DefaultApi.md#licensecollected) | **POST** /webrobot/api/byoc/hard-clusters/{id}/license/collected | 
*DefaultApi* | [**licenseSweep**](docs/DefaultApi.md#licensesweep) | **POST** /webrobot/api/byoc/hard-clusters/license/sweep | 
*DefaultApi* | [**licenzaOrganizzazione**](docs/DefaultApi.md#licenzaorganizzazione) | **GET** /webrobot/api/byoc/hard-clusters/licenses/organizations/{orgId} | 
*DefaultApi* | [**licenzeOrganizzazioni**](docs/DefaultApi.md#licenzeorganizzazioni) | **GET** /webrobot/api/byoc/hard-clusters/licenses/organizations | 
*DefaultApi* | [**link**](docs/DefaultApi.md#link) | **POST** /webrobot/api/investor-relations/members/{id}/link | 
*DefaultApi* | [**list**](docs/DefaultApi.md#list) | **GET** /webrobot/api/tenant/list | 
*DefaultApi* | [**list1**](docs/DefaultApi.md#list1) | **GET** /webrobot/api/admin/audit-events | 
*DefaultApi* | [**list10**](docs/DefaultApi.md#list10) | **GET** /webrobot/api/fine-tuning | 
*DefaultApi* | [**list11**](docs/DefaultApi.md#list11) | **GET** /webrobot/api/catalog/templates | 
*DefaultApi* | [**list12**](docs/DefaultApi.md#list12) | **GET** /webrobot/api/data/{collection} | 
*DefaultApi* | [**list13**](docs/DefaultApi.md#list13) | **GET** /webrobot/api/cap-table/certificates | 
*DefaultApi* | [**list14**](docs/DefaultApi.md#list14) | **GET** /webrobot/api/strategies | 
*DefaultApi* | [**list15**](docs/DefaultApi.md#list15) | **GET** /webrobot/api/tasks | 
*DefaultApi* | [**list16**](docs/DefaultApi.md#list16) | **GET** /webrobot/api/tenant-chat | 
*DefaultApi* | [**list17**](docs/DefaultApi.md#list17) | **GET** /webrobot/api/auth/users | 
*DefaultApi* | [**list18**](docs/DefaultApi.md#list18) | **GET** /webrobot/api/vertical-apps | 
*DefaultApi* | [**list19**](docs/DefaultApi.md#list19) | **GET** /webrobot/api/vertical-catalog | 
*DefaultApi* | [**list2**](docs/DefaultApi.md#list2) | **GET** /webrobot/api/agentic/marketplace/listings | 
*DefaultApi* | [**list3**](docs/DefaultApi.md#list3) | **GET** /webrobot/api/blog/posts | 
*DefaultApi* | [**list4**](docs/DefaultApi.md#list4) | **GET** /webrobot/api/public/blog/{site}/posts | 
*DefaultApi* | [**list5**](docs/DefaultApi.md#list5) | **GET** /webrobot/api/bugs | 
*DefaultApi* | [**list6**](docs/DefaultApi.md#list6) | **GET** /webrobot/api/byoc/hard-clusters | 
*DefaultApi* | [**list7**](docs/DefaultApi.md#list7) | **GET** /webrobot/api/byoc/stacks | 
*DefaultApi* | [**list8**](docs/DefaultApi.md#list8) | **GET** /webrobot/api/crawlability | 
*DefaultApi* | [**list9**](docs/DefaultApi.md#list9) | **GET** /webrobot/api/end-customers | 
*DefaultApi* | [**listAdapters**](docs/DefaultApi.md#listadapters) | **GET** /webrobot/api/admin/cloud-adapters | 
*DefaultApi* | [**listAgentProfiles**](docs/DefaultApi.md#listagentprofiles) | **GET** /webrobot/api/public/marketplace/agent-profiles | 
*DefaultApi* | [**listAgenticSchedules**](docs/DefaultApi.md#listagenticschedules) | **GET** /webrobot/api/agentic/schedules | 
*DefaultApi* | [**listAgentsForProfile**](docs/DefaultApi.md#listagentsforprofile) | **GET** /webrobot/api/agentic/profiles/{id}/agents | 
*DefaultApi* | [**listAllRefundRequests**](docs/DefaultApi.md#listallrefundrequests) | **GET** /webrobot/api/refunds | 
*DefaultApi* | [**listAnalyticsReports**](docs/DefaultApi.md#listanalyticsreports) | **GET** /webrobot/api/analytics/reports | 
*DefaultApi* | [**listApiKeys**](docs/DefaultApi.md#listapikeys) | **GET** /webrobot/api/auth/api-keys | 
*DefaultApi* | [**listAssignees**](docs/DefaultApi.md#listassignees) | **GET** /webrobot/api/projects/id/{projectId}/assignees | 
*DefaultApi* | [**listAvailable**](docs/DefaultApi.md#listavailable) | **GET** /webrobot/api/admin/cloud-adapters/available | 
*DefaultApi* | [**listBundles**](docs/DefaultApi.md#listbundles) | **GET** /webrobot/api/admin/bundles | 
*DefaultApi* | [**listBundles1**](docs/DefaultApi.md#listbundles1) | **GET** /webrobot/api/public/marketplace/bundles | 
*DefaultApi* | [**listByocTrialOffers**](docs/DefaultApi.md#listbyoctrialoffers) | **GET** /webrobot/api/billing/byoc-trial/offers | 
*DefaultApi* | [**listCaptchaNotifications**](docs/DefaultApi.md#listcaptchanotifications) | **GET** /webrobot/api/demo/notifications/captcha | 
*DefaultApi* | [**listCaptchaNotifications1**](docs/DefaultApi.md#listcaptchanotifications1) | **GET** /webrobot/api/tenant/notifications/captcha | 
*DefaultApi* | [**listCharges**](docs/DefaultApi.md#listcharges) | **GET** /webrobot/api/admin/marketplace-billing/charges | 
*DefaultApi* | [**listCliPlugins**](docs/DefaultApi.md#listcliplugins) | **GET** /webrobot/api/admin/bundles/cli-plugins-list | 
*DefaultApi* | [**listCronJobs**](docs/DefaultApi.md#listcronjobs) | **GET** /webrobot/cloud/scheduler/cronjobs | 
*DefaultApi* | [**listDemos**](docs/DefaultApi.md#listdemos) | **GET** /webrobot/api/demo/list | 
*DefaultApi* | [**listDemos1**](docs/DefaultApi.md#listdemos1) | **GET** /webrobot/api/demo/agentic/list | 
*DefaultApi* | [**listExecutions**](docs/DefaultApi.md#listexecutions) | **GET** /webrobot/api/agentic/executions | 
*DefaultApi* | [**listInvestors**](docs/DefaultApi.md#listinvestors) | **GET** /webrobot/api/investor-onboarding/investors | 
*DefaultApi* | [**listJobs**](docs/DefaultApi.md#listjobs) | **GET** /webrobot/api/ai-providers/jobs | 
*DefaultApi* | [**listMcpServers**](docs/DefaultApi.md#listmcpservers) | **GET** /webrobot/api/agentic/mcp-servers | 
*DefaultApi* | [**listMyAdapters**](docs/DefaultApi.md#listmyadapters) | **GET** /webrobot/api/admin/cloud-adapters/mine | 
*DefaultApi* | [**listMyHfDatasets**](docs/DefaultApi.md#listmyhfdatasets) | **GET** /webrobot/api/ai-providers/providers/huggingface/datasets | 
*DefaultApi* | [**listMyHfModels**](docs/DefaultApi.md#listmyhfmodels) | **GET** /webrobot/api/ai-providers/providers/huggingface/models | 
*DefaultApi* | [**listNetworkNodes**](docs/DefaultApi.md#listnetworknodes) | **GET** /webrobot/api/byoc/hard-clusters/{id}/network-nodes | 
*DefaultApi* | [**listNodes**](docs/DefaultApi.md#listnodes) | **GET** /webrobot/api/byoc/hard-clusters/{id}/nodes | 
*DefaultApi* | [**listOrganizations**](docs/DefaultApi.md#listorganizations) | **GET** /webrobot/api/auth/organizations | 
*DefaultApi* | [**listPayouts**](docs/DefaultApi.md#listpayouts) | **GET** /webrobot/api/admin/marketplace-billing/payouts | 
*DefaultApi* | [**listPipelines**](docs/DefaultApi.md#listpipelines) | **GET** /webrobot/api/public/marketplace/pipelines | 
*DefaultApi* | [**listPlugins**](docs/DefaultApi.md#listplugins) | **GET** /webrobot/api/admin/plugins | 
*DefaultApi* | [**listProfiles**](docs/DefaultApi.md#listprofiles) | **GET** /webrobot/api/agentic/profiles | 
*DefaultApi* | [**listProviders**](docs/DefaultApi.md#listproviders) | **GET** /webrobot/api/llm/providers | 
*DefaultApi* | [**listRefundRequests**](docs/DefaultApi.md#listrefundrequests) | **GET** /webrobot/api/public/refunds | 
*DefaultApi* | [**listRevenueShare**](docs/DefaultApi.md#listrevenueshare) | **GET** /webrobot/api/admin/agency-billing/revenue-share | 
*DefaultApi* | [**listRounds**](docs/DefaultApi.md#listrounds) | **GET** /webrobot/api/investor-onboarding/rounds | 
*DefaultApi* | [**listSocialAutomations**](docs/DefaultApi.md#listsocialautomations) | **GET** /webrobot/api/social/automations | 
*DefaultApi* | [**listSocialChatMessages**](docs/DefaultApi.md#listsocialchatmessages) | **GET** /webrobot/api/social/chatbots/{id}/messages | 
*DefaultApi* | [**listSocialChatbots**](docs/DefaultApi.md#listsocialchatbots) | **GET** /webrobot/api/social/chatbots | 
*DefaultApi* | [**listSocialConnections**](docs/DefaultApi.md#listsocialconnections) | **GET** /webrobot/api/social/connections | 
*DefaultApi* | [**listSocialContacts**](docs/DefaultApi.md#listsocialcontacts) | **GET** /webrobot/api/social/contacts | 
*DefaultApi* | [**listSocialInteractions**](docs/DefaultApi.md#listsocialinteractions) | **GET** /webrobot/api/social/interactions | 
*DefaultApi* | [**listSocialMedia**](docs/DefaultApi.md#listsocialmedia) | **GET** /webrobot/api/social/media | 
*DefaultApi* | [**listSocialPlatforms**](docs/DefaultApi.md#listsocialplatforms) | **GET** /webrobot/api/social/platforms | 
*DefaultApi* | [**listSocialPosts**](docs/DefaultApi.md#listsocialposts) | **GET** /webrobot/api/social/posts | 
*DefaultApi* | [**listSources**](docs/DefaultApi.md#listsources) | **GET** /webrobot/api/catalog/sources | 
*DefaultApi* | [**listStages**](docs/DefaultApi.md#liststages) | **GET** /webrobot/api/catalog/stages | 
*DefaultApi* | [**listStages1**](docs/DefaultApi.md#liststages1) | **GET** /webrobot/api/manifest/stages | 
*DefaultApi* | [**listTables**](docs/DefaultApi.md#listtables) | **GET** /webrobot/api/datasets/query/tables | 
*DefaultApi* | [**listTriggers**](docs/DefaultApi.md#listtriggers) | **GET** /webrobot/api/agentic/triggers | 
*DefaultApi* | [**lockAgent**](docs/DefaultApi.md#lockagent) | **POST** /webrobot/api/agents/lock/{agentId} | 
*DefaultApi* | [**log**](docs/DefaultApi.md#log) | **GET** /webrobot/api/trading/backtests/{id}/logs | 
*DefaultApi* | [**login**](docs/DefaultApi.md#login) | **POST** /webrobot/api/auth/login | 
*DefaultApi* | [**machineQuote**](docs/DefaultApi.md#machinequote) | **GET** /webrobot/api/tenant-chat/machine/quote | 
*DefaultApi* | [**markClaudeDirectory**](docs/DefaultApi.md#markclaudedirectory) | **POST** /webrobot/api/auth/me/claude-directory | 
*DefaultApi* | [**markFailed**](docs/DefaultApi.md#markfailed) | **POST** /webrobot/api/admin/marketplace-billing/charges/by-invoice/{invoiceId}/mark-failed | 
*DefaultApi* | [**markFunds**](docs/DefaultApi.md#markfunds) | **POST** /webrobot/api/investor-onboarding/investors/{id}/funds | 
*DefaultApi* | [**markKyc**](docs/DefaultApi.md#markkyc) | **POST** /webrobot/api/investor-onboarding/investors/{id}/kyc | 
*DefaultApi* | [**markPaid**](docs/DefaultApi.md#markpaid) | **POST** /webrobot/api/admin/marketplace-billing/charges/by-invoice/{invoiceId}/mark-paid | 
*DefaultApi* | [**markSocialContactsSynced**](docs/DefaultApi.md#marksocialcontactssynced) | **POST** /webrobot/api/social/contacts/synced | 
*DefaultApi* | [**markZombieTasks**](docs/DefaultApi.md#markzombietasks) | **POST** /webrobot/api/projects/admin/tasks/mark-zombies | 
*DefaultApi* | [**marketplaceMaterialized**](docs/DefaultApi.md#marketplacematerialized) | **POST** /webrobot/api/byoc/hard-clusters/marketplace/materialized | 
*DefaultApi* | [**marketplacePending**](docs/DefaultApi.md#marketplacepending) | **POST** /webrobot/api/byoc/hard-clusters/marketplace/pending | 
*DefaultApi* | [**mcpToken**](docs/DefaultApi.md#mcptoken) | **GET** /webrobot/api/vertical-apps/{slug}/mcp-token | 
*DefaultApi* | [**me**](docs/DefaultApi.md#me) | **POST** /webrobot/api/public/investor-relations/me | 
*DefaultApi* | [**media**](docs/DefaultApi.md#media) | **GET** /webrobot/api/public/blog/media/{file} | 
*DefaultApi* | [**meeting**](docs/DefaultApi.md#meeting) | **POST** /webrobot/api/investor-relations/threads/{id}/meeting | 
*DefaultApi* | [**meeting1**](docs/DefaultApi.md#meeting1) | **POST** /webrobot/api/public/investor-relations/meeting | 
*DefaultApi* | [**members**](docs/DefaultApi.md#members) | **GET** /webrobot/api/investor-relations/members | 
*DefaultApi* | [**mfaChallenge**](docs/DefaultApi.md#mfachallenge) | **POST** /webrobot/api/auth/mfa/challenge | 
*DefaultApi* | [**mfaConfirmEnroll**](docs/DefaultApi.md#mfaconfirmenroll) | **POST** /webrobot/api/auth/mfa/confirm-enroll | 
*DefaultApi* | [**mfaDisable**](docs/DefaultApi.md#mfadisable) | **POST** /webrobot/api/auth/mfa/disable | 
*DefaultApi* | [**mfaEnroll**](docs/DefaultApi.md#mfaenroll) | **POST** /webrobot/api/auth/mfa/enroll | 
*DefaultApi* | [**mfaStatus**](docs/DefaultApi.md#mfastatus) | **GET** /webrobot/api/auth/mfa/status | 
*DefaultApi* | [**mie**](docs/DefaultApi.md#mie) | **GET** /webrobot/api/runtimes/mine | 
*DefaultApi* | [**mine**](docs/DefaultApi.md#mine) | **GET** /webrobot/api/agentic/marketplace/listings/mine | 
*DefaultApi* | [**mine1**](docs/DefaultApi.md#mine1) | **GET** /webrobot/api/byoc/hard-clusters/mine | 
*DefaultApi* | [**mint**](docs/DefaultApi.md#mint) | **POST** /webrobot/api/marketplace/clone-token | 
*DefaultApi* | [**models**](docs/DefaultApi.md#models) | **GET** /webrobot/api/llm-broker/v1/models | 
*DefaultApi* | [**myByocTrial**](docs/DefaultApi.md#mybyoctrial) | **GET** /webrobot/api/billing/byoc-trial/mine | 
*DefaultApi* | [**newThread**](docs/DefaultApi.md#newthread) | **POST** /webrobot/api/public/investor-relations/new-thread | 
*DefaultApi* | [**nextSocialSlots**](docs/DefaultApi.md#nextsocialslots) | **GET** /webrobot/api/social/connections/{id}/slots | 
*DefaultApi* | [**offerByocTrial**](docs/DefaultApi.md#offerbyoctrial) | **POST** /webrobot/api/billing/byoc-trial/offers | 
*DefaultApi* | [**options**](docs/DefaultApi.md#options) | **GET** /webrobot/api/llm-gateway/options | 
*DefaultApi* | [**orgMessageOrganizations**](docs/DefaultApi.md#orgmessageorganizations) | **GET** /webrobot/api/org-messages/organizations | 
*DefaultApi* | [**orgMessageThread**](docs/DefaultApi.md#orgmessagethread) | **GET** /webrobot/api/org-messages/threads/{id} | 
*DefaultApi* | [**orgMessageThreads**](docs/DefaultApi.md#orgmessagethreads) | **GET** /webrobot/api/org-messages/threads | 
*DefaultApi* | [**orgMessagesUnread**](docs/DefaultApi.md#orgmessagesunread) | **GET** /webrobot/api/org-messages/unread | 
*DefaultApi* | [**packs**](docs/DefaultApi.md#packs) | **GET** /webrobot/api/credits/packs | 
*DefaultApi* | [**patch**](docs/DefaultApi.md#patch) | **PATCH** /webrobot/api/data/{collection}/{id} | 
*DefaultApi* | [**pauseAgenticSchedule**](docs/DefaultApi.md#pauseagenticschedule) | **POST** /webrobot/api/agentic/schedule/{name}/pause | 
*DefaultApi* | [**pdf**](docs/DefaultApi.md#pdf) | **GET** /webrobot/api/cap-table/certificates/{id}/pdf | 
*DefaultApi* | [**pipelineDraftDelete**](docs/DefaultApi.md#pipelinedraftdelete) | **DELETE** /webrobot/api/tenant/pipeline-draft | 
*DefaultApi* | [**pipelineDraftGet**](docs/DefaultApi.md#pipelinedraftget) | **GET** /webrobot/api/tenant/pipeline-draft | 
*DefaultApi* | [**pipelineDraftPut**](docs/DefaultApi.md#pipelinedraftput) | **PUT** /webrobot/api/tenant/pipeline-draft | 
*DefaultApi* | [**portafoglio**](docs/DefaultApi.md#portafoglio) | **GET** /webrobot/api/trading/bots/{id}/portfolio | 
*DefaultApi* | [**post**](docs/DefaultApi.md#post) | **POST** /webrobot/api/investor-relations/threads/{id}/messages | 
*DefaultApi* | [**post1**](docs/DefaultApi.md#post1) | **POST** /webrobot/api/public/investor-relations/post | 
*DefaultApi* | [**probeAdapter**](docs/DefaultApi.md#probeadapter) | **POST** /webrobot/api/admin/cloud-adapters/{providerKey}/probe | 
*DefaultApi* | [**processYamlExtensions**](docs/DefaultApi.md#processyamlextensions) | **POST** /webrobot/api/python-extensions/process-yaml | 
*DefaultApi* | [**profileVersions**](docs/DefaultApi.md#profileversions) | **GET** /webrobot/api/agentic/profiles/{id}/versions | 
*DefaultApi* | [**promoteByocTrial**](docs/DefaultApi.md#promotebyoctrial) | **POST** /webrobot/api/billing/byoc-trial/offers/{id}/promote | 
*DefaultApi* | [**provision**](docs/DefaultApi.md#provision) | **POST** /webrobot/api/byoc/hard-clusters/{id}/provision | 
*DefaultApi* | [**provisionStatus**](docs/DefaultApi.md#provisionstatus) | **GET** /webrobot/api/byoc/hard-clusters/{id}/provision-status | 
*DefaultApi* | [**proxyHealth**](docs/DefaultApi.md#proxyhealth) | **GET** /webrobot/api/agentic/proxy-health | 
*DefaultApi* | [**publish**](docs/DefaultApi.md#publish) | **POST** /webrobot/api/agentic/marketplace/listings | 
*DefaultApi* | [**publish1**](docs/DefaultApi.md#publish1) | **POST** /webrobot/api/vertical-apps/{slug}/publish | 
*DefaultApi* | [**publishDataset**](docs/DefaultApi.md#publishdataset) | **POST** /webrobot/api/ai-providers/providers/huggingface/datasets/publish | 
*DefaultApi* | [**publishModel**](docs/DefaultApi.md#publishmodel) | **POST** /webrobot/api/ai-providers/providers/huggingface/models/publish | 
*DefaultApi* | [**publishSocialPostNow**](docs/DefaultApi.md#publishsocialpostnow) | **POST** /webrobot/api/social/posts/{id}/publish-now | 
*DefaultApi* | [**putDraft**](docs/DefaultApi.md#putdraft) | **PUT** /webrobot/api/vertical-apps/{slug}/draft | 
*DefaultApi* | [**putTourState**](docs/DefaultApi.md#puttourstate) | **PUT** /webrobot/api/auth/me/tour | 
*DefaultApi* | [**query**](docs/DefaultApi.md#query) | **POST** /webrobot/api/rag/query | 
*DefaultApi* | [**queryDatasetByTask**](docs/DefaultApi.md#querydatasetbytask) | **POST** /webrobot/api/datasets/query/task/{taskId} | 
*DefaultApi* | [**queryImages**](docs/DefaultApi.md#queryimages) | **POST** /webrobot/api/ean-image-sourcing/{country}/query | 
*DefaultApi* | [**ragQuery**](docs/DefaultApi.md#ragquery) | **POST** /webrobot/api/demo/rag/query | 
*DefaultApi* | [**ragQuery1**](docs/DefaultApi.md#ragquery1) | **POST** /webrobot/api/tenant/rag/query | 
*DefaultApi* | [**ragStatus**](docs/DefaultApi.md#ragstatus) | **GET** /webrobot/api/demo/rag/status | 
*DefaultApi* | [**ragStatus1**](docs/DefaultApi.md#ragstatus1) | **GET** /webrobot/api/tenant/rag/status | 
*DefaultApi* | [**reactivate**](docs/DefaultApi.md#reactivate) | **POST** /webrobot/api/byoc/hard-clusters/{id}/reactivate | 
*DefaultApi* | [**reconcile**](docs/DefaultApi.md#reconcile) | **POST** /webrobot/api/sentiment/reconcile | 
*DefaultApi* | [**refreshOrganizationsBillingStatus**](docs/DefaultApi.md#refreshorganizationsbillingstatus) | **POST** /webrobot/api/auth/organizations/billing/refresh | 
*DefaultApi* | [**refund**](docs/DefaultApi.md#refund) | **POST** /webrobot/api/admin/marketplace-billing/charges/{id}/refund | 
*DefaultApi* | [**register**](docs/DefaultApi.md#register) | **POST** /webrobot/api/oauth/register | 
*DefaultApi* | [**registerPlugin**](docs/DefaultApi.md#registerplugin) | **POST** /webrobot/api/admin/plugin-installations | 
*DefaultApi* | [**registerPythonExtension**](docs/DefaultApi.md#registerpythonextension) | **POST** /webrobot/api/python-extensions/python-extensions/register | 
*DefaultApi* | [**registerRemote**](docs/DefaultApi.md#registerremote) | **POST** /webrobot/api/demo/wizard/register-remote | 
*DefaultApi* | [**registerRemote1**](docs/DefaultApi.md#registerremote1) | **POST** /webrobot/api/tenant/wizard/register-remote | 
*DefaultApi* | [**registraEventi**](docs/DefaultApi.md#registraeventi) | **POST** /webrobot/api/trading/bots/{id}/events | 
*DefaultApi* | [**rejectAccessRequest**](docs/DefaultApi.md#rejectaccessrequest) | **POST** /webrobot/api/investor-relations/access-requests/{id}/reject | 
*DefaultApi* | [**rejectBundle**](docs/DefaultApi.md#rejectbundle) | **POST** /webrobot/api/admin/bundles/{id}/reject | 
*DefaultApi* | [**rejectRefundRequest**](docs/DefaultApi.md#rejectrefundrequest) | **POST** /webrobot/api/refunds/{id}/reject | 
*DefaultApi* | [**releaseEvent**](docs/DefaultApi.md#releaseevent) | **POST** /webrobot/api/billing-sync/events/{eventId}/release | 
*DefaultApi* | [**reload**](docs/DefaultApi.md#reload) | **POST** /webrobot/api/tenant-chat/{tenantId}/reload | 
*DefaultApi* | [**reloadChat**](docs/DefaultApi.md#reloadchat) | **POST** /webrobot/api/agentic/chat/reload | 
*DefaultApi* | [**reloadPipelines**](docs/DefaultApi.md#reloadpipelines) | **POST** /webrobot/api/demo/reload-pipelines | 
*DefaultApi* | [**reloadPipelines1**](docs/DefaultApi.md#reloadpipelines1) | **POST** /webrobot/api/tenant/reload-pipelines | 
*DefaultApi* | [**reloadPlugins**](docs/DefaultApi.md#reloadplugins) | **POST** /webrobot/api/admin/plugin-installations/reload | 
*DefaultApi* | [**remove**](docs/DefaultApi.md#remove) | **DELETE** /webrobot/api/byoc/hard-clusters/{id} | 
*DefaultApi* | [**remove1**](docs/DefaultApi.md#remove1) | **DELETE** /webrobot/api/byoc/stacks/{id} | 
*DefaultApi* | [**removeJobFromProject**](docs/DefaultApi.md#removejobfromproject) | **DELETE** /webrobot/api/projects/id/{projectId}/jobs/{jobId} | 
*DefaultApi* | [**replyOrgMessage**](docs/DefaultApi.md#replyorgmessage) | **POST** /webrobot/api/org-messages/threads/{id}/messages | 
*DefaultApi* | [**replySocialInteraction**](docs/DefaultApi.md#replysocialinteraction) | **POST** /webrobot/api/social/interactions/{id}/reply | 
*DefaultApi* | [**report**](docs/DefaultApi.md#report) | **POST** /webrobot/api/proxy-usage | 
*DefaultApi* | [**reportHealth**](docs/DefaultApi.md#reporthealth) | **POST** /webrobot/api/admin/cloud-adapters/{providerKey}/health | 
*DefaultApi* | [**requestAccess**](docs/DefaultApi.md#requestaccess) | **POST** /webrobot/api/public/investor-relations/request-access | 
*DefaultApi* | [**requestLink**](docs/DefaultApi.md#requestlink) | **POST** /webrobot/api/public/investor-relations/request-link | 
*DefaultApi* | [**rescheduleEvents**](docs/DefaultApi.md#rescheduleevents) | **POST** /webrobot/api/streaming/reschedule-events | 
*DefaultApi* | [**resendUserInvite**](docs/DefaultApi.md#resenduserinvite) | **POST** /webrobot/api/auth/user-invites/{id}/resend | 
*DefaultApi* | [**resetMfa**](docs/DefaultApi.md#resetmfa) | **POST** /webrobot/api/auth/users/{id}/mfa/reset | 
*DefaultApi* | [**resetPassword**](docs/DefaultApi.md#resetpassword) | **POST** /webrobot/api/auth/reset-password | 
*DefaultApi* | [**resolve**](docs/DefaultApi.md#resolve) | **GET** /webrobot/api/vertical-apps/runtime/resolve | 
*DefaultApi* | [**resolveBranding**](docs/DefaultApi.md#resolvebranding) | **GET** /webrobot/api/auth/branding/resolve | 
*DefaultApi* | [**resolveCaptchaNotification**](docs/DefaultApi.md#resolvecaptchanotification) | **POST** /webrobot/api/demo/notifications/captcha/{id}/resolve | 
*DefaultApi* | [**resolveCaptchaNotification1**](docs/DefaultApi.md#resolvecaptchanotification1) | **POST** /webrobot/api/tenant/notifications/captcha/{id}/resolve | 
*DefaultApi* | [**resolveMarketplaceRecipe**](docs/DefaultApi.md#resolvemarketplacerecipe) | **POST** /webrobot/api/byoc/hard-clusters/marketplace/resolve | 
*DefaultApi* | [**resolveOrganization**](docs/DefaultApi.md#resolveorganization) | **GET** /webrobot/api/billing-sync/organization | 
*DefaultApi* | [**resolveReferralCode**](docs/DefaultApi.md#resolvereferralcode) | **GET** /webrobot/api/billing/plans/referral/{code} | 
*DefaultApi* | [**result**](docs/DefaultApi.md#result) | **GET** /webrobot/api/hpc/sessions/{credentialId}/executions/{executionId}/result | 
*DefaultApi* | [**resumeAgenticSchedule**](docs/DefaultApi.md#resumeagenticschedule) | **POST** /webrobot/api/agentic/schedule/{name}/resume | 
*DefaultApi* | [**revocaLicenzaOrganizzazione**](docs/DefaultApi.md#revocalicenzaorganizzazione) | **POST** /webrobot/api/byoc/hard-clusters/licenses/organizations/{orgId}/revoke | 
*DefaultApi* | [**revocaNodoOrganizzazione**](docs/DefaultApi.md#revocanodoorganizzazione) | **POST** /webrobot/api/byoc/hard-clusters/licenses/organizations/{orgId}/nodes/{node}/revoke | 
*DefaultApi* | [**revoke**](docs/DefaultApi.md#revoke) | **POST** /webrobot/api/byoc/hard-clusters/{id}/revoke | 
*DefaultApi* | [**revoke1**](docs/DefaultApi.md#revoke1) | **POST** /webrobot/api/oauth/revoke | 
*DefaultApi* | [**revokeJoinKey**](docs/DefaultApi.md#revokejoinkey) | **POST** /webrobot/api/byoc/hard-clusters/{id}/join-key/revoke | 
*DefaultApi* | [**revokeNode**](docs/DefaultApi.md#revokenode) | **POST** /webrobot/api/byoc/hard-clusters/{id}/nodes/{node}/revoke | 
*DefaultApi* | [**revokedTenants**](docs/DefaultApi.md#revokedtenants) | **GET** /webrobot/api/byoc/hard-clusters/revoked-tenants | 
*DefaultApi* | [**riattivaLicenzaOrganizzazione**](docs/DefaultApi.md#riattivalicenzaorganizzazione) | **POST** /webrobot/api/byoc/hard-clusters/licenses/organizations/{orgId}/reactivate | 
*DefaultApi* | [**riavvia**](docs/DefaultApi.md#riavvia) | **POST** /webrobot/api/trading/bots/{id}/start | 
*DefaultApi* | [**richiedi**](docs/DefaultApi.md#richiedi) | **POST** /webrobot/api/runtimes/request | 
*DefaultApi* | [**riporta**](docs/DefaultApi.md#riporta) | **POST** /webrobot/api/trading/bots/{id}/report | 
*DefaultApi* | [**roles**](docs/DefaultApi.md#roles) | **GET** /webrobot/api/auth/roles | 
*DefaultApi* | [**rollup**](docs/DefaultApi.md#rollup) | **POST** /webrobot/api/admin/stage-usage/rollup | 
*DefaultApi* | [**rotateSecret**](docs/DefaultApi.md#rotatesecret) | **POST** /webrobot/api/byoc/hard-clusters/{id}/rotate-secret | 
*DefaultApi* | [**runCharges**](docs/DefaultApi.md#runcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-charges | 
*DefaultApi* | [**runDemo**](docs/DefaultApi.md#rundemo) | **POST** /webrobot/api/demo/agentic/run/{profile-name} | 
*DefaultApi* | [**runHealthCheck**](docs/DefaultApi.md#runhealthcheck) | **POST** /webrobot/api/admin/cloud-adapters/run-health-check | 
*DefaultApi* | [**runOrchestrationCharges**](docs/DefaultApi.md#runorchestrationcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-orchestration-charges | 
*DefaultApi* | [**runPayouts**](docs/DefaultApi.md#runpayouts) | **POST** /webrobot/api/admin/marketplace-billing/run-payouts | 
*DefaultApi* | [**runProviderEndpointCharges**](docs/DefaultApi.md#runproviderendpointcharges) | **POST** /webrobot/api/admin/marketplace-billing/run-provider-endpoint-charges | 
*DefaultApi* | [**runRevenueShare**](docs/DefaultApi.md#runrevenueshare) | **POST** /webrobot/api/admin/agency-billing/run-revenue-share | 
*DefaultApi* | [**runnerToken**](docs/DefaultApi.md#runnertoken) | **POST** /webrobot/api/agentic/{eid}/runner-token | 
*DefaultApi* | [**runpodInferenceStatus**](docs/DefaultApi.md#runpodinferencestatus) | **GET** /webrobot/api/ai-providers/providers/runpod/inference/{jobId} | 
*DefaultApi* | [**runpodPrepareStatus**](docs/DefaultApi.md#runpodpreparestatus) | **GET** /webrobot/api/ai-providers/providers/runpod/prepare/{jobId} | 
*DefaultApi* | [**runtime**](docs/DefaultApi.md#runtime) | **GET** /webrobot/api/strategies/runtime | 
*DefaultApi* | [**runtimeList**](docs/DefaultApi.md#runtimelist) | **GET** /webrobot/api/vertical-apps/runtime/list | 
*DefaultApi* | [**save**](docs/DefaultApi.md#save) | **PUT** /webrobot/api/admin/platform-autoscaler/config | 
*DefaultApi* | [**saveGeneratedPipeline**](docs/DefaultApi.md#savegeneratedpipeline) | **POST** /webrobot/api/demo/save-generated-pipeline | 
*DefaultApi* | [**saveGeneratedPipeline1**](docs/DefaultApi.md#savegeneratedpipeline1) | **POST** /webrobot/api/tenant/save-generated-pipeline | 
*DefaultApi* | [**scanSweep**](docs/DefaultApi.md#scansweep) | **POST** /webrobot/api/admin/bundles/scan-sweep | 
*DefaultApi* | [**scarica**](docs/DefaultApi.md#scarica) | **GET** /webrobot/api/runtimes/download/{token} | 
*DefaultApi* | [**scheduleAgentic**](docs/DefaultApi.md#scheduleagentic) | **POST** /webrobot/api/agentic/schedule | 
*DefaultApi* | [**scheduleJob**](docs/DefaultApi.md#schedulejob) | **POST** /webrobot/api/ean-image-sourcing/{country}/schedule | 
*DefaultApi* | [**scheduleOrgMessageMeeting**](docs/DefaultApi.md#scheduleorgmessagemeeting) | **POST** /webrobot/api/org-messages/threads/{id}/meeting | 
*DefaultApi* | [**securityCheckPythonTransform**](docs/DefaultApi.md#securitycheckpythontransform) | **POST** /webrobot/api/demo/wizard/security-check-python-transform | 
*DefaultApi* | [**securityCheckPythonTransform1**](docs/DefaultApi.md#securitycheckpythontransform1) | **POST** /webrobot/api/tenant/wizard/security-check-python-transform | 
*DefaultApi* | [**select**](docs/DefaultApi.md#select) | **PUT** /webrobot/api/vertical-catalog/selection | 
*DefaultApi* | [**selectorCacheGet**](docs/DefaultApi.md#selectorcacheget) | **GET** /webrobot/api/demo/selector-cache | 
*DefaultApi* | [**selectorCacheGet1**](docs/DefaultApi.md#selectorcacheget1) | **GET** /webrobot/api/tenant/selector-cache | 
*DefaultApi* | [**selectorCachePut**](docs/DefaultApi.md#selectorcacheput) | **POST** /webrobot/api/demo/selector-cache | 
*DefaultApi* | [**selectorCachePut1**](docs/DefaultApi.md#selectorcacheput1) | **POST** /webrobot/api/tenant/selector-cache | 
*DefaultApi* | [**send**](docs/DefaultApi.md#send) | **POST** /webrobot/api/email/send | 
*DefaultApi* | [**serve**](docs/DefaultApi.md#serve) | **POST** /webrobot/api/llm-gateway/deployments | 
*DefaultApi* | [**serveDemoApp**](docs/DefaultApi.md#servedemoapp) | **GET** /webrobot/api/demo/app | 
*DefaultApi* | [**serveLogo**](docs/DefaultApi.md#servelogo) | **GET** /webrobot/api/public/branding/logo/{orgId} | 
*DefaultApi* | [**serveStaticFile**](docs/DefaultApi.md#servestaticfile) | **GET** /webrobot/api/demo/app/{filename} | 
*DefaultApi* | [**setAgenticProfileLink**](docs/DefaultApi.md#setagenticprofilelink) | **PUT** /webrobot/api/agents/{agentId}/agentic-profile | 
*DefaultApi* | [**setEndCustomer**](docs/DefaultApi.md#setendcustomer) | **PUT** /webrobot/api/projects/id/{projectId}/end-customer | 
*DefaultApi* | [**setHfRepoVisibility**](docs/DefaultApi.md#sethfrepovisibility) | **PUT** /webrobot/api/ai-providers/providers/huggingface/{type}/{owner}/{repo}/visibility | 
*DefaultApi* | [**setManagingAgency**](docs/DefaultApi.md#setmanagingagency) | **POST** /webrobot/api/auth/organizations/{id}/managing-agency | 
*DefaultApi* | [**setMcpProEnabled**](docs/DefaultApi.md#setmcpproenabled) | **PUT** /webrobot/api/auth/organizations/{id}/mcp-pro | 
*DefaultApi* | [**setOrgConnectAccount**](docs/DefaultApi.md#setorgconnectaccount) | **PUT** /webrobot/api/auth/organizations/{id}/connect-account | 
*DefaultApi* | [**setProjectSchedule**](docs/DefaultApi.md#setprojectschedule) | **PUT** /webrobot/api/projects/id/{projectId}/schedule | 
*DefaultApi* | [**setTenantServiceMode**](docs/DefaultApi.md#settenantservicemode) | **POST** /webrobot/api/auth/organizations/{id}/service-mode | 
*DefaultApi* | [**sign**](docs/DefaultApi.md#sign) | **POST** /webrobot/api/public/investor-onboarding/sign | 
*DefaultApi* | [**socialLeadAds**](docs/DefaultApi.md#socialleadads) | **POST** /webrobot/api/social/connections/{id}/lead-ads | 
*DefaultApi* | [**socialMediaUploadUrl**](docs/DefaultApi.md#socialmediauploadurl) | **POST** /webrobot/api/social/media/upload-url | 
*DefaultApi* | [**start**](docs/DefaultApi.md#start) | **POST** /webrobot/api/agentic/start | 
*DefaultApi* | [**start1**](docs/DefaultApi.md#start1) | **POST** /webrobot/api/fine-tuning/{id}/start | 
*DefaultApi* | [**startExportAll**](docs/DefaultApi.md#startexportall) | **GET** /webrobot/api/package/export/all | 
*DefaultApi* | [**startExportOrganization**](docs/DefaultApi.md#startexportorganization) | **GET** /webrobot/api/package/export/organization/{organizationId} | 
*DefaultApi* | [**startExportOrganizationWithOptions**](docs/DefaultApi.md#startexportorganizationwithoptions) | **POST** /webrobot/api/package/export/organization/{organizationId} | 
*DefaultApi* | [**startExportProject**](docs/DefaultApi.md#startexportproject) | **GET** /webrobot/api/package/export/id/{projectId} | 
*DefaultApi* | [**startImportAll**](docs/DefaultApi.md#startimportall) | **GET** /webrobot/api/package/import/all | 
*DefaultApi* | [**startImportAllWithOptions**](docs/DefaultApi.md#startimportallwithoptions) | **POST** /webrobot/api/package/import/all | 
*DefaultApi* | [**startImportOrganization**](docs/DefaultApi.md#startimportorganization) | **GET** /webrobot/api/package/import/organization/{organizationId} | 
*DefaultApi* | [**startImportOrganizationWithOptions**](docs/DefaultApi.md#startimportorganizationwithoptions) | **POST** /webrobot/api/package/import/organization/{organizationId} | 
*DefaultApi* | [**startImportProject**](docs/DefaultApi.md#startimportproject) | **GET** /webrobot/api/package/import/id/{projectId} | 
*DefaultApi* | [**startImportProjectWithOptions**](docs/DefaultApi.md#startimportprojectwithoptions) | **POST** /webrobot/api/package/import/id/{projectId} | 
*DefaultApi* | [**startInference**](docs/DefaultApi.md#startinference) | **POST** /webrobot/api/ai-providers/providers/eurohpc/inference | 
*DefaultApi* | [**startRunpodInference**](docs/DefaultApi.md#startrunpodinference) | **POST** /webrobot/api/ai-providers/providers/runpod/inference | 
*DefaultApi* | [**startRunpodPrepare**](docs/DefaultApi.md#startrunpodprepare) | **POST** /webrobot/api/ai-providers/providers/runpod/prepare | 
*DefaultApi* | [**startSocialOAuth**](docs/DefaultApi.md#startsocialoauth) | **POST** /webrobot/api/social/connections/oauth/start | 
*DefaultApi* | [**startTask**](docs/DefaultApi.md#starttask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/start | 
*DefaultApi* | [**startTraining**](docs/DefaultApi.md#starttraining) | **POST** /webrobot/api/ai-providers/providers/{provider}/training | 
*DefaultApi* | [**stats**](docs/DefaultApi.md#stats) | **GET** /webrobot/api/bugs/stats | 
*DefaultApi* | [**status**](docs/DefaultApi.md#status) | **GET** /webrobot/api/agentic/{eid} | 
*DefaultApi* | [**status1**](docs/DefaultApi.md#status1) | **GET** /webrobot/api/hpc/sessions/{credentialId} | 
*DefaultApi* | [**status2**](docs/DefaultApi.md#status2) | **GET** /webrobot/api/rag/status | 
*DefaultApi* | [**stop**](docs/DefaultApi.md#stop) | **DELETE** /webrobot/api/llm-gateway/deployments/{executionId} | 
*DefaultApi* | [**stopJob**](docs/DefaultApi.md#stopjob) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/stop | 
*DefaultApi* | [**stopTask**](docs/DefaultApi.md#stoptask) | **POST** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId}/stop | 
*DefaultApi* | [**storage**](docs/DefaultApi.md#storage) | **GET** /webrobot/api/credits/storage | 
*DefaultApi* | [**storageRoutes**](docs/DefaultApi.md#storageroutes) | **GET** /webrobot/api/cloud-credentials/storage-routes | 
*DefaultApi* | [**strumentiConsentiti**](docs/DefaultApi.md#strumenticonsentiti) | **GET** /webrobot/api/trading/bots/allowed | 
*DefaultApi* | [**submit**](docs/DefaultApi.md#submit) | **POST** /webrobot/api/bugs | 
*DefaultApi* | [**submitAnswer**](docs/DefaultApi.md#submitanswer) | **POST** /webrobot/api/demo/hitl/{id}/answer | 
*DefaultApi* | [**suggestStages**](docs/DefaultApi.md#suggeststages) | **POST** /webrobot/api/demo/wizard/suggest | 
*DefaultApi* | [**suggestStages1**](docs/DefaultApi.md#suggeststages1) | **POST** /webrobot/api/tenant/wizard/suggest | 
*DefaultApi* | [**summary**](docs/DefaultApi.md#summary) | **GET** /webrobot/api/cap-table/summary | 
*DefaultApi* | [**syncPlanToStripe**](docs/DefaultApi.md#syncplantostripe) | **POST** /webrobot/api/billing/plans/{id}/stripe-sync | 
*DefaultApi* | [**syncSocialPost**](docs/DefaultApi.md#syncsocialpost) | **POST** /webrobot/api/social/posts/{id}/sync | 
*DefaultApi* | [**test**](docs/DefaultApi.md#test) | **GET** /webrobot/api/categories/test | 
*DefaultApi* | [**test1**](docs/DefaultApi.md#test1) | **GET** /webrobot/api/projects/test | 
*DefaultApi* | [**testCloudCredential**](docs/DefaultApi.md#testcloudcredential) | **POST** /webrobot/api/cloud-credentials/test | 
*DefaultApi* | [**testSocialAutomation**](docs/DefaultApi.md#testsocialautomation) | **POST** /webrobot/api/social/automations/{id}/test | 
*DefaultApi* | [**testSocialConnection**](docs/DefaultApi.md#testsocialconnection) | **POST** /webrobot/api/social/connections/{id}/test | 
*DefaultApi* | [**thread**](docs/DefaultApi.md#thread) | **GET** /webrobot/api/investor-relations/threads/{id} | 
*DefaultApi* | [**thread1**](docs/DefaultApi.md#thread1) | **POST** /webrobot/api/public/investor-relations/thread | 
*DefaultApi* | [**threads**](docs/DefaultApi.md#threads) | **GET** /webrobot/api/investor-relations/threads | 
*DefaultApi* | [**timeseries**](docs/DefaultApi.md#timeseries) | **GET** /webrobot/api/sentiment/timeseries | 
*DefaultApi* | [**token**](docs/DefaultApi.md#token) | **POST** /webrobot/api/llm-gateway/token | 
*DefaultApi* | [**token1**](docs/DefaultApi.md#token1) | **POST** /webrobot/api/oauth/token | 
*DefaultApi* | [**topEntities**](docs/DefaultApi.md#topentities) | **GET** /webrobot/api/sentiment/entities/top | 
*DefaultApi* | [**transfer**](docs/DefaultApi.md#transfer) | **POST** /webrobot/api/vertical-apps/{slug}/transfer | 
*DefaultApi* | [**triage**](docs/DefaultApi.md#triage) | **POST** /webrobot/api/bugs/{id}/triage | 
*DefaultApi* | [**trigger**](docs/DefaultApi.md#trigger) | **POST** /webrobot/api/agentic/trigger | 
*DefaultApi* | [**unassign**](docs/DefaultApi.md#unassign) | **DELETE** /webrobot/api/projects/id/{projectId}/assignees/{userId} | 
*DefaultApi* | [**unassignUserFromOrganization**](docs/DefaultApi.md#unassignuserfromorganization) | **POST** /webrobot/api/auth/organizations/{id}/unassign-user | 
*DefaultApi* | [**update**](docs/DefaultApi.md#update) | **PUT** /webrobot/api/blog/posts/{id} | 
*DefaultApi* | [**update1**](docs/DefaultApi.md#update1) | **PUT** /webrobot/api/byoc/hard-clusters/{id} | 
*DefaultApi* | [**update2**](docs/DefaultApi.md#update2) | **PUT** /webrobot/api/byoc/stacks/{id} | 
*DefaultApi* | [**update3**](docs/DefaultApi.md#update3) | **PUT** /webrobot/api/end-customers/{id} | 
*DefaultApi* | [**update4**](docs/DefaultApi.md#update4) | **PUT** /api/strapi-tables/{table}/{id} | 
*DefaultApi* | [**update5**](docs/DefaultApi.md#update5) | **PUT** /webrobot/api/strategies/{id} | 
*DefaultApi* | [**update6**](docs/DefaultApi.md#update6) | **PUT** /webrobot/api/auth/users/{id} | 
*DefaultApi* | [**updateAdapter**](docs/DefaultApi.md#updateadapter) | **PUT** /webrobot/api/admin/cloud-adapters/{providerKey} | 
*DefaultApi* | [**updateAgent**](docs/DefaultApi.md#updateagent) | **PUT** /webrobot/api/agents/{categoryId}/{agentId} | 
*DefaultApi* | [**updateAgentPythonExtensions**](docs/DefaultApi.md#updateagentpythonextensions) | **POST** /webrobot/api/python-extensions/agents/{agentId}/python-extensions | 
*DefaultApi* | [**updateAnalyticsReport**](docs/DefaultApi.md#updateanalyticsreport) | **PUT** /webrobot/api/analytics/reports/{id} | 
*DefaultApi* | [**updateAssistantSettings**](docs/DefaultApi.md#updateassistantsettings) | **POST** /webrobot/api/investor-relations/assistant | 
*DefaultApi* | [**updateBilling**](docs/DefaultApi.md#updatebilling) | **PUT** /webrobot/api/billing-sync/organization/{id}/billing | 
*DefaultApi* | [**updateBillingPlan**](docs/DefaultApi.md#updatebillingplan) | **PUT** /webrobot/api/billing/plans/{id} | 
*DefaultApi* | [**updateByocSoftPreferences**](docs/DefaultApi.md#updatebyocsoftpreferences) | **PUT** /webrobot/api/auth/organizations/{id}/byoc-soft | 
*DefaultApi* | [**updateCategory**](docs/DefaultApi.md#updatecategory) | **PUT** /webrobot/api/categories/id/{categoryId} | 
*DefaultApi* | [**updateCloudCredential**](docs/DefaultApi.md#updatecloudcredential) | **PUT** /webrobot/api/cloud-credentials/id/{credentialId} | 
*DefaultApi* | [**updateDataset**](docs/DefaultApi.md#updatedataset) | **PUT** /webrobot/api/datasets/{datasetId} | 
*DefaultApi* | [**updateInstallation**](docs/DefaultApi.md#updateinstallation) | **PUT** /webrobot/api/admin/plugin-installations/{id} | 
*DefaultApi* | [**updateJob**](docs/DefaultApi.md#updatejob) | **PUT** /webrobot/api/projects/id/{projectId}/jobs/{jobId} | 
*DefaultApi* | [**updateJobById**](docs/DefaultApi.md#updatejobbyid) | **PUT** /webrobot/api/jobs/{jobId} | 
*DefaultApi* | [**updateMcpServer**](docs/DefaultApi.md#updatemcpserver) | **PUT** /webrobot/api/agentic/mcp-servers/{id} | 
*DefaultApi* | [**updateMember**](docs/DefaultApi.md#updatemember) | **POST** /webrobot/api/investor-relations/members/{id} | 
*DefaultApi* | [**updateOrganization**](docs/DefaultApi.md#updateorganization) | **PUT** /webrobot/api/auth/organizations/{id} | 
*DefaultApi* | [**updateOrganizationBranding**](docs/DefaultApi.md#updateorganizationbranding) | **PUT** /webrobot/api/auth/organizations/{id}/branding | 
*DefaultApi* | [**updateOrganizationPricing**](docs/DefaultApi.md#updateorganizationpricing) | **PUT** /webrobot/api/auth/organizations/{id}/pricing | 
*DefaultApi* | [**updateProfile**](docs/DefaultApi.md#updateprofile) | **PUT** /webrobot/api/agentic/profiles/{id} | 
*DefaultApi* | [**updateProject**](docs/DefaultApi.md#updateproject) | **PUT** /webrobot/api/projects/id/{projectId} | 
*DefaultApi* | [**updatePythonExtension**](docs/DefaultApi.md#updatepythonextension) | **PUT** /webrobot/api/python-extensions/python-extensions/{extensionId} | 
*DefaultApi* | [**updateRound**](docs/DefaultApi.md#updateround) | **PUT** /webrobot/api/investor-onboarding/rounds/{id} | 
*DefaultApi* | [**updateSocialAutomation**](docs/DefaultApi.md#updatesocialautomation) | **PATCH** /webrobot/api/social/automations/{id} | 
*DefaultApi* | [**updateSocialChatbot**](docs/DefaultApi.md#updatesocialchatbot) | **PATCH** /webrobot/api/social/chatbots/{id} | 
*DefaultApi* | [**updateSocialConnection**](docs/DefaultApi.md#updatesocialconnection) | **PATCH** /webrobot/api/social/connections/{id} | 
*DefaultApi* | [**updateSocialInteraction**](docs/DefaultApi.md#updatesocialinteraction) | **PATCH** /webrobot/api/social/interactions/{id} | 
*DefaultApi* | [**updateSocialPost**](docs/DefaultApi.md#updatesocialpost) | **PATCH** /webrobot/api/social/posts/{id} | 
*DefaultApi* | [**updateTask**](docs/DefaultApi.md#updatetask) | **PUT** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/tasks/{taskId} | 
*DefaultApi* | [**updateUserInvite**](docs/DefaultApi.md#updateuserinvite) | **PUT** /webrobot/api/auth/user-invites/{id} | 
*DefaultApi* | [**updateVersion**](docs/DefaultApi.md#updateversion) | **PUT** /webrobot/api/admin/etl-library-versions/id/{id} | 
*DefaultApi* | [**upload**](docs/DefaultApi.md#upload) | **POST** /webrobot/api/blog/media | 
*DefaultApi* | [**uploadCsv**](docs/DefaultApi.md#uploadcsv) | **POST** /webrobot/api/ean-image-sourcing/{country}/upload | 
*DefaultApi* | [**uploadDataset**](docs/DefaultApi.md#uploaddataset) | **POST** /webrobot/api/demo/upload-dataset/{pipeline-name} | 
*DefaultApi* | [**uploadDataset1**](docs/DefaultApi.md#uploaddataset1) | **POST** /webrobot/api/tenant/upload-dataset/{pipeline-name} | 
*DefaultApi* | [**uploadDataset2**](docs/DefaultApi.md#uploaddataset2) | **POST** /webrobot/api/ai-providers/providers/{provider}/datasets | 
*DefaultApi* | [**uploadDatasetFile**](docs/DefaultApi.md#uploaddatasetfile) | **POST** /webrobot/api/datasets/upload | 
*DefaultApi* | [**uploadDatasetJson**](docs/DefaultApi.md#uploaddatasetjson) | **POST** /webrobot/api/datasets/upload-json | 
*DefaultApi* | [**uploadFile**](docs/DefaultApi.md#uploadfile) | **POST** /webrobot/api/package/upload | 
*DefaultApi* | [**uploadLogo**](docs/DefaultApi.md#uploadlogo) | **POST** /webrobot/api/auth/organizations/{id}/logo | 
*DefaultApi* | [**uploadPlugin**](docs/DefaultApi.md#uploadplugin) | **POST** /webrobot/api/admin/plugins/upload | 
*DefaultApi* | [**upsert**](docs/DefaultApi.md#upsert) | **POST** /webrobot/api/catalog/templates | 
*DefaultApi* | [**upsert1**](docs/DefaultApi.md#upsert1) | **POST** /webrobot/api/catalog/sources | 
*DefaultApi* | [**upsert2**](docs/DefaultApi.md#upsert2) | **PUT** /webrobot/api/vertical-catalog/admin/{slug} | 
*DefaultApi* | [**usage**](docs/DefaultApi.md#usage) | **GET** /webrobot/api/credits/usage | 
*DefaultApi* | [**usage1**](docs/DefaultApi.md#usage1) | **GET** /webrobot/api/llm-gateway/usage | 
*DefaultApi* | [**usage2**](docs/DefaultApi.md#usage2) | **POST** /webrobot/api/vertical-apps/runtime/usage | 
*DefaultApi* | [**validate**](docs/DefaultApi.md#validate) | **POST** /webrobot/api/manifest/validate | 
*DefaultApi* | [**validateHetznerToken**](docs/DefaultApi.md#validatehetznertoken) | **POST** /webrobot/api/demo/agentic/byoc/validate-hetzner-token | 
*DefaultApi* | [**validatePythonExtension**](docs/DefaultApi.md#validatepythonextension) | **POST** /webrobot/api/python-extensions/validate | 
*DefaultApi* | [**validatePythonTransform**](docs/DefaultApi.md#validatepythontransform) | **POST** /webrobot/api/demo/wizard/validate-python-transform | 
*DefaultApi* | [**validatePythonTransform1**](docs/DefaultApi.md#validatepythontransform1) | **POST** /webrobot/api/tenant/wizard/validate-python-transform | 
*DefaultApi* | [**vmSizes**](docs/DefaultApi.md#vmsizes) | **GET** /webrobot/api/credits/vm-sizes | 
*DefaultApi* | [**waitForExecution**](docs/DefaultApi.md#waitforexecution) | **GET** /webrobot/api/projects/id/{projectId}/jobs/{jobId}/executions/{executionId}/wait | 
*DefaultApi* | [**webSearch**](docs/DefaultApi.md#websearch) | **GET** /webrobot/api/demo/search | 
*DefaultApi* | [**webSearch1**](docs/DefaultApi.md#websearch1) | **GET** /webrobot/api/tenant/search | 
*DefaultApi* | [**withdraw**](docs/DefaultApi.md#withdraw) | **POST** /webrobot/api/investor-onboarding/investors/{id}/withdraw | 
*DefaultApi* | [**withdrawByocTrial**](docs/DefaultApi.md#withdrawbyoctrial) | **POST** /webrobot/api/billing/byoc-trial/offers/{id}/withdraw | 
*DefaultApi* | [**wizardConsolidateSelectors**](docs/DefaultApi.md#wizardconsolidateselectors) | **POST** /webrobot/api/demo/wizard/consolidate-selectors | 
*DefaultApi* | [**wizardConsolidateSelectors1**](docs/DefaultApi.md#wizardconsolidateselectors1) | **POST** /webrobot/api/tenant/wizard/consolidate-selectors | 
*DefaultApi* | [**wizardIframeProxy**](docs/DefaultApi.md#wizardiframeproxy) | **GET** /webrobot/api/demo/wizard/iframe/{sessionId}/{path} | 
*DefaultApi* | [**wizardIframeProxy1**](docs/DefaultApi.md#wizardiframeproxy1) | **GET** /webrobot/api/tenant/wizard/iframe/{sessionId}/{path} | 
*DefaultApi* | [**wizardInferActions**](docs/DefaultApi.md#wizardinferactions) | **POST** /webrobot/api/demo/wizard/infer-actions | 
*DefaultApi* | [**wizardInferActions1**](docs/DefaultApi.md#wizardinferactions1) | **POST** /webrobot/api/tenant/wizard/infer-actions | 
*DefaultApi* | [**wizardInferBodySelector**](docs/DefaultApi.md#wizardinferbodyselector) | **POST** /webrobot/api/demo/wizard/infer-body-selector | 
*DefaultApi* | [**wizardInferBodySelector1**](docs/DefaultApi.md#wizardinferbodyselector1) | **POST** /webrobot/api/tenant/wizard/infer-body-selector | 
*DefaultApi* | [**wizardInferFields**](docs/DefaultApi.md#wizardinferfields) | **POST** /webrobot/api/demo/wizard/infer-fields | 
*DefaultApi* | [**wizardInferFields1**](docs/DefaultApi.md#wizardinferfields1) | **POST** /webrobot/api/tenant/wizard/infer-fields | 
*DefaultApi* | [**wizardInferOddsStructure**](docs/DefaultApi.md#wizardinferoddsstructure) | **POST** /webrobot/api/demo/wizard/infer-odds-structure | 
*DefaultApi* | [**wizardInferOddsStructure1**](docs/DefaultApi.md#wizardinferoddsstructure1) | **POST** /webrobot/api/tenant/wizard/infer-odds-structure | 
*DefaultApi* | [**wizardInferSegment**](docs/DefaultApi.md#wizardinfersegment) | **POST** /webrobot/api/demo/wizard/infer-segment | 
*DefaultApi* | [**wizardInferSegment1**](docs/DefaultApi.md#wizardinfersegment1) | **POST** /webrobot/api/tenant/wizard/infer-segment | 
*DefaultApi* | [**wizardInferSelector**](docs/DefaultApi.md#wizardinferselector) | **POST** /webrobot/api/demo/wizard/infer-selector | 
*DefaultApi* | [**wizardInferSelector1**](docs/DefaultApi.md#wizardinferselector1) | **POST** /webrobot/api/tenant/wizard/infer-selector | 
*DefaultApi* | [**wizardProxy**](docs/DefaultApi.md#wizardproxy) | **GET** /webrobot/api/demo/wizard/proxy | 
*DefaultApi* | [**wizardProxy1**](docs/DefaultApi.md#wizardproxy1) | **GET** /webrobot/api/tenant/wizard/proxy | 
*DefaultApi* | [**wizardRelaxSelectors**](docs/DefaultApi.md#wizardrelaxselectors) | **POST** /webrobot/api/demo/wizard/relax-selectors | 
*DefaultApi* | [**wizardRelaxSelectors1**](docs/DefaultApi.md#wizardrelaxselectors1) | **POST** /webrobot/api/tenant/wizard/relax-selectors | 
*DefaultApi* | [**wizardSuggestFieldNames**](docs/DefaultApi.md#wizardsuggestfieldnames) | **POST** /webrobot/api/demo/wizard/suggest-field-names | 
*DefaultApi* | [**wizardSuggestFieldNames1**](docs/DefaultApi.md#wizardsuggestfieldnames1) | **POST** /webrobot/api/tenant/wizard/suggest-field-names | 
*DefaultApi* | [**wizardValidate**](docs/DefaultApi.md#wizardvalidate) | **POST** /webrobot/api/demo/wizard/validate | 
*DefaultApi* | [**wizardValidate1**](docs/DefaultApi.md#wizardvalidate1) | **POST** /webrobot/api/tenant/wizard/validate | 


### Models

- [ActionPayload](docs/ActionPayload.md)
- [AdminRequest](docs/AdminRequest.md)
- [AgentDto](docs/AgentDto.md)
- [AgentProfileDraftRequest](docs/AgentProfileDraftRequest.md)
- [AgenticMcpServer](docs/AgenticMcpServer.md)
- [AgenticProfile](docs/AgenticProfile.md)
- [AgenticScheduleRequest](docs/AgenticScheduleRequest.md)
- [AskPayload](docs/AskPayload.md)
- [BlogPost](docs/BlogPost.md)
- [BugReport](docs/BugReport.md)
- [ByocHardCluster](docs/ByocHardCluster.md)
- [ByocStack](docs/ByocStack.md)
- [ChatAnswerRequest](docs/ChatAnswerRequest.md)
- [ChatHostPayload](docs/ChatHostPayload.md)
- [CloneRequest](docs/CloneRequest.md)
- [CloudCredential](docs/CloudCredential.md)
- [CompletionPayload](docs/CompletionPayload.md)
- [CopyToOrganizationsDto](docs/CopyToOrganizationsDto.md)
- [CreateDatasetPayload](docs/CreateDatasetPayload.md)
- [CreatePayload](docs/CreatePayload.md)
- [CronJobRequest](docs/CronJobRequest.md)
- [DatasetDto](docs/DatasetDto.md)
- [DatasetUploadRequest](docs/DatasetUploadRequest.md)
- [DraftRequest](docs/DraftRequest.md)
- [EsIndexRequest](docs/EsIndexRequest.md)
- [EtlLibraryVersionApiDto](docs/EtlLibraryVersionApiDto.md)
- [ExportOptionsDto](docs/ExportOptionsDto.md)
- [FetchPayload](docs/FetchPayload.md)
- [GeneratePipelinePayload](docs/GeneratePipelinePayload.md)
- [HfPublishRequest](docs/HfPublishRequest.md)
- [ImportOptionsDto](docs/ImportOptionsDto.md)
- [IndexRequest](docs/IndexRequest.md)
- [InferPayload](docs/InferPayload.md)
- [InstallPayload](docs/InstallPayload.md)
- [JobCategoryDto](docs/JobCategoryDto.md)
- [JobCompletionWebhookPayload](docs/JobCompletionWebhookPayload.md)
- [JobDto](docs/JobDto.md)
- [JobProjectDto](docs/JobProjectDto.md)
- [PipelineDraftRequest](docs/PipelineDraftRequest.md)
- [PluginInstallation](docs/PluginInstallation.md)
- [PrestoQueryRequest](docs/PrestoQueryRequest.md)
- [ProjectScheduleRequest](docs/ProjectScheduleRequest.md)
- [PublishPayload](docs/PublishPayload.md)
- [QueryPayload](docs/QueryPayload.md)
- [Report](docs/Report.md)
- [RescheduleEventsPayload](docs/RescheduleEventsPayload.md)
- [RichiestaRuntime](docs/RichiestaRuntime.md)
- [SaveGeneratedPipelinePayload](docs/SaveGeneratedPipelinePayload.md)
- [SelectionRequest](docs/SelectionRequest.md)
- [SendPayload](docs/SendPayload.md)
- [StartPayload](docs/StartPayload.md)
- [Strategy](docs/Strategy.md)
- [TaskDto](docs/TaskDto.md)
- [TenantApplyVariablesRequest](docs/TenantApplyVariablesRequest.md)
- [TenantAwaitResolutionRequest](docs/TenantAwaitResolutionRequest.md)
- [TenantCmfOpenRequest](docs/TenantCmfOpenRequest.md)
- [TenantCmfStepRequest](docs/TenantCmfStepRequest.md)
- [TenantCreateDatasetRequest](docs/TenantCreateDatasetRequest.md)
- [TenantGeneratePythonTransformRequest](docs/TenantGeneratePythonTransformRequest.md)
- [TenantInferActionsRequest](docs/TenantInferActionsRequest.md)
- [TenantInferBodySelectorRequest](docs/TenantInferBodySelectorRequest.md)
- [TenantInferFieldsRequest](docs/TenantInferFieldsRequest.md)
- [TenantInferOddsStructureRequest](docs/TenantInferOddsStructureRequest.md)
- [TenantInferSegmentRequest](docs/TenantInferSegmentRequest.md)
- [TenantInferSelectorRequest](docs/TenantInferSelectorRequest.md)
- [TenantInferVariablesRequest](docs/TenantInferVariablesRequest.md)
- [TenantPythonTransformCodeRequest](docs/TenantPythonTransformCodeRequest.md)
- [TenantRagQueryRequest](docs/TenantRagQueryRequest.md)
- [TenantRegisterRemoteRequest](docs/TenantRegisterRemoteRequest.md)
- [TenantSelectorListRequest](docs/TenantSelectorListRequest.md)
- [TenantSuggestFieldNamesRequest](docs/TenantSuggestFieldNamesRequest.md)
- [TenantSuggestRequest](docs/TenantSuggestRequest.md)
- [TenantValidateRequest](docs/TenantValidateRequest.md)
- [TrainingRequestBean](docs/TrainingRequestBean.md)
- [TransferPayload](docs/TransferPayload.md)
- [TriagePayload](docs/TriagePayload.md)
- [TriggerCreateRequest](docs/TriggerCreateRequest.md)
- [UsagePayload](docs/UsagePayload.md)
- [UserGrantRequest](docs/UserGrantRequest.md)
- [VisibilityRequest](docs/VisibilityRequest.md)

### Authorization


Authentication schemes defined for the API:
<a id="ApiKey"></a>
#### ApiKey


- **Type**: API key
- **API key parameter name**: `X-API-Key`
- **Location**: HTTP header
<a id="Session"></a>
#### Session


- **Type**: HTTP Bearer Token authentication
