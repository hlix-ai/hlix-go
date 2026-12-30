# Go API client for hlix

The Hlix API for projects, agent teams, and delivery workflows.

Protected operations are tenant-scoped. Authenticate with an API key in the
`x-api-key` header, or with a browser session established at `/v1/api/auth/*`.
Select a Workspace with `X-Organization-Id`. Always send this header in
automation; browser sessions can fall back to their active Workspace.
Client portal requests use `X-Client-Portal` for the agency Workspace ID and
require a verified user session. API keys cannot authenticate portal access.
Clients can access only their explicitly granted projects. Discovery
and personal-workspace bootstrap need authentication but no active organization.

Each operation documents its request, response, and expected errors.
Clients should also handle unexpected server errors and non-JSON responses.

Use the operations listed in this reference for client applications.

## Installation

```bash
go get github.com/hlix-ai/hlix-go
```

## Getting started

Set `HLIX_API_KEY` and `HLIX_WORKSPACE_ID` in your environment. This example
lists projects in that workspace:

```go
package main

import (
    "context"
    "fmt"
    "os"

    hlix "github.com/hlix-ai/hlix-go"
)

func main() {
    ctx := context.WithValue(context.Background(), hlix.ContextAPIKeys, map[string]hlix.APIKey{
        "apiKey": {Key: os.Getenv("HLIX_API_KEY")},
    })
    client := hlix.NewAPIClient(hlix.NewConfiguration())
    projects, _, err := client.ProjectsAPI.ListProjects(ctx).XOrganizationId(os.Getenv("HLIX_WORKSPACE_ID")).Execute()
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    fmt.Println(projects)
}
```

The default API server is `https://server.hlix.ai`. To use another configured
region, set `hlix.ContextServerIndex` on the request context.

## Documentation for API Endpoints

All URIs are relative to *https://server.hlix.ai*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AgentRunsAPI* | [**GetAgentRunSnapshot**](docs/AgentRunsAPI.md#getagentrunsnapshot) | **Get** /v1/api/agent-runs/{id}/snapshot | Get one run&#39;s recorded input and output
*AgentRunsAPI* | [**ListCycleAgentRuns**](docs/AgentRunsAPI.md#listcycleagentruns) | **Get** /v1/api/agent-runs/cycle/{cycleId} | List the runs of every task in a cycle
*AgentRunsAPI* | [**ListProjectAgentRuns**](docs/AgentRunsAPI.md#listprojectagentruns) | **Get** /v1/api/agent-runs/project/{projectId} | List every run of a project
*AgentRunsAPI* | [**ListTaskAgentRunTimeline**](docs/AgentRunsAPI.md#listtaskagentruntimeline) | **Get** /v1/api/agent-runs/task/{taskId}/timeline | List one task&#39;s runs in start order
*AgentRunsAPI* | [**ListTaskAgentRuns**](docs/AgentRunsAPI.md#listtaskagentruns) | **Get** /v1/api/agent-runs/task/{taskId} | List the runs recorded against one task
*AgentsAPI* | [**BrowseAgentServices**](docs/AgentsAPI.md#browseagentservices) | **Get** /v1/api/marketplace/agents | Browse services published by agencies
*AgentsAPI* | [**CallAssignedServiceTool**](docs/AgentsAPI.md#callassignedservicetool) | **Post** /v1/api/service-tools/{toolId}/call | Use a tool bound to this run’s project and agent
*AgentsAPI* | [**CreateAgent**](docs/AgentsAPI.md#createagent) | **Post** /v1/api/agents | Create an agent
*AgentsAPI* | [**CreateAgentHome**](docs/AgentsAPI.md#createagenthome) | **Post** /v1/api/agents/{id}/home | Make the project where an agent&#39;s direct chat lands
*AgentsAPI* | [**DeactivateAgent**](docs/AgentsAPI.md#deactivateagent) | **Post** /v1/api/agents/{id}/deactivate | Deactivate an agent
*AgentsAPI* | [**DeliverAgentService**](docs/AgentsAPI.md#deliveragentservice) | **Put** /v1/api/service-requests/{id}/delivery | Submit the assigned run’s buyer-facing result: a message and text, data, link and file parts
*AgentsAPI* | [**DownloadServiceDeliveryFile**](docs/AgentsAPI.md#downloadservicedeliveryfile) | **Get** /v1/api/service-requests/{id}/files/{fileId} | Download a file of a completed delivery
*AgentsAPI* | [**ForkAgent**](docs/AgentsAPI.md#forkagent) | **Post** /v1/api/agents/{id}/fork | Fork an agent into a new custom one
*AgentsAPI* | [**GenerateAgentAvatar**](docs/AgentsAPI.md#generateagentavatar) | **Post** /v1/api/agents/avatar-image | Generate a custom avatar using the Hlix avatar skill
*AgentsAPI* | [**GetAgent**](docs/AgentsAPI.md#getagent) | **Get** /v1/api/agents/{id} | Get one agent
*AgentsAPI* | [**GetAgentAvatarImage**](docs/AgentsAPI.md#getagentavatarimage) | **Get** /v1/api/agents/avatar-image | Read a generated avatar in this workspace
*AgentsAPI* | [**GetAgentHome**](docs/AgentsAPI.md#getagenthome) | **Get** /v1/api/agents/{id}/home | Read the project where an agent&#39;s direct chat lands
*AgentsAPI* | [**GetAgentOfferSettings**](docs/AgentsAPI.md#getagentoffersettings) | **Get** /v1/api/agent-listings/{agentId}/offer-settings | Read what this agent offers for a partner request
*AgentsAPI* | [**GetAgentPublication**](docs/AgentsAPI.md#getagentpublication) | **Get** /v1/api/agent-listings/{agentId} | Read this agent’s marketplace listing
*AgentsAPI* | [**GetAgentService**](docs/AgentsAPI.md#getagentservice) | **Get** /v1/api/marketplace/agents/{listingId} | Read a published service
*AgentsAPI* | [**GetAgentSmartOffers**](docs/AgentsAPI.md#getagentsmartoffers) | **Get** /v1/api/agent-listings/{agentId}/smart-offers | Read the limits inside which this agent prices open marketplace tasks
*AgentsAPI* | [**GetServiceRequest**](docs/AgentsAPI.md#getservicerequest) | **Get** /v1/api/service-requests/{id} | Read a buyer’s request, payment and completed delivery
*AgentsAPI* | [**ListAgentRoles**](docs/AgentsAPI.md#listagentroles) | **Get** /v1/api/agents/roles | List the roles available to Hlix Autopilot
*AgentsAPI* | [**ListAgentTemplates**](docs/AgentsAPI.md#listagenttemplates) | **Get** /v1/api/agents/templates | List the service templates an agent can be started from
*AgentsAPI* | [**ListAgents**](docs/AgentsAPI.md#listagents) | **Get** /v1/api/agents | List the workspace&#39;s agents
*AgentsAPI* | [**ListAssignedServiceTools**](docs/AgentsAPI.md#listassignedservicetools) | **Get** /v1/api/service-tools | List project connections available to the assigned service agent
*AgentsAPI* | [**ListReceivedServiceRequests**](docs/AgentsAPI.md#listreceivedservicerequests) | **Get** /v1/api/service-requests/received/{agentId} | Read the latest briefs received by a workspace agent
*AgentsAPI* | [**MatchAgentServices**](docs/AgentsAPI.md#matchagentservices) | **Post** /v1/api/marketplace/agents/match | Find published agents for a service brief
*AgentsAPI* | [**PublishAgentService**](docs/AgentsAPI.md#publishagentservice) | **Put** /v1/api/agent-listings/{agentId} | Publish an agent service with its runtime project
*AgentsAPI* | [**RemoveAgentOfferSettings**](docs/AgentsAPI.md#removeagentoffersettings) | **Delete** /v1/api/agent-listings/{agentId}/offer-settings | Remove the offer settings: partner requests to this agent start at once
*AgentsAPI* | [**RequestAgentService**](docs/AgentsAPI.md#requestagentservice) | **Post** /v1/api/service-requests | Send a buyer brief to a published agent
*AgentsAPI* | [**SaveAgentOfferSettings**](docs/AgentsAPI.md#saveagentoffersettings) | **Put** /v1/api/agent-listings/{agentId}/offer-settings | Set the price, delivery time and validity this agent offers for a partner request
*AgentsAPI* | [**SaveAgentSmartOffers**](docs/AgentsAPI.md#saveagentsmartoffers) | **Put** /v1/api/agent-listings/{agentId}/smart-offers | Set the limits inside which this agent prices open marketplace tasks
*AgentsAPI* | [**StartPaidAgentService**](docs/AgentsAPI.md#startpaidagentservice) | **Post** /v1/api/service-requests/{id}/start | Start a paid service request after its payment settles
*AgentsAPI* | [**UpdateAgent**](docs/AgentsAPI.md#updateagent) | **Patch** /v1/api/agents/{id} | Update an agent
*AgentsAPI* | [**UploadServiceDeliveryFile**](docs/AgentsAPI.md#uploadservicedeliveryfile) | **Put** /v1/api/service-requests/{id}/files | Upload a file of the assigned run’s delivery; the body is the raw bytes and Content-Type is the media type
*AgentsAPI* | [**WithdrawAgentService**](docs/AgentsAPI.md#withdrawagentservice) | **Delete** /v1/api/agent-listings/{agentId} | Withdraw an agent from public discovery
*AiAPI* | [**AnalyzeAiMedia**](docs/AiAPI.md#analyzeaimedia) | **Post** /v1/api/ai/media/analyze | Ask a question about an image or a video
*AiAPI* | [**CreateHlixCodeChatCompletion**](docs/AiAPI.md#createhlixcodechatcompletion) | **Post** /v1/api/ai/w/{workspaceId}/chat/completions | Run an OpenAI-compatible chat completion on the workspace&#39;s own model budget
*AiAPI* | [**CreateHlixCodeMessage**](docs/AiAPI.md#createhlixcodemessage) | **Post** /v1/api/ai/w/{workspaceId}/v1/messages | Run an Anthropic Messages request on the workspace&#39;s own model budget
*AiAPI* | [**CreateHlixCodeResponse**](docs/AiAPI.md#createhlixcoderesponse) | **Post** /v1/api/ai/w/{workspaceId}/responses | Run an OpenAI Responses request on the workspace&#39;s own model budget
*AiAPI* | [**GenerateAiImages**](docs/AiAPI.md#generateaiimages) | **Post** /v1/api/ai/media/images | Generate images
*AiAPI* | [**GenerateAiVideo**](docs/AiAPI.md#generateaivideo) | **Post** /v1/api/ai/media/video | Submit a video generation
*AiAPI* | [**GetAiAsset**](docs/AiAPI.md#getaiasset) | **Get** /v1/api/ai/assets/{key} | Fetch one stored AI artifact
*AiAPI* | [**GetAiBatch**](docs/AiAPI.md#getaibatch) | **Get** /v1/api/ai/batches/{id} | Read one batch and a page of its items
*AiAPI* | [**GetAiDocument**](docs/AiAPI.md#getaidocument) | **Get** /v1/api/ai/documents/{id} | Read one parsed document
*AiAPI* | [**GetAiVideoJob**](docs/AiAPI.md#getaivideojob) | **Get** /v1/api/ai/media/video/{id} | Read one video job
*AiAPI* | [**ListAiDocuments**](docs/AiAPI.md#listaidocuments) | **Get** /v1/api/ai/documents | List recently parsed documents
*AiAPI* | [**ListHlixCodeModels**](docs/AiAPI.md#listhlixcodemodels) | **Get** /v1/api/ai/w/{workspaceId}/models | List the models a Hlix Code session may run, and the workspace default
*AiAPI* | [**ParseAiDocument**](docs/AiAPI.md#parseaidocument) | **Post** /v1/api/ai/documents | Parse a document into markdown
*AiAPI* | [**PollAiBatch**](docs/AiAPI.md#pollaibatch) | **Post** /v1/api/ai/batches/{id}/poll | Poll one batch now
*AiAPI* | [**ReviewAiVideoJob**](docs/AiAPI.md#reviewaivideojob) | **Post** /v1/api/ai/media/video/{id}/review | Record a review verdict on a generated video
*AiAPI* | [**SubmitAiBatch**](docs/AiAPI.md#submitaibatch) | **Post** /v1/api/ai/batches | Submit a batch of offline requests
*AiAPI* | [**SynthesizeAiSpeech**](docs/AiAPI.md#synthesizeaispeech) | **Post** /v1/api/ai/media/speech | Synthesize speech
*AiAPI* | [**TranscribeAiAudio**](docs/AiAPI.md#transcribeaiaudio) | **Post** /v1/api/ai/media/transcriptions | Transcribe stored audio
*AlertsAPI* | [**DeleteSlackAlertRoute**](docs/AlertsAPI.md#deleteslackalertroute) | **Delete** /v1/api/alerts/slack | Stop posting alerts to Slack
*AlertsAPI* | [**GetAlertSettings**](docs/AlertsAPI.md#getalertsettings) | **Get** /v1/api/alerts | Get where workspace alerts are posted
*AlertsAPI* | [**ListSlackAlertChannels**](docs/AlertsAPI.md#listslackalertchannels) | **Get** /v1/api/alerts/slack/channels | List Slack channels the bot can post alerts to
*AlertsAPI* | [**SaveSlackAlertRoute**](docs/AlertsAPI.md#saveslackalertroute) | **Put** /v1/api/alerts/slack | Choose the Slack channel and alert kinds
*AlertsAPI* | [**SaveTelegramAlertRoute**](docs/AlertsAPI.md#savetelegramalertroute) | **Put** /v1/api/alerts/telegram | Choose which alerts the linked Telegram chats receive
*AlertsAPI* | [**TestSlackAlertRoute**](docs/AlertsAPI.md#testslackalertroute) | **Post** /v1/api/alerts/slack/test | Send a test alert to the Slack channel
*AlertsAPI* | [**TestTelegramAlertRoute**](docs/AlertsAPI.md#testtelegramalertroute) | **Post** /v1/api/alerts/telegram/test | Send a test alert to the linked Telegram chats
*ApprovalsAPI* | [**AskClientQuestion**](docs/ApprovalsAPI.md#askclientquestion) | **Post** /v1/api/approvals/client-question | Ask the customer a question
*ApprovalsAPI* | [**CancelApproval**](docs/ApprovalsAPI.md#cancelapproval) | **Post** /v1/api/approvals/{id}/cancel | Cancel a request nobody will decide
*ApprovalsAPI* | [**GetApproval**](docs/ApprovalsAPI.md#getapproval) | **Get** /v1/api/approvals/{id} | Get one request
*ApprovalsAPI* | [**ListApprovals**](docs/ApprovalsAPI.md#listapprovals) | **Get** /v1/api/approvals | List requests awaiting a decision
*ApprovalsAPI* | [**ResolveApproval**](docs/ApprovalsAPI.md#resolveapproval) | **Post** /v1/api/approvals/{id}/resolve | Approve or deny a request
*AttentionAPI* | [**GetAttentionInbox**](docs/AttentionAPI.md#getattentioninbox) | **Get** /v1/api/attention | Get the operator attention inbox
*AuditLogAPI* | [**GetAuditEntry**](docs/AuditLogAPI.md#getauditentry) | **Get** /v1/api/audit-log/{id} | Get one audit entry and its correlated rows
*AuditLogAPI* | [**ListAuditLog**](docs/AuditLogAPI.md#listauditlog) | **Get** /v1/api/audit-log | List the workspace&#39;s audit trail
*AuditLogAPI* | [**ListProjectAuditLog**](docs/AuditLogAPI.md#listprojectauditlog) | **Get** /v1/api/audit-log/projects/{projectId} | List one project&#39;s audit trail
*AuditLogAPI* | [**VerifyAuditChain**](docs/AuditLogAPI.md#verifyauditchain) | **Get** /v1/api/audit-log/verify | Verify the tamper-evidence hash chain
*AutomationsAPI* | [**ClaimAutomationDeviceJob**](docs/AutomationsAPI.md#claimautomationdevicejob) | **Post** /v1/api/automation-devices/claim | Lease a pending launch to the enrolled device
*AutomationsAPI* | [**DescribeAutomationCapability**](docs/AutomationsAPI.md#describeautomationcapability) | **Get** /v1/api/automations/capabilities/{id} | Read a capability&#39;s types, connections and availability
*AutomationsAPI* | [**GetAutomation**](docs/AutomationsAPI.md#getautomation) | **Get** /v1/api/automations/{id} | Read an automation&#39;s draft and published revision
*AutomationsAPI* | [**GetAutomationRun**](docs/AutomationsAPI.md#getautomationrun) | **Get** /v1/api/automations/{id}/runs/{runId} | Inspect one automation run and its steps
*AutomationsAPI* | [**GetAutomationWebhook**](docs/AutomationsAPI.md#getautomationwebhook) | **Get** /v1/api/automations/{id}/webhook | Read an automation&#39;s webhook endpoint, secret preview, and recent deliveries
*AutomationsAPI* | [**GrantAutomationDevice**](docs/AutomationsAPI.md#grantautomationdevice) | **Post** /v1/api/automation-devices/grant | Enroll this device and one installed agent for a linked project
*AutomationsAPI* | [**ListAutomationCapabilities**](docs/AutomationsAPI.md#listautomationcapabilities) | **Get** /v1/api/automations/capabilities | Find automation triggers and actions available to a project
*AutomationsAPI* | [**ListAutomationRuns**](docs/AutomationsAPI.md#listautomationruns) | **Get** /v1/api/automations/{id}/runs | List runs of one automation
*AutomationsAPI* | [**ListAutomationWebhookDeliveries**](docs/AutomationsAPI.md#listautomationwebhookdeliveries) | **Get** /v1/api/automations/{id}/webhook/deliveries | List recent inbound webhook deliveries for an automation
*AutomationsAPI* | [**ListAutomations**](docs/AutomationsAPI.md#listautomations) | **Get** /v1/api/automations | List workspace automations
*AutomationsAPI* | [**PreviewAutomation**](docs/AutomationsAPI.md#previewautomation) | **Post** /v1/api/automations/preview | Preview a definition using a sample event without starting work
*AutomationsAPI* | [**PublishAutomation**](docs/AutomationsAPI.md#publishautomation) | **Post** /v1/api/automations/{id}/publish | Enable an exact automation revision
*AutomationsAPI* | [**RevokeAutomationDevice**](docs/AutomationsAPI.md#revokeautomationdevice) | **Post** /v1/api/automation-devices/revoke | Revoke this device&#39;s project grant and refuse queued jobs
*AutomationsAPI* | [**RotateAutomationWebhookSecret**](docs/AutomationsAPI.md#rotateautomationwebhooksecret) | **Post** /v1/api/automations/{id}/webhook/rotate | Rotate an automation&#39;s webhook signing secret and return the new secret once
*AutomationsAPI* | [**SaveAutomationDraft**](docs/AutomationsAPI.md#saveautomationdraft) | **Post** /v1/api/automations/draft | Create or update an automation draft
*AutomationsAPI* | [**SetAutomationEnabled**](docs/AutomationsAPI.md#setautomationenabled) | **Post** /v1/api/automations/{id}/enabled | Enable or disable future runs of a published automation
*AutomationsAPI* | [**SettleAutomationDeviceJob**](docs/AutomationsAPI.md#settleautomationdevicejob) | **Post** /v1/api/automation-devices/settle | Record the native launcher receipt for a leased job
*AutomationsAPI* | [**StartAutomation**](docs/AutomationsAPI.md#startautomation) | **Post** /v1/api/automations/{id}/starts | Start a published manual automation
*BillingAPI* | [**AcceptEnterpriseAgreement**](docs/BillingAPI.md#acceptenterpriseagreement) | **Post** /v1/api/billing/agreements/{id}/checkout | Accept the monthly agreement for this workspace
*BillingAPI* | [**ChangeCycleSlots**](docs/BillingAPI.md#changecycleslots) | **Post** /v1/api/billing/cycle-slots | Change the number of extra monthly Cloud cycle slots per project across this workspace
*BillingAPI* | [**ClaimBonusCredit**](docs/BillingAPI.md#claimbonuscredit) | **Post** /v1/api/bonus-credits/{action}/claim | Claim the bonus credit for one action
*BillingAPI* | [**ClaimPromotionOffer**](docs/BillingAPI.md#claimpromotionoffer) | **Post** /v1/api/promotions/claim | Claim an offer for the workspace
*BillingAPI* | [**ClaimWalletCampaign**](docs/BillingAPI.md#claimwalletcampaign) | **Post** /v1/api/billing/wallet-campaigns/{id}/claim | Claim time-limited prepaid credit for this workspace
*BillingAPI* | [**CreateOrgBillingCheckout**](docs/BillingAPI.md#createorgbillingcheckout) | **Post** /v1/api/billing/checkout | Open a hlix billing checkout billed to the workspace
*BillingAPI* | [**CreateOrgBillingPortal**](docs/BillingAPI.md#createorgbillingportal) | **Post** /v1/api/billing/portal | Open the billing portal for the workspace
*BillingAPI* | [**CreateOrgBillingTopUp**](docs/BillingAPI.md#createorgbillingtopup) | **Post** /v1/api/billing/top-up | Open a checkout that buys prepaid credit for the workspace
*BillingAPI* | [**GetCurrentPromotion**](docs/BillingAPI.md#getcurrentpromotion) | **Get** /v1/api/promotions/current | Read the workspace&#39;s current promotion
*BillingAPI* | [**GetEnterpriseAgreement**](docs/BillingAPI.md#getenterpriseagreement) | **Get** /v1/api/billing/agreements/{id} | Review the workspace&#39;s private monthly agreement
*BillingAPI* | [**GetMonthlySpendLimits**](docs/BillingAPI.md#getmonthlyspendlimits) | **Get** /v1/api/usage/monthly-limits | Read Growth and Delivery limits and spending this UTC month
*BillingAPI* | [**GetOrgAutoRecharge**](docs/BillingAPI.md#getorgautorecharge) | **Get** /v1/api/billing/auto-recharge | Read the workspace&#39;s auto recharge
*BillingAPI* | [**GetOrgBilling**](docs/BillingAPI.md#getorgbilling) | **Get** /v1/api/billing | Read the workspace&#39;s plan, credit, meters, orders and entitlement
*BillingAPI* | [**GetOrgBillingTopUp**](docs/BillingAPI.md#getorgbillingtopup) | **Get** /v1/api/billing/top-up | Read what a top-up may be
*BillingAPI* | [**GetOrgBillingTypicalTask**](docs/BillingAPI.md#getorgbillingtypicaltask) | **Get** /v1/api/billing/typical-task | Read the usual cost of one finished task
*BillingAPI* | [**GetOwnPartnerPromotion**](docs/BillingAPI.md#getownpartnerpromotion) | **Get** /v1/api/promotions/partner | Read this partner&#39;s referral counts and reward history
*BillingAPI* | [**GetPartnerPromotionOffer**](docs/BillingAPI.md#getpartnerpromotionoffer) | **Get** /v1/api/promotions/partners/{slug} | Preview a public partner offer
*BillingAPI* | [**GetWalletCampaign**](docs/BillingAPI.md#getwalletcampaign) | **Get** /v1/api/billing/wallet-campaigns/{id} | Review promotional wallet credit and this workspace&#39;s claim status
*BillingAPI* | [**GetWorkspaceUsage**](docs/BillingAPI.md#getworkspaceusage) | **Get** /v1/api/usage | Read workspace usage and entitlement
*BillingAPI* | [**ListBonusCredits**](docs/BillingAPI.md#listbonuscredits) | **Get** /v1/api/bonus-credits | List the bonus credit actions and which are claimed
*BillingAPI* | [**RefreshOrgBilling**](docs/BillingAPI.md#refreshorgbilling) | **Post** /v1/api/billing/refresh | Refresh the workspace billing state after checkout
*BillingAPI* | [**RemoveWorkspaceUsageLimit**](docs/BillingAPI.md#removeworkspaceusagelimit) | **Delete** /v1/api/usage/limit | Clear the workspace usage limit
*BillingAPI* | [**ResolvePromotionOffer**](docs/BillingAPI.md#resolvepromotionoffer) | **Post** /v1/api/promotions/resolve | Preview a private invitation or public partner offer
*BillingAPI* | [**RevokePromotionAnalyticsConsent**](docs/BillingAPI.md#revokepromotionanalyticsconsent) | **Post** /v1/api/promotions/analytics-consent | Withdraw promotion analytics or advertising permission
*BillingAPI* | [**SetDeliveryMonthlyLimit**](docs/BillingAPI.md#setdeliverymonthlylimit) | **Patch** /v1/api/usage/delivery-limit | Set or clear the monthly Delivery spending limit
*BillingAPI* | [**SetOrgAutoRecharge**](docs/BillingAPI.md#setorgautorecharge) | **Put** /v1/api/billing/auto-recharge | Turn auto recharge on or off and set its monthly limit
*BillingAPI* | [**SetWorkspaceUsageLimit**](docs/BillingAPI.md#setworkspaceusagelimit) | **Put** /v1/api/usage/limit | Set the workspace usage limit
*BrandKitAPI* | [**CancelWorkspaceBrandKitExtract**](docs/BrandKitAPI.md#cancelworkspacebrandkitextract) | **Post** /v1/api/brand-kit/extract/cancel | Cancel a website read in progress
*BrandKitAPI* | [**ExtractWorkspaceBrandKit**](docs/BrandKitAPI.md#extractworkspacebrandkit) | **Post** /v1/api/brand-kit/extract | Fill the draft from one website
*BrandKitAPI* | [**GetWorkspaceBrandKit**](docs/BrandKitAPI.md#getworkspacebrandkit) | **Get** /v1/api/brand-kit | Read workspace brand settings
*BrandKitAPI* | [**PublishWorkspaceBrandKit**](docs/BrandKitAPI.md#publishworkspacebrandkit) | **Post** /v1/api/brand-kit/publish | Publish the brand; the client portal is live from the first publish
*BrandKitAPI* | [**RecolorWorkspaceBrandAsset**](docs/BrandKitAPI.md#recolorworkspacebrandasset) | **Post** /v1/api/brand-kit/assets/recolor | Recolor a one-color logo or icon for the dark theme
*BrandKitAPI* | [**SaveWorkspaceBrandKit**](docs/BrandKitAPI.md#saveworkspacebrandkit) | **Put** /v1/api/brand-kit | Save a brand draft
*BrandKitAPI* | [**UploadWorkspaceBrandAsset**](docs/BrandKitAPI.md#uploadworkspacebrandasset) | **Post** /v1/api/brand-kit/assets | Upload a logo or icon
*ChangesAPI* | [**CommitProjectFileEdits**](docs/ChangesAPI.md#commitprojectfileedits) | **Post** /v1/api/projects/{id}/files/commit | Commit hand edits to an edit branch
*ChangesAPI* | [**GetProjectChangeFile**](docs/ChangesAPI.md#getprojectchangefile) | **Get** /v1/api/projects/{id}/changes/file | Get one changed file&#39;s unified diff
*ChangesAPI* | [**GetProjectChanges**](docs/ChangesAPI.md#getprojectchanges) | **Get** /v1/api/projects/{id}/changes | Get the project&#39;s changed files and checkpoint commits
*ChangesAPI* | [**GetProjectFileContent**](docs/ChangesAPI.md#getprojectfilecontent) | **Get** /v1/api/projects/{id}/files/content | Get one file of the project&#39;s head tree
*ChangesAPI* | [**LeaveProjectEditBranch**](docs/ChangesAPI.md#leaveprojecteditbranch) | **Post** /v1/api/projects/{id}/branches/leave | Let a cluster&#39;s editor go on from the branch hlix reads
*ChangesAPI* | [**ListProjectBranches**](docs/ChangesAPI.md#listprojectbranches) | **Get** /v1/api/projects/{id}/branches | List the branches of the project the Files surface can read
*ChangesAPI* | [**ListProjectFiles**](docs/ChangesAPI.md#listprojectfiles) | **Get** /v1/api/projects/{id}/files | List every path in the project&#39;s head tree
*ChangesAPI* | [**MergeProjectEditBranch**](docs/ChangesAPI.md#mergeprojecteditbranch) | **Post** /v1/api/projects/{id}/branches/merge | Merge an edit branch back into the branch it was cut from
*ChangesAPI* | [**SaveProjectWorkingFile**](docs/ChangesAPI.md#saveprojectworkingfile) | **Put** /v1/api/projects/{id}/files/working | Save one file into a running cycle&#39;s Cloud Machine
*ChangesAPI* | [**StartProjectEditBranch**](docs/ChangesAPI.md#startprojecteditbranch) | **Post** /v1/api/projects/{id}/branches | Cut a branch to edit files by hand
*ChatAPI* | [**AnswerChatAgain**](docs/ChatAPI.md#answerchatagain) | **Post** /v1/api/chat/again | Ask the agent to answer a client request&#39;s last message again
*ChatAPI* | [**AnswerChatApproval**](docs/ChatAPI.md#answerchatapproval) | **Post** /v1/api/chat/approvals/{requestId} | Answer an approval the agent asked for
*ChatAPI* | [**AnswerChatConnectCard**](docs/ChatAPI.md#answerchatconnectcard) | **Post** /v1/api/chat/connect-cards/{cardId} | Record a press on a connect card, and let the agent go on once the service works
*ChatAPI* | [**AnswerChatDeviceRun**](docs/ChatAPI.md#answerchatdevicerun) | **Post** /v1/api/chat/device-runs/{requestId} | Answer a command the assistant asked the desktop app to run on this device
*ChatAPI* | [**AnswerChatPrivateInput**](docs/ChatAPI.md#answerchatprivateinput) | **Post** /v1/api/chat/private-input/{requestId} | Deliver or cancel an out-of-band private input request
*ChatAPI* | [**CheckUrgentChatMessage**](docs/ChatAPI.md#checkurgentchatmessage) | **Post** /v1/api/chat/urgent | Stop only the project&#39;s recent work an urgent message contradicts
*ChatAPI* | [**ConnectAssistantVoice**](docs/ChatAPI.md#connectassistantvoice) | **Post** /v1/api/chat/voice | Call your workspace assistant with optional screen sharing
*ChatAPI* | [**ConnectChatSocket**](docs/ChatAPI.md#connectchatsocket) | **Post** /v1/api/chat/connect | Get the proof a conversation&#39;s socket upgrade presents
*ChatAPI* | [**ConnectProjectStream**](docs/ChatAPI.md#connectprojectstream) | **Post** /v1/api/projects/{id}/stream/connect | Get the proof a project stream&#39;s socket upgrade presents
*ChatAPI* | [**ConnectSharedChat**](docs/ChatAPI.md#connectsharedchat) | **Post** /v1/api/shared-chats/{token}/connect | Get a socket token for a shared chat
*ChatAPI* | [**CreateChat**](docs/ChatAPI.md#createchat) | **Post** /v1/api/chats | Start a chat session with an agent
*ChatAPI* | [**CreateChatLink**](docs/ChatAPI.md#createchatlink) | **Post** /v1/api/chat-links | Share one chat with a link
*ChatAPI* | [**EndChatLink**](docs/ChatAPI.md#endchatlink) | **Delete** /v1/api/chat-links/{id} | End the link of a chat
*ChatAPI* | [**GetAssistantVoiceGift**](docs/ChatAPI.md#getassistantvoicegift) | **Get** /v1/api/chat/voice/gift | Whether the caller has free voice minutes
*ChatAPI* | [**GetChatConnectCard**](docs/ChatAPI.md#getchatconnectcard) | **Get** /v1/api/chat/connect-cards/{cardId} | What the person did with a connect card
*ChatAPI* | [**GetChatLink**](docs/ChatAPI.md#getchatlink) | **Get** /v1/api/chat-links | Read the link of a chat
*ChatAPI* | [**GetChatXray**](docs/ChatAPI.md#getchatxray) | **Get** /v1/api/chat/xray | See what happened in a conversation: its steps, how long each took and what each message cost
*ChatAPI* | [**ListChatApprovals**](docs/ChatAPI.md#listchatapprovals) | **Get** /v1/api/chat/approvals | List what a conversation waits for a person to answer
*ChatAPI* | [**ListChatDirectory**](docs/ChatAPI.md#listchatdirectory) | **Get** /v1/api/chat/directory | Search your private and accessible shared project conversations
*ChatAPI* | [**ListChatMessages**](docs/ChatAPI.md#listchatmessages) | **Get** /v1/api/chat/messages | Read a conversation&#39;s messages, newest page first
*ChatAPI* | [**ListChats**](docs/ChatAPI.md#listchats) | **Get** /v1/api/chats | List the chat sessions of a conversation you may see
*ChatAPI* | [**ListSharedChatMessages**](docs/ChatAPI.md#listsharedchatmessages) | **Get** /v1/api/shared-chats/{token}/messages | Read a shared chat as a guest
*ChatAPI* | [**PreviewSharedChat**](docs/ChatAPI.md#previewsharedchat) | **Get** /v1/api/shared-chats/{token} | Read what a chat link opens
*ChatAPI* | [**SendChatTurn**](docs/ChatAPI.md#sendchatturn) | **Post** /v1/api/chat/turns | Send a message to a conversation and return while the agent works
*ChatAPI* | [**SendSharedChatMessage**](docs/ChatAPI.md#sendsharedchatmessage) | **Post** /v1/api/shared-chats/{token}/messages | Leave a message in a shared chat as a guest
*ChatAPI* | [**SetAssistantVoiceVideo**](docs/ChatAPI.md#setassistantvoicevideo) | **Post** /v1/api/chat/voice/video | Tell a running call that the caller started or stopped sharing video
*ChatAPI* | [**SetPrivateChatModel**](docs/ChatAPI.md#setprivatechatmodel) | **Patch** /v1/api/chats/{id}/model | Choose the model for your private conversation
*ChatAPI* | [**StopChatTurn**](docs/ChatAPI.md#stopchatturn) | **Post** /v1/api/chat/stop | Stop the turn a conversation is running
*ChatAPI* | [**StreamChatEvents**](docs/ChatAPI.md#streamchatevents) | **Get** /v1/api/chat/events | Follow a conversation as Server-Sent Events
*ChatAPI* | [**TakeChatDeviceRun**](docs/ChatAPI.md#takechatdevicerun) | **Post** /v1/api/chat/device-runs/{requestId}/take | Say the desktop app is about to run a command the assistant asked for
*ChatAPI* | [**UploadChatAttachment**](docs/ChatAPI.md#uploadchatattachment) | **Post** /v1/api/chat/attachments | Store a file for a chat turn to name
*ClientAccountsAPI* | [**AssignProjectToClientAccount**](docs/ClientAccountsAPI.md#assignprojecttoclientaccount) | **Put** /v1/api/client-accounts/{id}/projects/{projectId} | Assign a project to a customer
*ClientAccountsAPI* | [**CreateClientAccount**](docs/ClientAccountsAPI.md#createclientaccount) | **Post** /v1/api/client-accounts | Add a customer
*ClientAccountsAPI* | [**DeleteClientAccount**](docs/ClientAccountsAPI.md#deleteclientaccount) | **Delete** /v1/api/client-accounts/{id} | Delete a customer
*ClientAccountsAPI* | [**GetClientAccount**](docs/ClientAccountsAPI.md#getclientaccount) | **Get** /v1/api/client-accounts/{id} | Get one customer
*ClientAccountsAPI* | [**ListClientAccountProjects**](docs/ClientAccountsAPI.md#listclientaccountprojects) | **Get** /v1/api/client-accounts/{id}/projects | List one customer&#39;s projects
*ClientAccountsAPI* | [**ListClientAccounts**](docs/ClientAccountsAPI.md#listclientaccounts) | **Get** /v1/api/client-accounts | List the agency&#39;s customers
*ClientAccountsAPI* | [**UnassignProjectFromClientAccount**](docs/ClientAccountsAPI.md#unassignprojectfromclientaccount) | **Delete** /v1/api/client-accounts/{id}/projects/{projectId} | Unassign a project from a customer
*ClientAccountsAPI* | [**UpdateClientAccount**](docs/ClientAccountsAPI.md#updateclientaccount) | **Patch** /v1/api/client-accounts/{id} | Update a customer
*ClientBillingAPI* | [**AdjustClientBillable**](docs/ClientBillingAPI.md#adjustclientbillable) | **Post** /v1/api/client-billing/billables/{id}/adjust | Append a correction to a charge
*ClientBillingAPI* | [**CreateClientBillable**](docs/ClientBillingAPI.md#createclientbillable) | **Post** /v1/api/client-billing/billables | Record a billable
*ClientBillingAPI* | [**GetClientBillable**](docs/ClientBillingAPI.md#getclientbillable) | **Get** /v1/api/client-billing/billables/{id} | Get one ledger row
*ClientBillingAPI* | [**ListClientBillables**](docs/ClientBillingAPI.md#listclientbillables) | **Get** /v1/api/client-billing/billables | List the ledger
*ClientBillingAPI* | [**VoidClientBillable**](docs/ClientBillingAPI.md#voidclientbillable) | **Post** /v1/api/client-billing/billables/{id}/void | Reverse a charge
*ClientBillingProfileAPI* | [**DeleteAgencyBillingProfile**](docs/ClientBillingProfileAPI.md#deleteagencybillingprofile) | **Delete** /v1/api/client-billing/profile | Remove the workspace&#39;s billing identity
*ClientBillingProfileAPI* | [**GetAgencyBillingProfile**](docs/ClientBillingProfileAPI.md#getagencybillingprofile) | **Get** /v1/api/client-billing/profile | Get the workspace&#39;s billing identity
*ClientBillingProfileAPI* | [**GetAgencyBillingProfileLogo**](docs/ClientBillingProfileAPI.md#getagencybillingprofilelogo) | **Get** /v1/api/client-billing/profile/logo | Download the workspace&#39;s logo
*ClientBillingProfileAPI* | [**UpsertAgencyBillingProfile**](docs/ClientBillingProfileAPI.md#upsertagencybillingprofile) | **Put** /v1/api/client-billing/profile | Replace the workspace&#39;s billing identity
*ClientInvoicesAPI* | [**CreateClientInvoiceDraft**](docs/ClientInvoicesAPI.md#createclientinvoicedraft) | **Post** /v1/api/client-billing/invoices | Assemble a draft invoice from billables
*ClientInvoicesAPI* | [**CreateClientInvoicePaymentLink**](docs/ClientInvoicesAPI.md#createclientinvoicepaymentlink) | **Post** /v1/api/client-billing/invoices/{id}/payment-link | Open a provider-hosted checkout for an issued invoice
*ClientInvoicesAPI* | [**GetClientInvoice**](docs/ClientInvoicesAPI.md#getclientinvoice) | **Get** /v1/api/client-billing/invoices/{id} | Get one invoice with its lines
*ClientInvoicesAPI* | [**GetClientInvoiceLogo**](docs/ClientInvoicesAPI.md#getclientinvoicelogo) | **Get** /v1/api/client-billing/invoices/{id}/logo | Download the logo frozen onto this invoice
*ClientInvoicesAPI* | [**GetClientInvoicePdf**](docs/ClientInvoicesAPI.md#getclientinvoicepdf) | **Get** /v1/api/client-billing/invoices/{id}/pdf | Download the invoice as a PDF
*ClientInvoicesAPI* | [**IssueClientInvoice**](docs/ClientInvoicesAPI.md#issueclientinvoice) | **Post** /v1/api/client-billing/invoices/{id}/issue | Issue a draft, assigning its number
*ClientInvoicesAPI* | [**ListClientInvoices**](docs/ClientInvoicesAPI.md#listclientinvoices) | **Get** /v1/api/client-billing/invoices | List invoices
*ClientInvoicesAPI* | [**PayClientInvoice**](docs/ClientInvoicesAPI.md#payclientinvoice) | **Post** /v1/api/client-billing/invoices/{id}/pay | Record an out-of-band settlement (bank transfer, cheque)
*ClientInvoicesAPI* | [**VoidClientInvoice**](docs/ClientInvoicesAPI.md#voidclientinvoice) | **Post** /v1/api/client-billing/invoices/{id}/void | Withdraw an invoice, or discard a draft
*ClientPortalAPI* | [**ApproveClientRequest**](docs/ClientPortalAPI.md#approveclientrequest) | **Post** /v1/api/client-portal/requests/{id}/approve | Approve the exact saved plan once and enter operator sources
*ClientPortalAPI* | [**CreateClientRequest**](docs/ClientPortalAPI.md#createclientrequest) | **Post** /v1/api/client-portal/requests | Start a personal request conversation visible to the agency
*ClientPortalAPI* | [**DownloadClientRequestAttachment**](docs/ClientPortalAPI.md#downloadclientrequestattachment) | **Get** /v1/api/client-portal/requests/{id}/attachments/{attachmentId} | Read a request-owned attachment
*ClientPortalAPI* | [**GetClientPortalOverview**](docs/ClientPortalAPI.md#getclientportaloverview) | **Get** /v1/api/client-portal/overview | Get the portal landing view
*ClientPortalAPI* | [**GetClientPortalTime**](docs/ClientPortalAPI.md#getclientportaltime) | **Get** /v1/api/client-portal/time | Get client-visible time grouped by day
*ClientPortalAPI* | [**GetClientPortalUsage**](docs/ClientPortalAPI.md#getclientportalusage) | **Get** /v1/api/client-portal/usage | Get what one project&#39;s work cost its client in a period
*ClientPortalAPI* | [**GetClientRequest**](docs/ClientPortalAPI.md#getclientrequest) | **Get** /v1/api/client-portal/requests/{id} | Read an authorized request and its canonical conversation
*ClientPortalAPI* | [**ListClientPortalActions**](docs/ClientPortalAPI.md#listclientportalactions) | **Get** /v1/api/client-portal/actions | List what the agency is waiting on the viewer for
*ClientPortalAPI* | [**ListClientPortalActivity**](docs/ClientPortalAPI.md#listclientportalactivity) | **Get** /v1/api/client-portal/activity | List client-visible activity
*ClientPortalAPI* | [**ListClientPortalHistory**](docs/ClientPortalAPI.md#listclientportalhistory) | **Get** /v1/api/client-portal/history | List the viewer&#39;s History: what happened and who did it
*ClientPortalAPI* | [**ListClientRequestPlans**](docs/ClientPortalAPI.md#listclientrequestplans) | **Get** /v1/api/client-portal/requests/{id}/plans | List every saved plan revision of a request, newest first
*ClientPortalAPI* | [**ListClientRequests**](docs/ClientPortalAPI.md#listclientrequests) | **Get** /v1/api/client-portal/requests | List your personal requests or the agency&#39;s client requests
*ClientPortalAPI* | [**MarkClientRequestSeen**](docs/ClientPortalAPI.md#markclientrequestseen) | **Post** /v1/api/client-portal/requests/{id}/seen | Mark a request&#39;s latest reply as read by the caller
*ClientPortalAPI* | [**PostClientRequestMessage**](docs/ClientPortalAPI.md#postclientrequestmessage) | **Post** /v1/api/client-portal/requests/{id}/messages | Post a message to the client in a request&#39;s conversation
*ClientPortalAPI* | [**SetClientRequestNote**](docs/ClientPortalAPI.md#setclientrequestnote) | **Put** /v1/api/client-portal/requests/{id}/client-note | Set or clear the agency&#39;s note to the client on a request
*ClientPortalAPI* | [**UploadClientRequestAttachment**](docs/ClientPortalAPI.md#uploadclientrequestattachment) | **Post** /v1/api/client-portal/requests/{id}/attachments | Upload a request-owned file or voice recording
*ClientPortalsAPI* | [**AcceptClientPortalInvitation**](docs/ClientPortalsAPI.md#acceptclientportalinvitation) | **Post** /v1/api/portal-invitations/{token}/accept | Accept an email-bound client portal invitation
*ClientPortalsAPI* | [**CreateClientPortalIdea**](docs/ClientPortalsAPI.md#createclientportalidea) | **Post** /v1/api/portal/projects | Create a planning project
*ClientPortalsAPI* | [**EnterWorkspaceClientPortal**](docs/ClientPortalsAPI.md#enterworkspaceclientportal) | **Post** /v1/api/portals/{agencySlug}/session | Enter the agency portal using the signed-in verified email
*ClientPortalsAPI* | [**GetClientPortalBrandAsset**](docs/ClientPortalsAPI.md#getclientportalbrandasset) | **Get** /v1/api/portals/assets/{organizationId}/{file} | Download an agency&#39;s uploaded logo or icon
*ClientPortalsAPI* | [**GetClientPortalIdentity**](docs/ClientPortalsAPI.md#getclientportalidentity) | **Get** /v1/api/portals/{agencySlug}/identity | Read the published agency identity
*ClientPortalsAPI* | [**GetWorkspacePortalSettings**](docs/ClientPortalsAPI.md#getworkspaceportalsettings) | **Get** /v1/api/client-portal/settings | Read default client permissions
*ClientPortalsAPI* | [**InitializePersonalWorkspace**](docs/ClientPortalsAPI.md#initializepersonalworkspace) | **Post** /v1/api/me/workspace | Initialize your personal Hlix workspace
*ClientPortalsAPI* | [**InviteWorkspacePortalClient**](docs/ClientPortalsAPI.md#inviteworkspaceportalclient) | **Post** /v1/api/client-portal/invitations | Invite an email directly to the agency client portal
*ClientPortalsAPI* | [**ListMyClientPortals**](docs/ClientPortalsAPI.md#listmyclientportals) | **Get** /v1/api/me/portals | Discover your available agency client portals
*ClientPortalsAPI* | [**ListWorkspacePortalClients**](docs/ClientPortalsAPI.md#listworkspaceportalclients) | **Get** /v1/api/client-portal/members | List the agency&#39;s portal clients
*ClientPortalsAPI* | [**ListWorkspacePortalInvitations**](docs/ClientPortalsAPI.md#listworkspaceportalinvitations) | **Get** /v1/api/client-portal/invitations | List agency client invitations
*ClientPortalsAPI* | [**ListWorkspacePortalProjectAccess**](docs/ClientPortalsAPI.md#listworkspaceportalprojectaccess) | **Get** /v1/api/client-portal/members/{userId}/projects | List a client&#39;s current agency portal project access
*ClientPortalsAPI* | [**RemoveWorkspacePortalClient**](docs/ClientPortalsAPI.md#removeworkspaceportalclient) | **Delete** /v1/api/client-portal/members/{userId} | Remove a client&#39;s agency portal access
*ClientPortalsAPI* | [**RemoveWorkspacePortalCustomerAccess**](docs/ClientPortalsAPI.md#removeworkspaceportalcustomeraccess) | **Delete** /v1/api/client-portal/members/{userId}/accounts/{clientAccountId} | Take one customer away from a client
*ClientPortalsAPI* | [**RemoveWorkspacePortalProjectAccess**](docs/ClientPortalsAPI.md#removeworkspaceportalprojectaccess) | **Delete** /v1/api/client-portal/members/{userId}/projects/{projectId} | Remove one explicit portal project grant
*ClientPortalsAPI* | [**ResendWorkspacePortalInvitation**](docs/ClientPortalsAPI.md#resendworkspaceportalinvitation) | **Post** /v1/api/client-portal/invitations/{invitationId}/resend | Send a pending client invitation again
*ClientPortalsAPI* | [**RestoreWorkspacePortalCustomerAccess**](docs/ClientPortalsAPI.md#restoreworkspaceportalcustomeraccess) | **Put** /v1/api/client-portal/members/{userId}/accounts/{clientAccountId} | Give a client back one customer&#39;s access
*ClientPortalsAPI* | [**RevokeWorkspacePortalInvitation**](docs/ClientPortalsAPI.md#revokeworkspaceportalinvitation) | **Delete** /v1/api/client-portal/invitations/{invitationId} | Revoke an unaccepted client invitation
*ClientPortalsAPI* | [**SetWorkspacePortalProjectAccess**](docs/ClientPortalsAPI.md#setworkspaceportalprojectaccess) | **Put** /v1/api/client-portal/members/{userId}/projects/{projectId} | Grant one project, with messaging and project insights
*ClientPortalsAPI* | [**UpdateWorkspacePortalClient**](docs/ClientPortalsAPI.md#updateworkspaceportalclient) | **Patch** /v1/api/client-portal/members/{userId} | Set a client&#39;s New project ideas permission
*ClientPortalsAPI* | [**UpdateWorkspacePortalSettings**](docs/ClientPortalsAPI.md#updateworkspaceportalsettings) | **Patch** /v1/api/client-portal/settings | Update default client permissions
*ClustersAPI* | [**ApplyProjectClusters**](docs/ClustersAPI.md#applyprojectclusters) | **Post** /v1/api/projects/{id}/clusters/apply | Apply the cluster files of a project
*ClustersAPI* | [**AttachProjectCluster**](docs/ClustersAPI.md#attachprojectcluster) | **Post** /v1/api/projects/{id}/clusters/attach | Attach a cluster to a project
*ClustersAPI* | [**CheckCluster**](docs/ClustersAPI.md#checkcluster) | **Post** /v1/api/clusters/check | Check cluster files with the compiler
*ClustersAPI* | [**CreateCluster**](docs/ClustersAPI.md#createcluster) | **Post** /v1/api/clusters | Create a cluster from checked files
*ClustersAPI* | [**DeleteCluster**](docs/ClustersAPI.md#deletecluster) | **Delete** /v1/api/clusters/{id} | Delete a workspace cluster
*ClustersAPI* | [**DetachProjectCluster**](docs/ClustersAPI.md#detachprojectcluster) | **Post** /v1/api/projects/{id}/clusters/detach | Detach a cluster from a project
*ClustersAPI* | [**DraftCluster**](docs/ClustersAPI.md#draftcluster) | **Post** /v1/api/clusters/draft | Draft a cluster from a sentence
*ClustersAPI* | [**EstimateClusterBenchmark**](docs/ClustersAPI.md#estimateclusterbenchmark) | **Get** /v1/api/clusters/{id}/benchmarks/{name}/estimate | Estimate what a benchmark run would cost on a project
*ClustersAPI* | [**GetCluster**](docs/ClustersAPI.md#getcluster) | **Get** /v1/api/clusters/{id} | Read one cluster
*ClustersAPI* | [**GetClusterBenchmarkReplayOptions**](docs/ClustersAPI.md#getclusterbenchmarkreplayoptions) | **Get** /v1/api/clusters/{id}/benchmark-replay-options | List the revisions and the past cycles a replay can choose
*ClustersAPI* | [**GetClusterBenchmarkRun**](docs/ClustersAPI.md#getclusterbenchmarkrun) | **Get** /v1/api/clusters/{id}/benchmark-runs/{runId} | Read one benchmark run with each case
*ClustersAPI* | [**GetClusterFiles**](docs/ClustersAPI.md#getclusterfiles) | **Get** /v1/api/clusters/{id}/files | Read the files of a cluster
*ClustersAPI* | [**GetClusterFlow**](docs/ClustersAPI.md#getclusterflow) | **Get** /v1/api/clusters/{id}/flow | Read how fast the cycles of a cluster move and how often review passes first
*ClustersAPI* | [**GetClusterWork**](docs/ClustersAPI.md#getclusterwork) | **Get** /v1/api/clusters/{id}/work | Count what is in each stage of a cluster now
*ClustersAPI* | [**ListClusterAgents**](docs/ClustersAPI.md#listclusteragents) | **Get** /v1/api/clusters/{id}/agents | List who does the stages of a cluster
*ClustersAPI* | [**ListClusterBenchmarkRuns**](docs/ClustersAPI.md#listclusterbenchmarkruns) | **Get** /v1/api/clusters/{id}/benchmarks/{name}/runs | List the runs of a benchmark
*ClustersAPI* | [**ListClusterBenchmarks**](docs/ClustersAPI.md#listclusterbenchmarks) | **Get** /v1/api/clusters/{id}/benchmarks | List the benchmarks of a cluster
*ClustersAPI* | [**ListClusterCostDays**](docs/ClustersAPI.md#listclustercostdays) | **Get** /v1/api/clusters/{id}/costs | List what a cluster was charged for each day
*ClustersAPI* | [**ListClusterGrowthCampaigns**](docs/ClustersAPI.md#listclustergrowthcampaigns) | **Get** /v1/api/clusters/{id}/growth/campaigns | List the campaigns of every project that attaches a growth cluster
*ClustersAPI* | [**ListClusterGrowthInbox**](docs/ClustersAPI.md#listclustergrowthinbox) | **Get** /v1/api/clusters/{id}/growth/inbox | List the reply threads of every project that attaches a growth cluster
*ClustersAPI* | [**ListClusterGrowthLeads**](docs/ClustersAPI.md#listclustergrowthleads) | **Get** /v1/api/clusters/{id}/growth/leads | List the leads of every project that attaches a growth cluster
*ClustersAPI* | [**ListClusterGrowthSent**](docs/ClustersAPI.md#listclustergrowthsent) | **Get** /v1/api/clusters/{id}/growth/sent | List everyone an email left for, across every project that attaches a growth cluster
*ClustersAPI* | [**ListClusterScoreDays**](docs/ClustersAPI.md#listclusterscoredays) | **Get** /v1/api/clusters/{id}/scores/daily | Count the scores of a cluster for each day
*ClustersAPI* | [**ListClusterScores**](docs/ClustersAPI.md#listclusterscores) | **Get** /v1/api/clusters/{id}/scores | List what the scorers of a cluster made of its runs
*ClustersAPI* | [**ListClusterStageItems**](docs/ClustersAPI.md#listclusterstageitems) | **Get** /v1/api/clusters/{id}/work/{stage} | List what is in one stage of a cluster
*ClustersAPI* | [**ListClusterTemplates**](docs/ClustersAPI.md#listclustertemplates) | **Get** /v1/api/clusters/templates | List the public cluster templates
*ClustersAPI* | [**ListClusterTriggers**](docs/ClustersAPI.md#listclustertriggers) | **Get** /v1/api/clusters/{id}/triggers | List what each trigger of a cluster does across its projects
*ClustersAPI* | [**ListClusters**](docs/ClustersAPI.md#listclusters) | **Get** /v1/api/clusters | List the clusters of the workspace
*ClustersAPI* | [**ListProjectClusterReferences**](docs/ClustersAPI.md#listprojectclusterreferences) | **Get** /v1/api/projects/{id}/clusters/references | List the shared clusters a project uses
*ClustersAPI* | [**ListProjectClusterTriggers**](docs/ClustersAPI.md#listprojectclustertriggers) | **Get** /v1/api/projects/{id}/clusters/triggers | List what each cluster trigger of a project does
*ClustersAPI* | [**ListProjectClusters**](docs/ClustersAPI.md#listprojectclusters) | **Get** /v1/api/projects/{id}/clusters | List the clusters of a project
*ClustersAPI* | [**ListRuns**](docs/ClustersAPI.md#listruns) | **Get** /v1/api/runs | List the runs of the workspace
*ClustersAPI* | [**OpenClusterBenchmarkFixPullRequest**](docs/ClustersAPI.md#openclusterbenchmarkfixpullrequest) | **Post** /v1/api/clusters/{id}/benchmark-runs/{runId}/fix-pr | Open one repair pull request for a benchmark regression
*ClustersAPI* | [**StartClusterBenchmarkRun**](docs/ClustersAPI.md#startclusterbenchmarkrun) | **Post** /v1/api/clusters/{id}/benchmarks/{name}/runs | Start a benchmark run on a project
*ClustersAPI* | [**StopClusterBenchmarkRun**](docs/ClustersAPI.md#stopclusterbenchmarkrun) | **Post** /v1/api/clusters/{id}/benchmark-runs/{runId}/stop | Stop a benchmark run
*ClustersAPI* | [**UpdateCluster**](docs/ClustersAPI.md#updatecluster) | **Patch** /v1/api/clusters/{id} | Rename a workspace cluster
*ClustersAPI* | [**WriteClusterFiles**](docs/ClustersAPI.md#writeclusterfiles) | **Put** /v1/api/clusters/{id}/files | Replace the files of a workspace cluster
*CoderAccountsAPI* | [**CancelCoderAccountConnect**](docs/CoderAccountsAPI.md#cancelcoderaccountconnect) | **Delete** /v1/api/coder-accounts/connect/{sessionId} | Cancel subscription sign-in
*CoderAccountsAPI* | [**CompleteCoderAccountConnect**](docs/CoderAccountsAPI.md#completecoderaccountconnect) | **Post** /v1/api/coder-accounts/connect/{sessionId}/complete | Finish subscription sign-in or poll device authorization
*CoderAccountsAPI* | [**CreateCoderAccount**](docs/CoderAccountsAPI.md#createcoderaccount) | **Post** /v1/api/coder-accounts | Import a subscription credential or custom API key
*CoderAccountsAPI* | [**DeleteCoderAccount**](docs/CoderAccountsAPI.md#deletecoderaccount) | **Delete** /v1/api/coder-accounts/{id} | Remove an account and its credential
*CoderAccountsAPI* | [**GetCoderAccountFunding**](docs/CoderAccountsAPI.md#getcoderaccountfunding) | **Get** /v1/api/coder-accounts/funding | Check who pays for each harness before handing work to Autopilot
*CoderAccountsAPI* | [**GetCoderAccountModels**](docs/CoderAccountsAPI.md#getcoderaccountmodels) | **Get** /v1/api/coder-accounts/{id}/models | Read cached models advertised by an account
*CoderAccountsAPI* | [**ListCoderAccounts**](docs/CoderAccountsAPI.md#listcoderaccounts) | **Get** /v1/api/coder-accounts | List safe harness accounts
*CoderAccountsAPI* | [**ReconnectCoderAccount**](docs/CoderAccountsAPI.md#reconnectcoderaccount) | **Put** /v1/api/coder-accounts/{id}/credential | Replace an account credential
*CoderAccountsAPI* | [**RefreshCoderAccountModels**](docs/CoderAccountsAPI.md#refreshcoderaccountmodels) | **Post** /v1/api/coder-accounts/{id}/models/refresh | Refresh an account&#39;s advertised models
*CoderAccountsAPI* | [**StartCoderAccountConnect**](docs/CoderAccountsAPI.md#startcoderaccountconnect) | **Post** /v1/api/coder-accounts/connect | Start subscription sign-in
*CoderAccountsAPI* | [**TestCoderAccount**](docs/CoderAccountsAPI.md#testcoderaccount) | **Post** /v1/api/coder-accounts/{id}/test | Check a Claude or Codex API key
*CoderAccountsAPI* | [**UpdateCoderAccount**](docs/CoderAccountsAPI.md#updatecoderaccount) | **Patch** /v1/api/coder-accounts/{id} | Rename, share or enable an account
*CrmAPI* | [**AddCrmNote**](docs/CrmAPI.md#addcrmnote) | **Post** /v1/api/crm/notes | Add a note to a deal, contact or client timeline
*CrmAPI* | [**CreateCrmContact**](docs/CrmAPI.md#createcrmcontact) | **Post** /v1/api/crm/contacts | Create a contact
*CrmAPI* | [**CreateCrmDeal**](docs/CrmAPI.md#createcrmdeal) | **Post** /v1/api/crm/deals | Create a deal
*CrmAPI* | [**GetCrmClientRecord**](docs/CrmAPI.md#getcrmclientrecord) | **Get** /v1/api/crm/clients/{clientAccountId} | Show a client&#39;s record: deals, contacts, timeline, projects and invoices
*CrmAPI* | [**GetCrmPipeline**](docs/CrmAPI.md#getcrmpipeline) | **Get** /v1/api/crm/pipeline | Show the pipeline board and the last 30 days of outbound
*CrmAPI* | [**ListCrmContacts**](docs/CrmAPI.md#listcrmcontacts) | **Get** /v1/api/crm/contacts | List contacts
*CrmAPI* | [**RegenerateCrmDealSuggestion**](docs/CrmAPI.md#regeneratecrmdealsuggestion) | **Post** /v1/api/crm/deals/{dealId}/suggestion/regenerate | Have the agent write a new suggested next step and draft
*CrmAPI* | [**SetCrmDealSuggestion**](docs/CrmAPI.md#setcrmdealsuggestion) | **Put** /v1/api/crm/deals/{dealId}/suggestion | Replace a deal&#39;s suggested next step and draft with your own
*CrmAPI* | [**SetCrmStageProbability**](docs/CrmAPI.md#setcrmstageprobability) | **Put** /v1/api/crm/pipeline/stages/{stage}/probability | Set the forecast odds of an open pipeline stage
*CrmAPI* | [**UpdateCrmDeal**](docs/CrmAPI.md#updatecrmdeal) | **Patch** /v1/api/crm/deals/{dealId} | Move a deal or edit its value, owner and next step
*CyclesAPI* | [**AddCycleTask**](docs/CyclesAPI.md#addcycletask) | **Post** /v1/api/cycles/{id}/tasks | Add a task to a cycle
*CyclesAPI* | [**AssignCycle**](docs/CyclesAPI.md#assigncycle) | **Patch** /v1/api/cycles/{id}/assign | Hand a cycle to a teammate
*CyclesAPI* | [**ContinueBranchCycle**](docs/CyclesAPI.md#continuebranchcycle) | **Post** /v1/api/cycles/{id}/continue | Admit a branch cycle once its branch is at the pushed commit
*CyclesAPI* | [**CreateCycleReviewComment**](docs/CyclesAPI.md#createcyclereviewcomment) | **Post** /v1/api/cycles/{id}/review/comments | Comment on a cycle&#39;s review
*CyclesAPI* | [**CreateDirectCycle**](docs/CyclesAPI.md#createdirectcycle) | **Post** /v1/api/cycles/direct | Create a separate cycle
*CyclesAPI* | [**CreateLocalCycle**](docs/CyclesAPI.md#createlocalcycle) | **Post** /v1/api/cycles/local | Create a cycle that runs on this device
*CyclesAPI* | [**CreateLocalCycleCredential**](docs/CyclesAPI.md#createlocalcyclecredential) | **Post** /v1/api/cycles/{id}/local/credential | Make the credential a cycle on this device reports with
*CyclesAPI* | [**DeleteCycle**](docs/CyclesAPI.md#deletecycle) | **Delete** /v1/api/cycles/{id} | Delete a draft or failed cycle
*CyclesAPI* | [**DeleteCycleTask**](docs/CyclesAPI.md#deletecycletask) | **Delete** /v1/api/cycles/{id}/tasks/{taskId} | Remove a task from a cycle
*CyclesAPI* | [**DeliverCycle**](docs/CyclesAPI.md#delivercycle) | **Post** /v1/api/cycles/{id}/deliver | Deliver a cycle you drive
*CyclesAPI* | [**ExecuteCycle**](docs/CyclesAPI.md#executecycle) | **Post** /v1/api/cycles/{id}/execute | Run a cycle&#39;s lifecycle
*CyclesAPI* | [**GetCampaignNumbers**](docs/CyclesAPI.md#getcampaignnumbers) | **Get** /v1/api/cycles/campaign-numbers | Read campaign counts
*CyclesAPI* | [**GetCycle**](docs/CyclesAPI.md#getcycle) | **Get** /v1/api/cycles/{id} | Get one cycle with its tasks
*CyclesAPI* | [**GetCycleArtifactUrl**](docs/CyclesAPI.md#getcycleartifacturl) | **Get** /v1/api/cycles/{id}/artifacts/{filename} | Get a signed download URL for one cycle artifact
*CyclesAPI* | [**GetCycleE2eReport**](docs/CyclesAPI.md#getcyclee2ereport) | **Get** /v1/api/cycles/{id}/e2e | The cycle&#39;s user-side verification: journeys, outcomes and evidence keys
*CyclesAPI* | [**GetCycleReviewEvidence**](docs/CyclesAPI.md#getcyclereviewevidence) | **Get** /v1/api/cycles/{id}/review | Get the verified review evidence for a cycle
*CyclesAPI* | [**GetCycleTerminalAccess**](docs/CyclesAPI.md#getcycleterminalaccess) | **Get** /v1/api/cycles/{id}/terminal | Open an interactive shell for the cycle on its Cloud Machine
*CyclesAPI* | [**GetCycleTimeline**](docs/CyclesAPI.md#getcycletimeline) | **Get** /v1/api/cycles/{id}/timeline | List a cycle&#39;s events plus its tasks&#39;
*CyclesAPI* | [**GetCycleUsage**](docs/CyclesAPI.md#getcycleusage) | **Get** /v1/api/cycles/{id}/usage | Get the cycle&#39;s cost and token roll-up
*CyclesAPI* | [**ListCycleApprovals**](docs/CyclesAPI.md#listcycleapprovals) | **Get** /v1/api/cycles/{id}/approvals | List a cycle&#39;s approvals
*CyclesAPI* | [**ListCycleArtifacts**](docs/CyclesAPI.md#listcycleartifacts) | **Get** /v1/api/cycles/{id}/artifacts | List a cycle&#39;s stored artifacts
*CyclesAPI* | [**ListCycleEvents**](docs/CyclesAPI.md#listcycleevents) | **Get** /v1/api/cycles/{id}/events | List a cycle&#39;s own events
*CyclesAPI* | [**ListCycleMessages**](docs/CyclesAPI.md#listcyclemessages) | **Get** /v1/api/cycles/{id}/messages | Read a cycle&#39;s conversation
*CyclesAPI* | [**ListCycleReviewComments**](docs/CyclesAPI.md#listcyclereviewcomments) | **Get** /v1/api/cycles/{id}/review/comments | List the review comments on a cycle
*CyclesAPI* | [**ListCycleRunActivity**](docs/CyclesAPI.md#listcyclerunactivity) | **Get** /v1/api/cycles/{id}/runs/{runId}/activity | Read one run&#39;s recorded activity a page at a time
*CyclesAPI* | [**ListCycleRuns**](docs/CyclesAPI.md#listcycleruns) | **Get** /v1/api/cycles/{id}/runs | List every run of a cycle
*CyclesAPI* | [**ListCycles**](docs/CyclesAPI.md#listcycles) | **Get** /v1/api/cycles | List cycles
*CyclesAPI* | [**MoveLocalCycle**](docs/CyclesAPI.md#movelocalcycle) | **Patch** /v1/api/cycles/{id}/local | Mark a cycle on this device done, or remove it
*CyclesAPI* | [**OpenBranchCycle**](docs/CyclesAPI.md#openbranchcycle) | **Post** /v1/api/cycles/from-branch | Open a cycle from a pushed branch
*CyclesAPI* | [**RecordLocalCycleActivity**](docs/CyclesAPI.md#recordlocalcycleactivity) | **Post** /v1/api/cycles/{id}/local/activity | Report what the agent on this device is doing
*CyclesAPI* | [**RequestCycleRevision**](docs/CyclesAPI.md#requestcyclerevision) | **Post** /v1/api/cycles/{id}/review/request-revision | Ask the cycle&#39;s build agent to address the open comments
*CyclesAPI* | [**SendCycleMessage**](docs/CyclesAPI.md#sendcyclemessage) | **Post** /v1/api/cycles/{id}/messages | Send a message to a cycle&#39;s harness
*CyclesAPI* | [**StopCycle**](docs/CyclesAPI.md#stopcycle) | **Post** /v1/api/cycles/{id}/stop | Stop a running cycle
*CyclesAPI* | [**SubmitRequest**](docs/CyclesAPI.md#submitrequest) | **Post** /v1/api/requests | Submit a request
*CyclesAPI* | [**UpdateCycle**](docs/CyclesAPI.md#updatecycle) | **Patch** /v1/api/cycles/{id} | Update a cycle&#39;s title, description or target branch
*CyclesAPI* | [**UpdateCycleReviewComment**](docs/CyclesAPI.md#updatecyclereviewcomment) | **Patch** /v1/api/cycles/{id}/review/comments/{commentId} | Resolve or reopen a cycle review comment
*CyclesAPI* | [**UpdateCycleTask**](docs/CyclesAPI.md#updatecycletask) | **Patch** /v1/api/cycles/{id}/tasks/{taskId} | Update a task inside a cycle
*CyclesAPI* | [**WatchCycleBuild**](docs/CyclesAPI.md#watchcyclebuild) | **Get** /v1/api/cycles/{id}/build/events | Watch the cycle&#39;s build agent run as Server-Sent Events
*CyclesAPI* | [**WatchCycleReview**](docs/CyclesAPI.md#watchcyclereview) | **Get** /v1/api/cycles/{id}/review/events | Watch the cycle&#39;s review agent run as Server-Sent Events
*CyclesAPI* | [**WatchCycleRun**](docs/CyclesAPI.md#watchcyclerun) | **Get** /v1/api/cycles/{id}/runs/{runId}/events | Watch one run&#39;s activity as Server-Sent Events
*DeliverablesAPI* | [**ApplyDeliverablePreparation**](docs/DeliverablesAPI.md#applydeliverablepreparation) | **Post** /v1/api/deliverables/packages/{deliverableId}/preparations/{jobId}/apply | Apply a prepared candidate after concurrent draft edits
*DeliverablesAPI* | [**CreateDeliverablePackage**](docs/DeliverablesAPI.md#createdeliverablepackage) | **Post** /v1/api/deliverables/packages | Create a client review package draft
*DeliverablesAPI* | [**DecideDeliverableApproval**](docs/DeliverablesAPI.md#decidedeliverableapproval) | **Post** /v1/api/deliverables/{cycleId}/approvals/{approvalId}/decide | Record the customer&#39;s decision
*DeliverablesAPI* | [**DecideDeliverablePackageApproval**](docs/DeliverablesAPI.md#decidedeliverablepackageapproval) | **Post** /v1/api/deliverables/packages/{deliverableId}/approvals/{approvalId}/decide | Record a decision on a published package version
*DeliverablesAPI* | [**GenerateDeliverableSuggestions**](docs/DeliverablesAPI.md#generatedeliverablesuggestions) | **Post** /v1/api/deliverables/packages/suggestions | Suggest coherent review milestones
*DeliverablesAPI* | [**GetDeliverable**](docs/DeliverablesAPI.md#getdeliverable) | **Get** /v1/api/deliverables/{cycleId} | Get one deliverable with its derived progress
*DeliverablesAPI* | [**GetDeliverablePackage**](docs/DeliverablesAPI.md#getdeliverablepackage) | **Get** /v1/api/deliverables/packages/{deliverableId} | Read a client review package
*DeliverablesAPI* | [**GetDeliverablePackageRecording**](docs/DeliverablesAPI.md#getdeliverablepackagerecording) | **Get** /v1/api/deliverables/packages/{deliverableId}/recording | Read the published package recording
*DeliverablesAPI* | [**GetDeliverablePreparation**](docs/DeliverablesAPI.md#getdeliverablepreparation) | **Get** /v1/api/deliverables/packages/{deliverableId}/preparations/{jobId} | Read preparation progress and candidate
*DeliverablesAPI* | [**GetDeliverablePreparationRecording**](docs/DeliverablesAPI.md#getdeliverablepreparationrecording) | **Get** /v1/api/deliverables/packages/{deliverableId}/preparations/{jobId}/recording | Read an agency preparation recording
*DeliverablesAPI* | [**GetDeliverableSuggestions**](docs/DeliverablesAPI.md#getdeliverablesuggestions) | **Get** /v1/api/deliverables/packages/suggestions | Read private milestone suggestions
*DeliverablesAPI* | [**ListDeliverableApprovals**](docs/DeliverablesAPI.md#listdeliverableapprovals) | **Get** /v1/api/deliverables/{cycleId}/approvals | List the decisions asked about a deliverable
*DeliverablesAPI* | [**ListDeliverablePackageApprovals**](docs/DeliverablesAPI.md#listdeliverablepackageapprovals) | **Get** /v1/api/deliverables/packages/{deliverableId}/approvals | Read package review decisions
*DeliverablesAPI* | [**ListDeliverablePackages**](docs/DeliverablesAPI.md#listdeliverablepackages) | **Get** /v1/api/deliverables/packages | List client review packages
*DeliverablesAPI* | [**ListDeliverablePreparations**](docs/DeliverablesAPI.md#listdeliverablepreparations) | **Get** /v1/api/deliverables/packages/{deliverableId}/preparations | Read agency preparation history
*DeliverablesAPI* | [**ListDeliverables**](docs/DeliverablesAPI.md#listdeliverables) | **Get** /v1/api/deliverables | List deliverables
*DeliverablesAPI* | [**PublishDeliverable**](docs/DeliverablesAPI.md#publishdeliverable) | **Post** /v1/api/deliverables/{cycleId}/publish | Publish a deliverable to the customer
*DeliverablesAPI* | [**PublishDeliverablePackage**](docs/DeliverablesAPI.md#publishdeliverablepackage) | **Post** /v1/api/deliverables/packages/{deliverableId}/publish | Publish an immutable client review version
*DeliverablesAPI* | [**RequestDeliverableApproval**](docs/DeliverablesAPI.md#requestdeliverableapproval) | **Post** /v1/api/deliverables/{cycleId}/approvals | Ask a reviewer to decide
*DeliverablesAPI* | [**RequestDeliverablePackageApproval**](docs/DeliverablesAPI.md#requestdeliverablepackageapproval) | **Post** /v1/api/deliverables/packages/{deliverableId}/approvals | Request a client review of the published package
*DeliverablesAPI* | [**StartDeliverablePreparation**](docs/DeliverablesAPI.md#startdeliverablepreparation) | **Post** /v1/api/deliverables/packages/{deliverableId}/preparations | Prepare recorded integrated review evidence
*DeliverablesAPI* | [**UnpublishDeliverable**](docs/DeliverablesAPI.md#unpublishdeliverable) | **Post** /v1/api/deliverables/{cycleId}/unpublish | Withdraw a deliverable from the customer
*DeliverablesAPI* | [**UnpublishDeliverablePackage**](docs/DeliverablesAPI.md#unpublishdeliverablepackage) | **Post** /v1/api/deliverables/packages/{deliverableId}/unpublish | Withdraw a review package
*DeliverablesAPI* | [**UpdateDeliverablePackage**](docs/DeliverablesAPI.md#updatedeliverablepackage) | **Put** /v1/api/deliverables/packages/{deliverableId} | Save review package draft
*DeliverablesAPI* | [**UpsertDeliverable**](docs/DeliverablesAPI.md#upsertdeliverable) | **Put** /v1/api/deliverables/{cycleId} | Create or update a deliverable
*DeploymentsAPI* | [**DeployProduction**](docs/DeploymentsAPI.md#deployproduction) | **Post** /v1/api/deployments | Deploy a project to production
*DeploymentsAPI* | [**GetDeployment**](docs/DeploymentsAPI.md#getdeployment) | **Get** /v1/api/deployments/{id} | Get one deployment
*DeploymentsAPI* | [**GetProductionCustomDomain**](docs/DeploymentsAPI.md#getproductioncustomdomain) | **Get** /v1/api/deployments/custom-domain | Check the production deployment&#39;s custom domain
*DeploymentsAPI* | [**ListDeployments**](docs/DeploymentsAPI.md#listdeployments) | **Get** /v1/api/deployments | List deployments
*DeploymentsAPI* | [**SetProductionCustomDomain**](docs/DeploymentsAPI.md#setproductioncustomdomain) | **Put** /v1/api/deployments/custom-domain | Connect or remove the production deployment&#39;s custom domain
*DeploymentsAPI* | [**TouchDeployment**](docs/DeploymentsAPI.md#touchdeployment) | **Post** /v1/api/deployments/{id}/touch | Extend a preview&#39;s time to live
*EnvironmentsAPI* | [**CreateProjectEnvironment**](docs/EnvironmentsAPI.md#createprojectenvironment) | **Post** /v1/api/environments/project/{projectId} | Create an environment
*EnvironmentsAPI* | [**DeleteProjectEnvironment**](docs/EnvironmentsAPI.md#deleteprojectenvironment) | **Delete** /v1/api/environments/project/{projectId}/{id} | Delete an environment
*EnvironmentsAPI* | [**ListProjectEnvironments**](docs/EnvironmentsAPI.md#listprojectenvironments) | **Get** /v1/api/environments/project/{projectId} | List a project&#39;s environments
*EnvironmentsAPI* | [**UpdateProjectEnvironment**](docs/EnvironmentsAPI.md#updateprojectenvironment) | **Patch** /v1/api/environments/project/{projectId}/{id} | Update an environment
*EventsAPI* | [**GetActivitySummary**](docs/EventsAPI.md#getactivitysummary) | **Get** /v1/api/events/summary | Summarize recorded workspace activity
*EventsAPI* | [**ListEvents**](docs/EventsAPI.md#listevents) | **Get** /v1/api/events | List activity events
*FeedbackAPI* | [**SubmitFeedback**](docs/FeedbackAPI.md#submitfeedback) | **Post** /v1/api/feedback | Send product feedback to the hlix team
*FollowsAPI* | [**CreateFollow**](docs/FollowsAPI.md#createfollow) | **Post** /v1/api/follows | Follow a project or a cycle
*FollowsAPI* | [**DeleteFollow**](docs/FollowsAPI.md#deletefollow) | **Delete** /v1/api/follows/{targetType}/{targetId} | Stop following
*FollowsAPI* | [**ListFollows**](docs/FollowsAPI.md#listfollows) | **Get** /v1/api/follows | List what you follow
*GithubAPI* | [**CheckGithubRepositoryReachable**](docs/GithubAPI.md#checkgithubrepositoryreachable) | **Get** /v1/api/github/reachable | Check whether this workspace&#39;s GitHub connection can reach a repository
*GrowthAPI* | [**AddGrowthIndexLeads**](docs/GrowthAPI.md#addgrowthindexleads) | **Post** /v1/api/growth/projects/{projectId}/index-leads | Add people and companies from Hlix&#39;s shared index to a growth project
*GrowthAPI* | [**AddGrowthSuppressions**](docs/GrowthAPI.md#addgrowthsuppressions) | **Post** /v1/api/growth/suppressions | Add addresses and domains to the do-not-contact list
*GrowthAPI* | [**ApproveGrowthBatch**](docs/GrowthAPI.md#approvegrowthbatch) | **Post** /v1/api/growth/projects/{projectId}/batches/{batchId}/approve | Release a researched lead list before its review deadline
*GrowthAPI* | [**ApproveGrowthMessage**](docs/GrowthAPI.md#approvegrowthmessage) | **Post** /v1/api/growth/messages/{messageId}/approve | Approve a drafted email, optionally edited, so it sends
*GrowthAPI* | [**CancelManagedMailboxHosting**](docs/GrowthAPI.md#cancelmanagedmailboxhosting) | **Post** /v1/api/growth/managed-mailboxes/resources/{resourceId}/cancel-hosting | Block new cold sends immediately and request hosting cancellation
*GrowthAPI* | [**CancelManagedMailboxWarmup**](docs/GrowthAPI.md#cancelmanagedmailboxwarmup) | **Post** /v1/api/growth/managed-mailboxes/resources/{resourceId}/cancel-warmup | Cancel warmup separately from mailbox hosting
*GrowthAPI* | [**CheckGrowthMailboxDns**](docs/GrowthAPI.md#checkgrowthmailboxdns) | **Get** /v1/api/growth/mailboxes/{mailboxId}/dns | Check the mailbox domain&#39;s SPF, DKIM and DMARC records
*GrowthAPI* | [**CheckGrowthMailboxesDns**](docs/GrowthAPI.md#checkgrowthmailboxesdns) | **Get** /v1/api/growth/mailboxes/dns | Check the SPF, DKIM and DMARC records of every connected mailbox
*GrowthAPI* | [**ClassifyGrowthMessage**](docs/GrowthAPI.md#classifygrowthmessage) | **Patch** /v1/api/growth/messages/{messageId} | Sort a reply by hand
*GrowthAPI* | [**CompareGrowthProviders**](docs/GrowthAPI.md#comparegrowthproviders) | **Post** /v1/api/growth/chains/find_email/compare | Run two email finders on the same sample of the workspace&#39;s leads
*GrowthAPI* | [**ConnectGrowthMailbox**](docs/GrowthAPI.md#connectgrowthmailbox) | **Post** /v1/api/growth/mailboxes/connect | Start connecting a Google or Microsoft mailbox to send from
*GrowthAPI* | [**ConnectGrowthSendkit**](docs/GrowthAPI.md#connectgrowthsendkit) | **Post** /v1/api/growth/sendkit/connect | Verify and bind the deployment-configured SendKit workspace
*GrowthAPI* | [**CreateGrowthPlay**](docs/GrowthAPI.md#creategrowthplay) | **Post** /v1/api/growth/projects/{projectId}/plays | Create one campaign
*GrowthAPI* | [**CreateGrowthProject**](docs/GrowthAPI.md#creategrowthproject) | **Post** /v1/api/growth/projects | Create a growth project from a website and start its research run
*GrowthAPI* | [**DeleteManagedMailboxDraft**](docs/GrowthAPI.md#deletemanagedmailboxdraft) | **Delete** /v1/api/growth/managed-mailboxes/draft | Delete the unfinished domain and mailbox order
*GrowthAPI* | [**DisconnectGrowthMailbox**](docs/GrowthAPI.md#disconnectgrowthmailbox) | **Delete** /v1/api/growth/mailboxes/{mailboxId} | Disconnect a mailbox and revoke its access
*GrowthAPI* | [**DownloadGrowthLeadExport**](docs/GrowthAPI.md#downloadgrowthleadexport) | **Get** /v1/api/growth/projects/{projectId}/lead-exports/{exportId} | Download a project&#39;s lead CSV export
*GrowthAPI* | [**ExportGrowthLeads**](docs/GrowthAPI.md#exportgrowthleads) | **Post** /v1/api/growth/projects/{projectId}/leads/export | Export all matching leads to CSV
*GrowthAPI* | [**ExportGrowthSent**](docs/GrowthAPI.md#exportgrowthsent) | **Get** /v1/api/growth/projects/{projectId}/sent/export | Download everyone an email left for as CSV
*GrowthAPI* | [**GetGrowthCampaignProgress**](docs/GrowthAPI.md#getgrowthcampaignprogress) | **Get** /v1/api/growth/projects/{projectId}/plays/{playId}/progress | What a campaign did and what is next
*GrowthAPI* | [**GetGrowthEmails**](docs/GrowthAPI.md#getgrowthemails) | **Get** /v1/api/growth/projects/{projectId}/emails | A campaign&#39;s email sequence: instructions, the next emails and variant results
*GrowthAPI* | [**GetGrowthEnrichPrice**](docs/GrowthAPI.md#getgrowthenrichprice) | **Get** /v1/api/growth/enrich | Hlix Enrich price: what one email sent to a lead built on Hlix&#39;s data costs
*GrowthAPI* | [**GetGrowthFoundCompanies**](docs/GrowthAPI.md#getgrowthfoundcompanies) | **Get** /v1/api/growth/projects/{projectId}/plays/{playId}/found | The companies a campaign&#39;s newest search found, while it works
*GrowthAPI* | [**GetGrowthIndexStats**](docs/GrowthAPI.md#getgrowthindexstats) | **Get** /v1/api/growth/index | The size of Hlix&#39;s shared company index and how many of the workspace&#39;s companies it supplied
*GrowthAPI* | [**GetGrowthLeadSegments**](docs/GrowthAPI.md#getgrowthleadsegments) | **Get** /v1/api/growth/projects/{projectId}/segments | Count the companies and people found, by country, size and role
*GrowthAPI* | [**GetGrowthOverview**](docs/GrowthAPI.md#getgrowthoverview) | **Get** /v1/api/growth/projects/{projectId}/overview | A growth project&#39;s outreach, replies, hot leads and spend, with what waits for a person
*GrowthAPI* | [**GetGrowthProject**](docs/GrowthAPI.md#getgrowthproject) | **Get** /v1/api/growth/projects/{projectId} | Show a growth project&#39;s brain, campaigns and last run
*GrowthAPI* | [**GetGrowthSendingSchedule**](docs/GrowthAPI.md#getgrowthsendingschedule) | **Get** /v1/api/growth/projects/{projectId}/sending-schedule | Resolve project and campaign sending schedules
*GrowthAPI* | [**GetGrowthSendkitConnection**](docs/GrowthAPI.md#getgrowthsendkitconnection) | **Get** /v1/api/growth/sendkit | Inspect the workspace&#39;s SendKit connection and mailbox inventory
*GrowthAPI* | [**GetGrowthSettings**](docs/GrowthAPI.md#getgrowthsettings) | **Get** /v1/api/growth/settings | The workspace&#39;s growth settings and this month&#39;s growth spend
*GrowthAPI* | [**GetGrowthSpend**](docs/GrowthAPI.md#getgrowthspend) | **Get** /v1/api/growth/projects/{projectId}/spend | Show each campaign&#39;s data-provider spend for today and the last 30 days
*GrowthAPI* | [**GetGrowthThread**](docs/GrowthAPI.md#getgrowththread) | **Get** /v1/api/growth/leads/{leadId}/thread | Show a lead&#39;s whole email thread, drafts included
*GrowthAPI* | [**GetManagedMailboxConfiguration**](docs/GrowthAPI.md#getmanagedmailboxconfiguration) | **Get** /v1/api/growth/managed-mailboxes/configuration | Read managed mailbox configuration and commercial readiness
*GrowthAPI* | [**GetManagedMailboxOrder**](docs/GrowthAPI.md#getmanagedmailboxorder) | **Get** /v1/api/growth/managed-mailboxes/orders/{orderId} | Read a saved managed mailbox order
*GrowthAPI* | [**GetManagedMailboxOverview**](docs/GrowthAPI.md#getmanagedmailboxoverview) | **Get** /v1/api/growth/managed-mailboxes/overview | Read what was sent in the last 14 days, the sender names and the unfinished order
*GrowthAPI* | [**GetManagedMailboxPrice**](docs/GrowthAPI.md#getmanagedmailboxprice) | **Get** /v1/api/growth/managed-mailboxes/price | Read what one mailbox costs a month
*GrowthAPI* | [**ImportManagedMailboxes**](docs/GrowthAPI.md#importmanagedmailboxes) | **Post** /v1/api/growth/managed-mailboxes/import | Connect existing InboxKit domains and mailboxes without purchasing them again
*GrowthAPI* | [**ListGrowthBatches**](docs/GrowthAPI.md#listgrowthbatches) | **Get** /v1/api/growth/projects/{projectId}/batches | Research lists and their twelve-hour review deadlines
*GrowthAPI* | [**ListGrowthChains**](docs/GrowthAPI.md#listgrowthchains) | **Get** /v1/api/growth/chains | Each capability&#39;s data-provider order and how each provider did in the last 7 days
*GrowthAPI* | [**ListGrowthCitableProjects**](docs/GrowthAPI.md#listgrowthcitableprojects) | **Get** /v1/api/growth/citable-projects | List the finished delivery projects a growth brain may quote
*GrowthAPI* | [**ListGrowthCompanies**](docs/GrowthAPI.md#listgrowthcompanies) | **Get** /v1/api/growth/projects/{projectId}/companies | List the companies of the matching leads
*GrowthAPI* | [**ListGrowthInbox**](docs/GrowthAPI.md#listgrowthinbox) | **Get** /v1/api/growth/projects/{projectId}/inbox | List a growth project&#39;s email threads, one per lead
*GrowthAPI* | [**ListGrowthLeads**](docs/GrowthAPI.md#listgrowthleads) | **Get** /v1/api/growth/projects/{projectId}/leads | List a growth project&#39;s leads with their evidence and provenance
*GrowthAPI* | [**ListGrowthMailboxes**](docs/GrowthAPI.md#listgrowthmailboxes) | **Get** /v1/api/growth/mailboxes | List the workspace&#39;s sending mailboxes with their warm-up and today&#39;s sends
*GrowthAPI* | [**ListGrowthProviders**](docs/GrowthAPI.md#listgrowthproviders) | **Get** /v1/api/growth/providers | List growth data providers and the workspace&#39;s key state
*GrowthAPI* | [**ListGrowthSent**](docs/GrowthAPI.md#listgrowthsent) | **Get** /v1/api/growth/projects/{projectId}/sent | List everyone an email left for, newest first
*GrowthAPI* | [**ListGrowthSuppressions**](docs/GrowthAPI.md#listgrowthsuppressions) | **Get** /v1/api/growth/suppressions | List the do-not-contact list
*GrowthAPI* | [**ListManagedMailboxOrders**](docs/GrowthAPI.md#listmanagedmailboxorders) | **Get** /v1/api/growth/managed-mailboxes/orders | List managed mailbox orders
*GrowthAPI* | [**ListManagedMailboxResources**](docs/GrowthAPI.md#listmanagedmailboxresources) | **Get** /v1/api/growth/managed-mailboxes/resources | List managed domains and mailbox resources
*GrowthAPI* | [**OrderManagedMailboxes**](docs/GrowthAPI.md#ordermanagedmailboxes) | **Post** /v1/api/growth/managed-mailboxes/orders | Persist a managed mailbox order before provider dispatch
*GrowthAPI* | [**PreviewGrowthEmails**](docs/GrowthAPI.md#previewgrowthemails) | **Post** /v1/api/growth/projects/{projectId}/emails/preview | Write up to three leads&#39; emails with unsaved instructions, without storing or sending
*GrowthAPI* | [**PreviewGrowthLeadExport**](docs/GrowthAPI.md#previewgrowthleadexport) | **Post** /v1/api/growth/projects/{projectId}/leads/export/preview | What exporting the matching leads would cost, before exporting
*GrowthAPI* | [**QuoteManagedMailboxes**](docs/GrowthAPI.md#quotemanagedmailboxes) | **Post** /v1/api/growth/managed-mailboxes/quotes | Observe domain availability and recurring mailbox prices
*GrowthAPI* | [**ReconcileManagedMailboxOrder**](docs/GrowthAPI.md#reconcilemanagedmailboxorder) | **Post** /v1/api/growth/managed-mailboxes/orders/{orderId}/reconcile | Reconcile provider evidence without replaying uncertain purchases
*GrowthAPI* | [**RefineGrowthReply**](docs/GrowthAPI.md#refinegrowthreply) | **Post** /v1/api/growth/leads/{leadId}/refine-reply | Refine a reply against the lead thread and sourced project context without sending
*GrowthAPI* | [**RemoveGrowthProviderKey**](docs/GrowthAPI.md#removegrowthproviderkey) | **Delete** /v1/api/growth/providers/{provider}/key | Remove the workspace&#39;s own key for a growth provider
*GrowthAPI* | [**RemoveGrowthSuppression**](docs/GrowthAPI.md#removegrowthsuppression) | **Delete** /v1/api/growth/suppressions/{suppressionId} | Remove an entry a person added to the do-not-contact list
*GrowthAPI* | [**RemoveManagedMailboxDomain**](docs/GrowthAPI.md#removemanagedmailboxdomain) | **Post** /v1/api/growth/managed-mailboxes/resources/{resourceId}/remove-domain | Request domain removal without claiming a refund or renewal cancellation
*GrowthAPI* | [**RepairManagedMailboxResource**](docs/GrowthAPI.md#repairmanagedmailboxresource) | **Post** /v1/api/growth/managed-mailboxes/resources/{resourceId}/repair | Repair a failed resource step without repurchasing successful resources
*GrowthAPI* | [**RerunGrowthProject**](docs/GrowthAPI.md#rerungrowthproject) | **Post** /v1/api/growth/projects/{projectId}/runs | Run the website research again
*GrowthAPI* | [**ResearchGrowthPlay**](docs/GrowthAPI.md#researchgrowthplay) | **Post** /v1/api/growth/plays/{playId}/research | Find or resume leads for one campaign without repeating completed research
*GrowthAPI* | [**ResolveGrowthMessage**](docs/GrowthAPI.md#resolvegrowthmessage) | **Post** /v1/api/growth/messages/{messageId}/resolve | Record whether an email whose delivery was unknown went out
*GrowthAPI* | [**RetryGrowthCampaign**](docs/GrowthAPI.md#retrygrowthcampaign) | **Post** /v1/api/growth/plays/{playId}/retry | Write a campaign again after it could not be written
*GrowthAPI* | [**RewriteGrowthEmails**](docs/GrowthAPI.md#rewritegrowthemails) | **Post** /v1/api/growth/projects/{projectId}/emails/rewrite | Write the next few waiting emails again with today&#39;s instructions
*GrowthAPI* | [**SaveGrowthProviderKey**](docs/GrowthAPI.md#savegrowthproviderkey) | **Put** /v1/api/growth/providers/{provider}/key | Add or replace the workspace&#39;s own key for a growth provider
*GrowthAPI* | [**SaveManagedMailboxDraft**](docs/GrowthAPI.md#savemanagedmailboxdraft) | **Put** /v1/api/growth/managed-mailboxes/draft | Save the unfinished domain and mailbox order, without contact details
*GrowthAPI* | [**SearchGrowthIndex**](docs/GrowthAPI.md#searchgrowthindex) | **Get** /v1/api/growth/index/search | Search Hlix&#39;s shared index of companies and their people
*GrowthAPI* | [**SendGrowthReply**](docs/GrowthAPI.md#sendgrowthreply) | **Post** /v1/api/growth/leads/{leadId}/reply | Answer a lead in their thread from the mailbox that wrote to them
*GrowthAPI* | [**SetGrowthAutopilot**](docs/GrowthAPI.md#setgrowthautopilot) | **Put** /v1/api/growth/projects/{projectId}/autopilot | Turn the project&#39;s Smart limit on or off
*GrowthAPI* | [**SetGrowthEmailInstructions**](docs/GrowthAPI.md#setgrowthemailinstructions) | **Put** /v1/api/growth/projects/{projectId}/email-instructions | Set the project&#39;s default email instructions
*GrowthAPI* | [**SetGrowthProjectBudget**](docs/GrowthAPI.md#setgrowthprojectbudget) | **Put** /v1/api/growth/projects/{projectId}/daily-budget | Set or remove what all of a growth project&#39;s campaigns may spend per day
*GrowthAPI* | [**StartGrowthCampaign**](docs/GrowthAPI.md#startgrowthcampaign) | **Post** /v1/api/growth/projects/{projectId}/campaigns | Start a campaign from one sentence
*GrowthAPI* | [**UpdateGrowthBrain**](docs/GrowthAPI.md#updategrowthbrain) | **Put** /v1/api/growth/projects/{projectId}/brain | Replace the Company brain
*GrowthAPI* | [**UpdateGrowthChain**](docs/GrowthAPI.md#updategrowthchain) | **Put** /v1/api/growth/chains/{capability} | Set the order a capability tries its providers in, or go back to the default
*GrowthAPI* | [**UpdateGrowthLead**](docs/GrowthAPI.md#updategrowthlead) | **Patch** /v1/api/growth/leads/{leadId} | Disqualify a lead or return it to the queue
*GrowthAPI* | [**UpdateGrowthMailbox**](docs/GrowthAPI.md#updategrowthmailbox) | **Patch** /v1/api/growth/mailboxes/{mailboxId} | Change a mailbox&#39;s daily limit or warm-up start, or pause and resume it
*GrowthAPI* | [**UpdateGrowthPlay**](docs/GrowthAPI.md#updategrowthplay) | **Patch** /v1/api/growth/plays/{playId} | Edit or launch a campaign
*GrowthAPI* | [**UpdateGrowthProvider**](docs/GrowthAPI.md#updategrowthprovider) | **Patch** /v1/api/growth/providers/{provider} | Turn a growth provider on or off for the workspace, or change its settings
*GrowthAPI* | [**UpdateGrowthSendingSchedule**](docs/GrowthAPI.md#updategrowthsendingschedule) | **Patch** /v1/api/growth/projects/{projectId}/sending-schedule | Set or inherit a project&#39;s sending schedule
*GrowthAPI* | [**UpdateGrowthSettings**](docs/GrowthAPI.md#updategrowthsettings) | **Patch** /v1/api/growth/settings | Change the hard cap, the sending rules or the booking link
*GrowthAPI* | [**UploadGrowthLeadList**](docs/GrowthAPI.md#uploadgrowthleadlist) | **Post** /v1/api/growth/projects/{projectId}/lead-lists | Upload a lead list to a growth project
*HostingAPI* | [**GetWorkspaceHosting**](docs/HostingAPI.md#getworkspacehosting) | **Get** /v1/api/settings/hosting | Read the workspace&#39;s immutable hosting region
*HostingAPI* | [**ListHostingRegions**](docs/HostingAPI.md#listhostingregions) | **Get** /v1/api/hosting-regions | List configured regional entry points
*ImportsAPI* | [**ImportProjectAgent**](docs/ImportsAPI.md#importprojectagent) | **Post** /v1/api/projects/{id}/resources/agent | Create a project-scoped agent from local instructions
*ImportsAPI* | [**ImportProjectMcp**](docs/ImportsAPI.md#importprojectmcp) | **Post** /v1/api/projects/{id}/resources/mcp | Explicitly activate a validated MCP server for one project
*ImportsAPI* | [**ImportProjectSkill**](docs/ImportsAPI.md#importprojectskill) | **Post** /v1/api/projects/{id}/resources/skill | Activate a skill for one project
*LinearAPI* | [**DeleteProjectLinearBinding**](docs/LinearAPI.md#deleteprojectlinearbinding) | **Delete** /v1/api/integrations/linear/projects/{projectId} | Disconnect a source without changing existing cycles
*LinearAPI* | [**GetLinearCatalog**](docs/LinearAPI.md#getlinearcatalog) | **Get** /v1/api/integrations/linear/{installId}/catalog | List accessible Linear teams, projects and labels
*LinearAPI* | [**GetProjectLinearBinding**](docs/LinearAPI.md#getprojectlinearbinding) | **Get** /v1/api/integrations/linear/projects/{projectId} | Read a project&#39;s Linear source
*LinearAPI* | [**GetProjectLinearIssue**](docs/LinearAPI.md#getprojectlinearissue) | **Get** /v1/api/integrations/linear/projects/{projectId}/issues/{issueId} | Read an imported issue with its full Linear context
*LinearAPI* | [**ListLinearBindings**](docs/LinearAPI.md#listlinearbindings) | **Get** /v1/api/integrations/linear/bindings | List workspace Linear sources
*LinearAPI* | [**ListProjectLinearIssues**](docs/LinearAPI.md#listprojectlinearissues) | **Get** /v1/api/integrations/linear/projects/{projectId}/issues | List imported Linear issues and their work links
*LinearAPI* | [**SaveProjectLinearBinding**](docs/LinearAPI.md#saveprojectlinearbinding) | **Put** /v1/api/integrations/linear/projects/{projectId} | Save source filters and automatic or manual start behavior
*LinearAPI* | [**StartProjectLinearIssue**](docs/LinearAPI.md#startprojectlinearissue) | **Post** /v1/api/integrations/linear/projects/{projectId}/issues/{issueId}/start | Refresh an issue and send it to Hlix Autopilot
*LinearAPI* | [**SyncProjectLinearIssues**](docs/LinearAPI.md#syncprojectlinearissues) | **Post** /v1/api/integrations/linear/projects/{projectId}/sync | Import current matching open issues
*LocalMirrorsAPI* | [**EnqueueLocalMirrorSteer**](docs/LocalMirrorsAPI.md#enqueuelocalmirrorsteer) | **Post** /v1/api/local-mirrors/{id}/steer | Queue a teammate message for an opted-in local mirror
*LocalMirrorsAPI* | [**GetLocalMirrorDetail**](docs/LocalMirrorsAPI.md#getlocalmirrordetail) | **Get** /v1/api/local-mirrors/{id} | Read one local mirror with tier-appropriate transcript tail and recent steers
*LocalMirrorsAPI* | [**ListLocalMirrors**](docs/LocalMirrorsAPI.md#listlocalmirrors) | **Get** /v1/api/local-mirrors | List active opted-in local device mirrors for a project
*LocalMirrorsAPI* | [**ListPendingLocalMirrorSteers**](docs/LocalMirrorsAPI.md#listpendinglocalmirrorsteers) | **Get** /v1/api/local-mirrors/{id}/steers/pending | List pending teammate messages waiting for pickup by the owning device
*LocalMirrorsAPI* | [**ResolveLocalMirrorSteer**](docs/LocalMirrorsAPI.md#resolvelocalmirrorsteer) | **Post** /v1/api/local-mirrors/{id}/steers/{steerId}/resolve | Record the on-device DeviceAuthority outcome for a queued message
*LocalMirrorsAPI* | [**UpsertLocalMirror**](docs/LocalMirrorsAPI.md#upsertlocalmirror) | **Put** /v1/api/local-mirrors/{id} | Upsert or purge an owned local device mirror snapshot
*McpServersAPI* | [**ConnectMcpServer**](docs/McpServersAPI.md#connectmcpserver) | **Post** /v1/api/mcp-servers/{id}/connect | Start hosted OAuth for a remote MCP connection
*McpServersAPI* | [**ConnectMcpServerFromChat**](docs/McpServersAPI.md#connectmcpserverfromchat) | **Post** /v1/api/mcp-servers/from-chat | Connect a service from a chat&#39;s card
*McpServersAPI* | [**CreateMcpServer**](docs/McpServersAPI.md#createmcpserver) | **Post** /v1/api/mcp-servers | Register an MCP server
*McpServersAPI* | [**DeleteMcpServer**](docs/McpServersAPI.md#deletemcpserver) | **Delete** /v1/api/mcp-servers/{id} | Delete an MCP server
*McpServersAPI* | [**DisconnectMcpServer**](docs/McpServersAPI.md#disconnectmcpserver) | **Post** /v1/api/mcp-servers/{id}/disconnect | Disconnect OAuth and invalidate discovered tools
*McpServersAPI* | [**DiscoverMcpServer**](docs/McpServersAPI.md#discovermcpserver) | **Post** /v1/api/mcp-servers/{id}/discover | Discover and save the remote server tool catalog
*McpServersAPI* | [**GetMcpServer**](docs/McpServersAPI.md#getmcpserver) | **Get** /v1/api/mcp-servers/{id} | Get one MCP server
*McpServersAPI* | [**ListMcpServers**](docs/McpServersAPI.md#listmcpservers) | **Get** /v1/api/mcp-servers | List MCP servers in workspace or project scope
*McpServersAPI* | [**QualifyWesamServiceAgent**](docs/McpServersAPI.md#qualifywesamserviceagent) | **Post** /v1/api/mcp-servers/{id}/qualification | Assign a Wesam test run to the connected agent
*McpServersAPI* | [**SignInMcpServerFromPage**](docs/McpServersAPI.md#signinmcpserverfrompage) | **Post** /v1/api/mcp-servers/{id}/sign-in | Start sign-in and come back to a dashboard page
*McpServersAPI* | [**UpdateMcpServer**](docs/McpServersAPI.md#updatemcpserver) | **Patch** /v1/api/mcp-servers/{id} | Update an MCP server
*MemoriesAPI* | [**CreateMemory**](docs/MemoriesAPI.md#creatememory) | **Post** /v1/api/memories | Write a memory
*MemoriesAPI* | [**DeleteMemory**](docs/MemoriesAPI.md#deletememory) | **Delete** /v1/api/memories/{id} | Delete a memory
*MemoriesAPI* | [**ExtractCycleMemories**](docs/MemoriesAPI.md#extractcyclememories) | **Post** /v1/api/memories/extract/{cycleId} | Extract memories from a finished cycle
*MemoriesAPI* | [**GetMemory**](docs/MemoriesAPI.md#getmemory) | **Get** /v1/api/memories/{id} | Get one memory
*MemoriesAPI* | [**GetProjectKnowledge**](docs/MemoriesAPI.md#getprojectknowledge) | **Get** /v1/api/memories/project/{projectId} | Read learned knowledge and recording availability for one project
*MemoriesAPI* | [**ListMemories**](docs/MemoriesAPI.md#listmemories) | **Get** /v1/api/memories | List the workspace&#39;s memories
*MemoriesAPI* | [**SearchMemories**](docs/MemoriesAPI.md#searchmemories) | **Get** /v1/api/memories/search/{scope}/{scopeId} | Search one scope by meaning
*MemoriesAPI* | [**UpdateMemory**](docs/MemoriesAPI.md#updatememory) | **Patch** /v1/api/memories/{id} | Update a memory
*MentionsAPI* | [**GetProjectMentionRoster**](docs/MentionsAPI.md#getprojectmentionroster) | **Get** /v1/api/projects/{projectId}/mention-roster | List who this project&#39;s conversations can mention
*MentionsAPI* | [**ListUnreadMentions**](docs/MentionsAPI.md#listunreadmentions) | **Get** /v1/api/mentions | List the caller&#39;s unread mentions
*MentionsAPI* | [**MarkMentionsRead**](docs/MentionsAPI.md#markmentionsread) | **Post** /v1/api/mentions/read | Mark the caller&#39;s mentions read
*MobileProviderAPI* | [**GetMobileProvider**](docs/MobileProviderAPI.md#getmobileprovider) | **Get** /v1/api/mobile-provider | Read mobile emulators and devices billing configuration
*MobileProviderAPI* | [**RemoveMobileProviderKey**](docs/MobileProviderAPI.md#removemobileproviderkey) | **Delete** /v1/api/mobile-provider/key | Remove the key for new builds; existing resources retain their cleanup credentials
*MobileProviderAPI* | [**SaveMobileProviderKey**](docs/MobileProviderAPI.md#savemobileproviderkey) | **Put** /v1/api/mobile-provider/key | Verify and save a workspace Limrun key for new builds
*MobileProviderAPI* | [**TestMobileProviderKey**](docs/MobileProviderAPI.md#testmobileproviderkey) | **Post** /v1/api/mobile-provider/test | Check a supplied or saved Limrun key without allocating a device
*MobileProviderAPI* | [**ToggleMobileProvider**](docs/MobileProviderAPI.md#togglemobileprovider) | **Patch** /v1/api/mobile-provider | Choose workspace or Hlix funding for new mobile builds
*ModelConfigAPI* | [**ClearAiSettings**](docs/ModelConfigAPI.md#clearaisettings) | **Delete** /v1/api/model-config/{slot} | Clear one workspace settings group
*ModelConfigAPI* | [**ClearMediaSettings**](docs/ModelConfigAPI.md#clearmediasettings) | **Delete** /v1/api/model-config/media | Clear the workspace&#39;s media slot
*ModelConfigAPI* | [**ClearProjectAiSettings**](docs/ModelConfigAPI.md#clearprojectaisettings) | **Delete** /v1/api/model-config/projects/{projectId}/{slot} | Clear a project&#39;s override of one settings group
*ModelConfigAPI* | [**ClearProjectMediaSettings**](docs/ModelConfigAPI.md#clearprojectmediasettings) | **Delete** /v1/api/model-config/projects/{projectId}/media | Clear a project&#39;s override of the media slot
*ModelConfigAPI* | [**GetMediaSettings**](docs/ModelConfigAPI.md#getmediasettings) | **Get** /v1/api/model-config/media | Read the workspace&#39;s media slot
*ModelConfigAPI* | [**GetResolvedAiSettings**](docs/ModelConfigAPI.md#getresolvedaisettings) | **Get** /v1/api/model-config/resolved | Resolve the workspace&#39;s AI settings, with provenance
*ModelConfigAPI* | [**GetResolvedProjectAiSettings**](docs/ModelConfigAPI.md#getresolvedprojectaisettings) | **Get** /v1/api/model-config/projects/{projectId}/resolved | Resolve a project&#39;s AI settings, with provenance
*ModelConfigAPI* | [**ListAiSettings**](docs/ModelConfigAPI.md#listaisettings) | **Get** /v1/api/model-config | List the workspace&#39;s AI settings rows
*ModelConfigAPI* | [**ListModelCatalog**](docs/ModelConfigAPI.md#listmodelcatalog) | **Get** /v1/api/model-config/catalog | List the models a picker offers: thinking models, or the media models of one capability
*ModelConfigAPI* | [**SetAiSettings**](docs/ModelConfigAPI.md#setaisettings) | **Put** /v1/api/model-config/{slot} | Set one workspace settings group
*ModelConfigAPI* | [**SetMediaSettings**](docs/ModelConfigAPI.md#setmediasettings) | **Put** /v1/api/model-config/media | Set the workspace&#39;s media slot
*ModelConfigAPI* | [**SetProjectAiSettings**](docs/ModelConfigAPI.md#setprojectaisettings) | **Put** /v1/api/model-config/projects/{projectId}/{slot} | Set a project&#39;s override of one settings group
*ModelConfigAPI* | [**SetProjectMediaSettings**](docs/ModelConfigAPI.md#setprojectmediasettings) | **Put** /v1/api/model-config/projects/{projectId}/media | Set a project&#39;s override of the media slot
*PacksAPI* | [**AttachProjectPack**](docs/PacksAPI.md#attachprojectpack) | **Post** /v1/api/packs/project/{projectId} | Attach a pack to a project
*PacksAPI* | [**CreateCustomSkill**](docs/PacksAPI.md#createcustomskill) | **Post** /v1/api/packs/custom-skills | Write a custom skill
*PacksAPI* | [**DeleteCustomSkill**](docs/PacksAPI.md#deletecustomskill) | **Delete** /v1/api/packs/custom-skills/{slug} | Delete a custom skill
*PacksAPI* | [**DetachProjectPack**](docs/PacksAPI.md#detachprojectpack) | **Delete** /v1/api/packs/{id} | Detach a pack from a project
*PacksAPI* | [**GenerateCustomSkill**](docs/PacksAPI.md#generatecustomskill) | **Post** /v1/api/packs/custom-skills/generate | Draft a custom skill without saving it
*PacksAPI* | [**GetCustomSkill**](docs/PacksAPI.md#getcustomskill) | **Get** /v1/api/packs/custom-skills/{slug} | Get one custom skill
*PacksAPI* | [**ListAvailablePacks**](docs/PacksAPI.md#listavailablepacks) | **Get** /v1/api/packs | List every pack the registry knows
*PacksAPI* | [**ListCustomSkills**](docs/PacksAPI.md#listcustomskills) | **Get** /v1/api/packs/custom-skills | List the workspace&#39;s own skills
*PacksAPI* | [**ListProjectPacks**](docs/PacksAPI.md#listprojectpacks) | **Get** /v1/api/packs/project/{projectId} | List a project&#39;s attached packs
*PacksAPI* | [**UpdateCustomSkill**](docs/PacksAPI.md#updatecustomskill) | **Patch** /v1/api/packs/custom-skills/{slug} | Update a custom skill
*PacksAPI* | [**UpdateProjectPack**](docs/PacksAPI.md#updateprojectpack) | **Patch** /v1/api/packs/{id} | Toggle an attached pack
*PartnerAPI* | [**AcceptPartnerAppOffer**](docs/PartnerAPI.md#acceptpartnerappoffer) | **Post** /v1/api/partner-app/requests/{id}/offer/accept | Accept the offer of a request: work starts
*PartnerAPI* | [**CreatePartnerApp**](docs/PartnerAPI.md#createpartnerapp) | **Post** /v1/api/partner/apps | Create an app with its test keys
*PartnerAPI* | [**CreatePartnerWorkspace**](docs/PartnerAPI.md#createpartnerworkspace) | **Post** /v1/api/partner/workspace | Create a partner workspace for the signed-in user, who becomes its owner
*PartnerAPI* | [**DeclinePartnerAppOffer**](docs/PartnerAPI.md#declinepartnerappoffer) | **Post** /v1/api/partner-app/requests/{id}/offer/decline | Decline the offer of a request: the request ends and nothing runs
*PartnerAPI* | [**DeletePartnerApp**](docs/PartnerAPI.md#deletepartnerapp) | **Delete** /v1/api/partner/apps/{id} | Delete an app and its test and live keys
*PartnerAPI* | [**DisconnectPartnerConnection**](docs/PartnerAPI.md#disconnectpartnerconnection) | **Delete** /v1/api/partner-connections/{id} | Disconnect one agent from a partner app
*PartnerAPI* | [**DownloadPartnerAppRequestFile**](docs/PartnerAPI.md#downloadpartnerapprequestfile) | **Get** /v1/api/partner-app/requests/{id}/files/{fileId} | Download one file of a finished delivery
*PartnerAPI* | [**GetPartnerApp**](docs/PartnerAPI.md#getpartnerapp) | **Get** /v1/api/partner/apps/{id} | Read an app and its modes
*PartnerAPI* | [**GetPartnerAppEvent**](docs/PartnerAPI.md#getpartnerappevent) | **Get** /v1/api/partner/apps/{id}/events/{eventId} | Read one event
*PartnerAPI* | [**GetPartnerAppRequest**](docs/PartnerAPI.md#getpartnerapprequest) | **Get** /v1/api/partner-app/requests/{id} | Read a request and its delivery
*PartnerAPI* | [**GetPartnerAppStats**](docs/PartnerAPI.md#getpartnerappstats) | **Get** /v1/api/partner/apps/{id}/stats | Read the numbers of one app
*PartnerAPI* | [**GetPartnerWorkspace**](docs/PartnerAPI.md#getpartnerworkspace) | **Get** /v1/api/partner/workspace | Read the partner workspace profile and the program limits
*PartnerAPI* | [**ListPartnerAppConnections**](docs/PartnerAPI.md#listpartnerappconnections) | **Get** /v1/api/partner/apps/{id}/connections | Read how many agents are connected to an app in one mode, and one page of them
*PartnerAPI* | [**ListPartnerAppEvents**](docs/PartnerAPI.md#listpartnerappevents) | **Get** /v1/api/partner/apps/{id}/events | List the events sent to an app
*PartnerAPI* | [**ListPartnerAppGrantedConnections**](docs/PartnerAPI.md#listpartnerappgrantedconnections) | **Get** /v1/api/partner-app/connections | List the agents a person connected to your app
*PartnerAPI* | [**ListPartnerApps**](docs/PartnerAPI.md#listpartnerapps) | **Get** /v1/api/partner/apps | List the workspace&#39;s apps
*PartnerAPI* | [**ListPartnerConnections**](docs/PartnerAPI.md#listpartnerconnections) | **Get** /v1/api/partner-connections | List the partner apps that hold this workspace&#39;s agents
*PartnerAPI* | [**MarkPartnerSignup**](docs/PartnerAPI.md#markpartnersignup) | **Post** /v1/api/partner/signup | Record that the signed-in person with no workspace signed up as a partner
*PartnerAPI* | [**RemovePartnerAppConnection**](docs/PartnerAPI.md#removepartnerappconnection) | **Delete** /v1/api/partner-app/connections/{id} | Drop one agent: the connection ends and requests to it are refused
*PartnerAPI* | [**RequestPartnerLiveAccess**](docs/PartnerAPI.md#requestpartnerliveaccess) | **Post** /v1/api/partner/apps/{id}/live-access | Apply for live access for one app
*PartnerAPI* | [**ResendPartnerAppEvent**](docs/PartnerAPI.md#resendpartnerappevent) | **Post** /v1/api/partner/apps/{id}/events/{eventId}/send | Send an event again now, with the same event id and body, whatever its status
*PartnerAPI* | [**RotatePartnerClientSecret**](docs/PartnerAPI.md#rotatepartnerclientsecret) | **Post** /v1/api/partner/apps/{id}/{mode}/client-secret | Rotate the client secret of one mode
*PartnerAPI* | [**RotatePartnerEventSecret**](docs/PartnerAPI.md#rotatepartnereventsecret) | **Post** /v1/api/partner/apps/{id}/{mode}/event-secret | Rotate the event signing secret of one mode
*PartnerAPI* | [**SendPartnerAppRequest**](docs/PartnerAPI.md#sendpartnerapprequest) | **Post** /v1/api/partner-app/requests | Send a request to a connected agent
*PartnerAPI* | [**SendPartnerAppTestEvent**](docs/PartnerAPI.md#sendpartnerapptestevent) | **Post** /v1/api/partner/apps/{id}/{mode}/test-event | Send a test event
*PartnerAPI* | [**SetPartnerEventUrl**](docs/PartnerAPI.md#setpartnereventurl) | **Put** /v1/api/partner/apps/{id}/{mode}/event-url | Set or clear the event URL of one mode
*PartnerAPI* | [**SetPartnerReturnUrls**](docs/PartnerAPI.md#setpartnerreturnurls) | **Put** /v1/api/partner/apps/{id}/{mode}/return-urls | Replace the return URLs of one mode (test or live)
*PartnerAPI* | [**UpdatePartnerApp**](docs/PartnerAPI.md#updatepartnerapp) | **Patch** /v1/api/partner/apps/{id} | Change an app&#39;s name, type or description
*PartnerAPI* | [**UpdatePartnerAppRequest**](docs/PartnerAPI.md#updatepartnerapprequest) | **Post** /v1/api/partner-app/requests/{id}/updates | Add to a request already sent: a change, a comment or a revision
*PluginsAPI* | [**ChangeSharedPluginData**](docs/PluginsAPI.md#changesharedplugindata) | **Patch** /v1/api/plugins/{id}/shared | Change what a project shares in one plugin
*PluginsAPI* | [**GetPlugin**](docs/PluginsAPI.md#getplugin) | **Get** /v1/api/plugins/{id} | Read a plugin installation
*PluginsAPI* | [**GetPluginCatalogDetail**](docs/PluginsAPI.md#getplugincatalogdetail) | **Get** /v1/api/plugins/catalog/detail | Read MCP Registry details and a public repository README
*PluginsAPI* | [**GetPluginContext**](docs/PluginsAPI.md#getplugincontext) | **Get** /v1/api/plugins/context | Read bounded project summaries for plugin views
*PluginsAPI* | [**GetPublicPlugin**](docs/PluginsAPI.md#getpublicplugin) | **Get** /v1/api/plugin-directory/{handle}/{slug} | Read a public plugin and its recent releases
*PluginsAPI* | [**GetPublishedPluginBundle**](docs/PluginsAPI.md#getpublishedpluginbundle) | **Get** /v1/api/plugin-directory/{handle}/{slug}/bundle/{sha256} | Download the reviewed plugin by its SHA-256 digest
*PluginsAPI* | [**ImportPluginArchive**](docs/PluginsAPI.md#importpluginarchive) | **Post** /v1/api/plugins/import-archive | Preview a standard plugin or Agent Skills ZIP
*PluginsAPI* | [**InstallPlugin**](docs/PluginsAPI.md#installplugin) | **Post** /v1/api/plugins | Install a plugin with encrypted inputs
*PluginsAPI* | [**ListPluginCatalog**](docs/PluginsAPI.md#listplugincatalog) | **Get** /v1/api/plugins/catalog | Browse official MCP Registry recipes
*PluginsAPI* | [**ListPluginReports**](docs/PluginsAPI.md#listpluginreports) | **Get** /v1/api/plugins/reports | Read the most recent outcome of each project hook
*PluginsAPI* | [**ListPluginRuntime**](docs/PluginsAPI.md#listpluginruntime) | **Get** /v1/api/plugins/runtime | List enabled plugin views, commands and themes
*PluginsAPI* | [**ListPluginSubmissions**](docs/PluginsAPI.md#listpluginsubmissions) | **Get** /v1/api/plugin-submissions | Read your submissions and review feedback
*PluginsAPI* | [**ListPlugins**](docs/PluginsAPI.md#listplugins) | **Get** /v1/api/plugins | List installed workspace plugins
*PluginsAPI* | [**ListPublicPlugins**](docs/PluginsAPI.md#listpublicplugins) | **Get** /v1/api/plugin-directory | Browse published plugins and their authors
*PluginsAPI* | [**ListSharedPluginData**](docs/PluginsAPI.md#listsharedplugindata) | **Get** /v1/api/plugins/shared | Read what the people of a project share in its plugins
*PluginsAPI* | [**PreviewPlugin**](docs/PluginsAPI.md#previewplugin) | **Post** /v1/api/plugins/preview | Validate a plugin manifest without installing
*PluginsAPI* | [**RemovePlugin**](docs/PluginsAPI.md#removeplugin) | **Delete** /v1/api/plugins/{id} | Remove a plugin from subsequent runs
*PluginsAPI* | [**SubmitPlugin**](docs/PluginsAPI.md#submitplugin) | **Post** /v1/api/plugin-submissions | Submit a public plugin or an update for review
*PluginsAPI* | [**UpdatePlugin**](docs/PluginsAPI.md#updateplugin) | **Patch** /v1/api/plugins/{id} | Update plugin setup, version or project availability
*PluginsAPI* | [**WithdrawPluginSubmission**](docs/PluginsAPI.md#withdrawpluginsubmission) | **Delete** /v1/api/plugin-submissions/{id} | Withdraw your submission or published release
*PreviewsAPI* | [**GetPreviewPages**](docs/PreviewsAPI.md#getpreviewpages) | **Get** /v1/api/previews/pages | Get the pages of a project&#39;s preview and the links between them
*PreviewsAPI* | [**GetPreviewSharing**](docs/PreviewsAPI.md#getpreviewsharing) | **Get** /v1/api/previews/sharing | Get public preview sharing for a project
*PreviewsAPI* | [**RebuildPreview**](docs/PreviewsAPI.md#rebuildpreview) | **Post** /v1/api/previews | Rebuild a project&#39;s preview
*PreviewsAPI* | [**SetPreviewSharing**](docs/PreviewsAPI.md#setpreviewsharing) | **Put** /v1/api/previews/sharing | Enable or revoke public preview sharing
*PreviewsAPI* | [**TriggerAdhocPreview**](docs/PreviewsAPI.md#triggeradhocpreview) | **Post** /v1/api/previews/sha | Trigger an on-demand hosted preview for a specific commit, cycle branch, default branch, or Autopilot branch
*ProjectsAPI* | [**AddProjectInitialProposalComment**](docs/ProjectsAPI.md#addprojectinitialproposalcomment) | **Post** /v1/api/projects/{id}/initial-proposal/comments | Comment on a proposal section
*ProjectsAPI* | [**AddProjectMember**](docs/ProjectsAPI.md#addprojectmember) | **Post** /v1/api/projects/{id}/members | Add a workspace member to a private project
*ProjectsAPI* | [**ApplyCanvasAgentOps**](docs/ProjectsAPI.md#applycanvasagentops) | **Post** /v1/api/projects/{id}/canvas/agent/ops | Draw on the project canvas as hlix, for the caller
*ProjectsAPI* | [**ApproveProjectInitialProposal**](docs/ProjectsAPI.md#approveprojectinitialproposal) | **Post** /v1/api/projects/{id}/initial-proposal/approve | Approve the initial plan and release delivery
*ProjectsAPI* | [**ArchiveProject**](docs/ProjectsAPI.md#archiveproject) | **Post** /v1/api/projects/{id}/archive | Archive a project
*ProjectsAPI* | [**AssignProject**](docs/ProjectsAPI.md#assignproject) | **Patch** /v1/api/projects/{id}/assign | Hand a project to a teammate
*ProjectsAPI* | [**AttachProjectDesignSystem**](docs/ProjectsAPI.md#attachprojectdesignsystem) | **Put** /v1/api/projects/{id}/design-system | Attach or replace the project&#39;s design system (DESIGN.md)
*ProjectsAPI* | [**AttachProjectGithubRepository**](docs/ProjectsAPI.md#attachprojectgithubrepository) | **Post** /v1/api/projects/{id}/repos/github | Attach an existing GitHub repository by owner/name
*ProjectsAPI* | [**AttachProjectRepo**](docs/ProjectsAPI.md#attachprojectrepo) | **Post** /v1/api/projects/{id}/repos | Attach a repository to a project
*ProjectsAPI* | [**AuthorizeProjectPostHog**](docs/ProjectsAPI.md#authorizeprojectposthog) | **Post** /v1/api/projects/{id}/connectors/posthog/authorize | Start PostHog sign-in to install Error Tracking alerts
*ProjectsAPI* | [**BuildDesign**](docs/ProjectsAPI.md#builddesign) | **Post** /v1/api/projects/{projectId}/designs/{designId}/build | Submit implementation of an accepted prototype
*ProjectsAPI* | [**BuildProjectMobileApp**](docs/ProjectsAPI.md#buildprojectmobileapp) | **Post** /v1/api/projects/{id}/mobile/builds | Build a native app preview
*ProjectsAPI* | [**CancelProjectAutopilot**](docs/ProjectsAPI.md#cancelprojectautopilot) | **Post** /v1/api/projects/{id}/autopilot/cancel | Cancel the active disposable Autopilot run and clean up its empty branch
*ProjectsAPI* | [**ConnectProjectPostHog**](docs/ProjectsAPI.md#connectprojectposthog) | **Post** /v1/api/projects/{id}/connectors/posthog | Manually connect a PostHog project for error tracking notifications
*ProjectsAPI* | [**ControlDesktop**](docs/ProjectsAPI.md#controldesktop) | **Post** /v1/api/projects/{id}/desktops/{desktopId}/control | Take control of a Desktop, or give it back
*ProjectsAPI* | [**ControlProjectAutopilot**](docs/ProjectsAPI.md#controlprojectautopilot) | **Post** /v1/api/projects/{id}/autopilot/control | Take control of one cycle or a project and read the handoff, or return work to Autopilot
*ProjectsAPI* | [**CreateCanvasComments**](docs/ProjectsAPI.md#createcanvascomments) | **Post** /v1/api/projects/{projectId}/canvas-comments | Pin comments on prototype pages and send each as a request
*ProjectsAPI* | [**CreateDesign**](docs/ProjectsAPI.md#createdesign) | **Post** /v1/api/projects/{projectId}/designs | Submit a native prototype brief
*ProjectsAPI* | [**CreateDesignComment**](docs/ProjectsAPI.md#createdesigncomment) | **Post** /v1/api/projects/{projectId}/designs/{designId}/comments | Comment on a frame without dispatching work
*ProjectsAPI* | [**CreateProject**](docs/ProjectsAPI.md#createproject) | **Post** /v1/api/projects | Create a project
*ProjectsAPI* | [**CreateSampleProject**](docs/ProjectsAPI.md#createsampleproject) | **Post** /v1/api/projects/sample | Add the sample project
*ProjectsAPI* | [**DecideDesign**](docs/ProjectsAPI.md#decidedesign) | **Post** /v1/api/projects/{projectId}/designs/{designId}/decisions | Accept a revision or submit revision work
*ProjectsAPI* | [**DecideProjectInitialProposal**](docs/ProjectsAPI.md#decideprojectinitialproposal) | **Post** /v1/api/projects/{id}/initial-proposal/decision | Record the invited client review agent&#39;s optional decision
*ProjectsAPI* | [**DeleteProject**](docs/ProjectsAPI.md#deleteproject) | **Delete** /v1/api/projects/{id} | Delete a project
*ProjectsAPI* | [**DetachProjectRepo**](docs/ProjectsAPI.md#detachprojectrepo) | **Delete** /v1/api/projects/{id}/repos/{repoId} | Detach a repository from a project
*ProjectsAPI* | [**DetectProjectCommands**](docs/ProjectsAPI.md#detectprojectcommands) | **Post** /v1/api/projects/{id}/detect-commands | Re-run command detection without writing anything
*ProjectsAPI* | [**DisconnectProjectPostHog**](docs/ProjectsAPI.md#disconnectprojectposthog) | **Delete** /v1/api/projects/{id}/connectors/posthog | Revoke a project&#39;s PostHog webhook credential
*ProjectsAPI* | [**DismissProjectRoutineEntry**](docs/ProjectsAPI.md#dismissprojectroutineentry) | **Post** /v1/api/projects/{id}/routine-inbox/{entryId}/dismiss | Dismiss a routine inbox entry
*ProjectsAPI* | [**DownloadDesktopEvidence**](docs/ProjectsAPI.md#downloaddesktopevidence) | **Get** /v1/api/projects/{id}/desktops/{desktopId}/evidence/{kind} | Download the screen or replay a finished run kept
*ProjectsAPI* | [**EditProjectInitialProposal**](docs/ProjectsAPI.md#editprojectinitialproposal) | **Put** /v1/api/projects/{id}/initial-proposal/revisions/manual | Create a manual business-copy revision
*ProjectsAPI* | [**GetCanvasAgentView**](docs/ProjectsAPI.md#getcanvasagentview) | **Get** /v1/api/projects/{id}/canvas/agent | Read the project canvas as an agent may see it
*ProjectsAPI* | [**GetDesign**](docs/ProjectsAPI.md#getdesign) | **Get** /v1/api/projects/{projectId}/designs/{designId} | Read a design revision and its review threads
*ProjectsAPI* | [**GetDesktop**](docs/ProjectsAPI.md#getdesktop) | **Get** /v1/api/projects/{id}/desktops/{desktopId} | Read one Desktop and the links to its screen
*ProjectsAPI* | [**GetProject**](docs/ProjectsAPI.md#getproject) | **Get** /v1/api/projects/{id} | Get one project
*ProjectsAPI* | [**GetProjectArchitecture**](docs/ProjectsAPI.md#getprojectarchitecture) | **Get** /v1/api/projects/{id}/architecture | Read the application&#39;s source dependency graph
*ProjectsAPI* | [**GetProjectArtifactUrl**](docs/ProjectsAPI.md#getprojectartifacturl) | **Get** /v1/api/projects/{id}/artifacts/{filename} | Get a signed download URL for one project artifact
*ProjectsAPI* | [**GetProjectBoard**](docs/ProjectsAPI.md#getprojectboard) | **Get** /v1/api/projects/{id}/board | Read the rows a project&#39;s board shows
*ProjectsAPI* | [**GetProjectBudget**](docs/ProjectsAPI.md#getprojectbudget) | **Get** /v1/api/projects/{id}/budget | Get the project&#39;s delivery budget and spend to date
*ProjectsAPI* | [**GetProjectCanvas**](docs/ProjectsAPI.md#getprojectcanvas) | **Get** /v1/api/projects/{id}/canvas | Read the project canvas without waking its Cloud Machine
*ProjectsAPI* | [**GetProjectChatDirectory**](docs/ProjectsAPI.md#getprojectchatdirectory) | **Get** /v1/api/projects/{id}/chats | Get the project&#39;s conversation tree
*ProjectsAPI* | [**GetProjectConnectorConnectionSummary**](docs/ProjectsAPI.md#getprojectconnectorconnectionsummary) | **Get** /v1/api/connectors/summary | Read workspace project connector status
*ProjectsAPI* | [**GetProjectCycleMetrics**](docs/ProjectsAPI.md#getprojectcyclemetrics) | **Get** /v1/api/projects/{id}/cycle-metrics | Get a project&#39;s flow metrics computed from cycle stage history
*ProjectsAPI* | [**GetProjectDeliveryMode**](docs/ProjectsAPI.md#getprojectdeliverymode) | **Get** /v1/api/projects/{id}/delivery-mode | Get the delivery mode and Autopilot branch, with cycle handoffs when view&#x3D;controls or the legacy preview otherwise
*ProjectsAPI* | [**GetProjectDesignSystem**](docs/ProjectsAPI.md#getprojectdesignsystem) | **Get** /v1/api/projects/{id}/design-system | Read the project&#39;s design system
*ProjectsAPI* | [**GetProjectDirectorClip**](docs/ProjectsAPI.md#getprojectdirectorclip) | **Get** /v1/api/projects/{id}/director/clips/{clipId} | Read an audience-scoped Director video segment
*ProjectsAPI* | [**GetProjectEntry**](docs/ProjectsAPI.md#getprojectentry) | **Get** /v1/api/projects/{id}/entry | Read everything the project page shows when it opens
*ProjectsAPI* | [**GetProjectEnvironment**](docs/ProjectsAPI.md#getprojectenvironment) | **Get** /v1/api/projects/{id}/environment | Read the project&#39;s saved Cloud Machine environment
*ProjectsAPI* | [**GetProjectInitialProposal**](docs/ProjectsAPI.md#getprojectinitialproposal) | **Get** /v1/api/projects/{id}/initial-proposal | Read the current initial SDD/SOW
*ProjectsAPI* | [**GetProjectInitialProposalLogo**](docs/ProjectsAPI.md#getprojectinitialproposallogo) | **Get** /v1/api/projects/{id}/initial-proposal/logo | Read the frozen agency logo
*ProjectsAPI* | [**GetProjectMobileAgentSession**](docs/ProjectsAPI.md#getprojectmobileagentsession) | **Get** /v1/api/projects/{id}/mobile/agent-sessions/{sessionId} | Read this agent run&#39;s native test device
*ProjectsAPI* | [**GetProjectMobileBuilds**](docs/ProjectsAPI.md#getprojectmobilebuilds) | **Get** /v1/api/projects/{id}/mobile/builds | List saved native builds
*ProjectsAPI* | [**GetProjectMobileSession**](docs/ProjectsAPI.md#getprojectmobilesession) | **Get** /v1/api/projects/{id}/mobile/sessions/{sessionId} | Read your private app preview
*ProjectsAPI* | [**GetProjectMobileTargets**](docs/ProjectsAPI.md#getprojectmobiletargets) | **Get** /v1/api/projects/{id}/mobile/targets | List native app targets
*ProjectsAPI* | [**GetProjectOutputFile**](docs/ProjectsAPI.md#getprojectoutputfile) | **Get** /v1/api/projects/{id}/outputs/{outputId}/file | Open one output&#39;s file as a short-lived signed address a player can seek in
*ProjectsAPI* | [**GetProjectOutputPoster**](docs/ProjectsAPI.md#getprojectoutputposter) | **Get** /v1/api/projects/{id}/outputs/{outputId}/poster | Open a video output&#39;s still frame as a short-lived signed address
*ProjectsAPI* | [**GetProjectOutputRequest**](docs/ProjectsAPI.md#getprojectoutputrequest) | **Get** /v1/api/projects/{id}/outputs/requests/{key} | Read one request&#39;s deliveries and every part, newest delivery first
*ProjectsAPI* | [**GetProjectPostHogConnector**](docs/ProjectsAPI.md#getprojectposthogconnector) | **Get** /v1/api/projects/{id}/connectors/posthog | Read a project&#39;s PostHog connection and recent issue notifications
*ProjectsAPI* | [**GetProjectReview**](docs/ProjectsAPI.md#getprojectreview) | **Get** /v1/api/projects/{id}/review | Read recorded verification evidence for completed project cycles
*ProjectsAPI* | [**GetProjectRoadmap**](docs/ProjectsAPI.md#getprojectroadmap) | **Get** /v1/api/projects/{id}/roadmap | Get the project&#39;s roadmap
*ProjectsAPI* | [**GetProjectRunDiagnostics**](docs/ProjectsAPI.md#getprojectrundiagnostics) | **Get** /v1/api/projects/{id}/diagnostics | Read why a project failed or is waiting
*ProjectsAPI* | [**GetProjectSequence**](docs/ProjectsAPI.md#getprojectsequence) | **Get** /v1/api/projects/{id}/sequence | Watch a cycle&#39;s narrated Sequence
*ProjectsAPI* | [**GetProjectStatus**](docs/ProjectsAPI.md#getprojectstatus) | **Get** /v1/api/projects/{id}/status | Read a project&#39;s delivery status
*ProjectsAPI* | [**GetProjectTeamInsights**](docs/ProjectsAPI.md#getprojectteaminsights) | **Get** /v1/api/projects/{id}/insights | Get a project&#39;s Cloud Machine totals and estimated completion
*ProjectsAPI* | [**GetProjectTerminalAccess**](docs/ProjectsAPI.md#getprojectterminalaccess) | **Get** /v1/api/projects/{id}/terminal | Open a shell into the project&#39;s Cloud Machine
*ProjectsAPI* | [**GetProjectUsage**](docs/ProjectsAPI.md#getprojectusage) | **Get** /v1/api/projects/{id}/usage | Get the project&#39;s cost and token roll-up
*ProjectsAPI* | [**GetWhatYouMissed**](docs/ProjectsAPI.md#getwhatyoumissed) | **Get** /v1/api/what-you-missed | What you missed
*ProjectsAPI* | [**KeepProjectEnvironmentAlive**](docs/ProjectsAPI.md#keepprojectenvironmentalive) | **Post** /v1/api/projects/{id}/environment/keepalive | Tell a running environment it is still in use
*ProjectsAPI* | [**ListCanvasComments**](docs/ProjectsAPI.md#listcanvascomments) | **Get** /v1/api/projects/{projectId}/canvas-comments | List the pins on a project&#39;s prototype pages
*ProjectsAPI* | [**ListDesigns**](docs/ProjectsAPI.md#listdesigns) | **Get** /v1/api/projects/{projectId}/designs | List native project designs
*ProjectsAPI* | [**ListDesktops**](docs/ProjectsAPI.md#listdesktops) | **Get** /v1/api/projects/{id}/desktops | List the project&#39;s Desktops
*ProjectsAPI* | [**ListProjectArtifacts**](docs/ProjectsAPI.md#listprojectartifacts) | **Get** /v1/api/projects/{id}/artifacts | List a project&#39;s stored artifacts
*ProjectsAPI* | [**ListProjectConnectorProjects**](docs/ProjectsAPI.md#listprojectconnectorprojects) | **Get** /v1/api/connectors/projects | Find projects for connector setup
*ProjectsAPI* | [**ListProjectImageBuilds**](docs/ProjectsAPI.md#listprojectimagebuilds) | **Get** /v1/api/projects/{id}/image-builds | List the project&#39;s Cloud Machine image builds
*ProjectsAPI* | [**ListProjectInitialProposalComments**](docs/ProjectsAPI.md#listprojectinitialproposalcomments) | **Get** /v1/api/projects/{id}/initial-proposal/comments | List section-anchored proposal comments
*ProjectsAPI* | [**ListProjectInitialProposalRevisions**](docs/ProjectsAPI.md#listprojectinitialproposalrevisions) | **Get** /v1/api/projects/{id}/initial-proposal/revisions | List proposal revision history
*ProjectsAPI* | [**ListProjectLinearSessions**](docs/ProjectsAPI.md#listprojectlinearsessions) | **Get** /v1/api/projects/{id}/linear-sessions | List the Linear conversations delegated into this project
*ProjectsAPI* | [**ListProjectMembers**](docs/ProjectsAPI.md#listprojectmembers) | **Get** /v1/api/projects/{id}/members | List explicit members of a project
*ProjectsAPI* | [**ListProjectMessages**](docs/ProjectsAPI.md#listprojectmessages) | **Get** /v1/api/projects/{id}/messages | Read the project&#39;s conversation
*ProjectsAPI* | [**ListProjectOutputParts**](docs/ProjectsAPI.md#listprojectoutputparts) | **Get** /v1/api/projects/{id}/outputs/parts | Read outputs by id, in the order asked
*ProjectsAPI* | [**ListProjectOutputs**](docs/ProjectsAPI.md#listprojectoutputs) | **Get** /v1/api/projects/{id}/outputs | List what a project&#39;s requests made, grouped by request, newest first
*ProjectsAPI* | [**ListProjectRemoteDesktops**](docs/ProjectsAPI.md#listprojectremotedesktops) | **Get** /v1/api/projects/{id}/mobile/remote-desktops/{runId} | List remote desktops for a run
*ProjectsAPI* | [**ListProjectRepos**](docs/ProjectsAPI.md#listprojectrepos) | **Get** /v1/api/projects/{id}/repos | List a project&#39;s repositories
*ProjectsAPI* | [**ListProjectRoutineInbox**](docs/ProjectsAPI.md#listprojectroutineinbox) | **Get** /v1/api/projects/{id}/routine-inbox | List agency routine inbox entries for a project
*ProjectsAPI* | [**ListProjects**](docs/ProjectsAPI.md#listprojects) | **Get** /v1/api/projects | List the workspace&#39;s projects
*ProjectsAPI* | [**MarkDesignContext**](docs/ProjectsAPI.md#markdesigncontext) | **Put** /v1/api/projects/{projectId}/designs/{designId}/context | Mark a design as project context for planning, or unmark it
*ProjectsAPI* | [**MarkProjectSeen**](docs/ProjectsAPI.md#markprojectseen) | **Post** /v1/api/projects/{id}/seen | Mark a project&#39;s chat as seen now
*ProjectsAPI* | [**MarkProjectsSeen**](docs/ProjectsAPI.md#markprojectsseen) | **Post** /v1/api/projects/seen | Mark project chats as seen now
*ProjectsAPI* | [**MergeProjectOutputRequest**](docs/ProjectsAPI.md#mergeprojectoutputrequest) | **Post** /v1/api/projects/{id}/outputs/requests/{key}/merge | Move every version of a request into another request of the project
*ProjectsAPI* | [**MergeProjectReview**](docs/ProjectsAPI.md#mergeprojectreview) | **Post** /v1/api/projects/{id}/review/merge | Merge a reviewed preview pull request at its exact head commit
*ProjectsAPI* | [**OpenProjectAutopilotPr**](docs/ProjectsAPI.md#openprojectautopilotpr) | **Post** /v1/api/projects/{id}/autopilot/pr | Find or open the combined pull request for the active disposable Autopilot branch
*ProjectsAPI* | [**ProjectWorkspaceExec**](docs/ProjectsAPI.md#projectworkspaceexec) | **Post** /v1/api/projects/{id}/workspace/exec | Run a command in the project&#39;s Cloud Machine
*ProjectsAPI* | [**ProjectWorkspaceFs**](docs/ProjectsAPI.md#projectworkspacefs) | **Post** /v1/api/projects/{id}/workspace/fs | Read or write a file in the project&#39;s Cloud Machine
*ProjectsAPI* | [**PromoteProjectRoutineEntry**](docs/ProjectsAPI.md#promoteprojectroutineentry) | **Post** /v1/api/projects/{id}/routine-inbox/{entryId}/promote | Promote a routine inbox entry into the project chat
*ProjectsAPI* | [**PublishDesignRevision**](docs/ProjectsAPI.md#publishdesignrevision) | **Post** /v1/api/projects/{projectId}/designs/{designId}/revisions | Publish a tested playable prototype
*ProjectsAPI* | [**PublishProjectInitialProposal**](docs/ProjectsAPI.md#publishprojectinitialproposal) | **Post** /v1/api/projects/{id}/initial-proposal/publish | Publish a branded proposal revision
*ProjectsAPI* | [**RebuildProjectEnvironment**](docs/ProjectsAPI.md#rebuildprojectenvironment) | **Post** /v1/api/projects/{id}/environment/rebuild | Build the project&#39;s environment again
*ProjectsAPI* | [**RemoveProjectDesignSystem**](docs/ProjectsAPI.md#removeprojectdesignsystem) | **Delete** /v1/api/projects/{id}/design-system | Remove the project&#39;s attached design system
*ProjectsAPI* | [**RemoveProjectMember**](docs/ProjectsAPI.md#removeprojectmember) | **Delete** /v1/api/projects/{id}/members/{userId} | Remove a workspace member from a private project
*ProjectsAPI* | [**RemoveSampleProject**](docs/ProjectsAPI.md#removesampleproject) | **Delete** /v1/api/projects/sample | Remove the sample project
*ProjectsAPI* | [**RequestProjectDelivery**](docs/ProjectsAPI.md#requestprojectdelivery) | **Post** /v1/api/projects/{id}/delivery | Open the project&#39;s pull request now
*ProjectsAPI* | [**ResolveCanvasComment**](docs/ProjectsAPI.md#resolvecanvascomment) | **Patch** /v1/api/projects/{projectId}/canvas-comments/{commentId} | Mark a pin resolved or open it again
*ProjectsAPI* | [**ResolveDesignComment**](docs/ProjectsAPI.md#resolvedesigncomment) | **Patch** /v1/api/projects/{projectId}/designs/{designId}/comments/{commentId} | Resolve or reopen a design comment
*ProjectsAPI* | [**ResolveProjectInitialProposal**](docs/ProjectsAPI.md#resolveprojectinitialproposal) | **Get** /v1/api/projects/initial-proposal-by-id/{proposalId} | Resolve a proposal deep link
*ProjectsAPI* | [**ResolveProjectInitialProposalComment**](docs/ProjectsAPI.md#resolveprojectinitialproposalcomment) | **Patch** /v1/api/projects/{id}/initial-proposal/comments/{commentId} | Resolve or reopen a proposal comment
*ProjectsAPI* | [**ResumeProject**](docs/ProjectsAPI.md#resumeproject) | **Post** /v1/api/projects/{id}/resume | Resume Autopilot, or start a project that never started
*ProjectsAPI* | [**ReviseProjectInitialProposal**](docs/ProjectsAPI.md#reviseprojectinitialproposal) | **Post** /v1/api/projects/{id}/initial-proposal/revisions | Request a targeted AI revision
*ProjectsAPI* | [**RunProjectTerminalGit**](docs/ProjectsAPI.md#runprojectterminalgit) | **Post** /v1/api/projects/{id}/terminal/git | Pull or push on the project&#39;s Cloud Machine terminal
*ProjectsAPI* | [**SelectPostHogProject**](docs/ProjectsAPI.md#selectposthogproject) | **Post** /v1/api/projects/{id}/connectors/posthog/select | Choose an authorized PostHog project when more than one is available
*ProjectsAPI* | [**SetPrimaryProjectRepo**](docs/ProjectsAPI.md#setprimaryprojectrepo) | **Post** /v1/api/projects/{id}/repos/{repoId}/primary | Make a repository the project&#39;s primary
*ProjectsAPI* | [**SetProjectMobileTargets**](docs/ProjectsAPI.md#setprojectmobiletargets) | **Put** /v1/api/projects/{id}/mobile/targets | Configure native app targets
*ProjectsAPI* | [**SplitProjectOutputVersion**](docs/ProjectsAPI.md#splitprojectoutputversion) | **Post** /v1/api/projects/{id}/outputs/requests/{key}/versions/{round}/split | Take one version out of a request into a request of its own
*ProjectsAPI* | [**StartProject**](docs/ProjectsAPI.md#startproject) | **Post** /v1/api/projects/{id}/start | Start a direct Cloud cycle or run the project with Hlix Autopilot
*ProjectsAPI* | [**StartProjectAutopilot**](docs/ProjectsAPI.md#startprojectautopilot) | **Post** /v1/api/projects/{id}/autopilot/start | Start Autopilot for the project or selected cycles, or add cycles to the current branch
*ProjectsAPI* | [**StartProjectMobileAgentSession**](docs/ProjectsAPI.md#startprojectmobileagentsession) | **Post** /v1/api/projects/{id}/mobile/agent-sessions | Start a native test device for this agent run
*ProjectsAPI* | [**StartProjectMobileSession**](docs/ProjectsAPI.md#startprojectmobilesession) | **Post** /v1/api/projects/{id}/mobile/sessions | Start a private app preview
*ProjectsAPI* | [**StopProject**](docs/ProjectsAPI.md#stopproject) | **Post** /v1/api/projects/{id}/stop | Stop Autopilot in the project
*ProjectsAPI* | [**StopProjectMobileAgentSession**](docs/ProjectsAPI.md#stopprojectmobileagentsession) | **Delete** /v1/api/projects/{id}/mobile/agent-sessions/{sessionId} | Stop this agent run&#39;s native test device
*ProjectsAPI* | [**StopProjectMobileSession**](docs/ProjectsAPI.md#stopprojectmobilesession) | **Delete** /v1/api/projects/{id}/mobile/sessions/{sessionId} | End your private app preview
*ProjectsAPI* | [**SuggestProjectStack**](docs/ProjectsAPI.md#suggestprojectstack) | **Post** /v1/api/projects/{id}/suggest-stack | Propose a stack string from the project&#39;s own evidence
*ProjectsAPI* | [**UnarchiveProject**](docs/ProjectsAPI.md#unarchiveproject) | **Post** /v1/api/projects/{id}/unarchive | Restore an archived project
*ProjectsAPI* | [**UndoCanvasAgentEdit**](docs/ProjectsAPI.md#undocanvasagentedit) | **Post** /v1/api/projects/{id}/canvas/agent/undo | Undo hlix&#39;s most recent canvas edit
*ProjectsAPI* | [**UpdateProject**](docs/ProjectsAPI.md#updateproject) | **Patch** /v1/api/projects/{id} | Update a project&#39;s configuration
*ProjectsAPI* | [**UpdateProjectRepo**](docs/ProjectsAPI.md#updateprojectrepo) | **Patch** /v1/api/projects/{id}/repos/{repoId} | Update a repository&#39;s branch or label
*ProjectsAPI* | [**WatchProjectDirector**](docs/ProjectsAPI.md#watchprojectdirector) | **Get** /v1/api/projects/{id}/director | Watch the Director Explainer&#39;s evolving video segments
*ProvidersAPI* | [**ConnectModelProvider**](docs/ProvidersAPI.md#connectmodelprovider) | **Post** /v1/api/providers | Save a workspace model provider
*ProvidersAPI* | [**DeleteModelProvider**](docs/ProvidersAPI.md#deletemodelprovider) | **Delete** /v1/api/providers/{provider} | Disconnect a model provider
*ProvidersAPI* | [**GetModelProvider**](docs/ProvidersAPI.md#getmodelprovider) | **Get** /v1/api/providers/{provider} | Read a model provider configuration
*ProvidersAPI* | [**GetModelProviderModels**](docs/ProvidersAPI.md#getmodelprovidermodels) | **Get** /v1/api/providers/{provider}/models | Read cached models advertised by this billing provider
*ProvidersAPI* | [**ListModelProviders**](docs/ProvidersAPI.md#listmodelproviders) | **Get** /v1/api/providers | List connected model billing providers
*ProvidersAPI* | [**RefreshModelProviderModels**](docs/ProvidersAPI.md#refreshmodelprovidermodels) | **Post** /v1/api/providers/{provider}/models/refresh | Refresh the connected provider model catalog
*ProvidersAPI* | [**TestModelProvider**](docs/ProvidersAPI.md#testmodelprovider) | **Post** /v1/api/providers/{provider}/test | Test provider credentials without inference
*ProvidersAPI* | [**UpdateModelProvider**](docs/ProvidersAPI.md#updatemodelprovider) | **Patch** /v1/api/providers/{provider} | Update a model provider
*PushDevicesAPI* | [**RegisterPushDevice**](docs/PushDevicesAPI.md#registerpushdevice) | **Put** /v1/api/push-devices | Register this phone for push alerts
*PushDevicesAPI* | [**UnregisterPushDevice**](docs/PushDevicesAPI.md#unregisterpushdevice) | **Delete** /v1/api/push-devices | Stop push alerts to this phone
*RemoteDevicesAPI* | [**ChallengeRemoteDevice**](docs/RemoteDevicesAPI.md#challengeremotedevice) | **Post** /v1/api/remote-devices/{id}/challenge | Get a challenge the device answers with its key
*RemoteDevicesAPI* | [**ChallengeRemovedRemoteDevice**](docs/RemoteDevicesAPI.md#challengeremovedremotedevice) | **Post** /v1/api/remote-devices/relink-challenge | Get a challenge a removed device answers with its key to link again
*RemoteDevicesAPI* | [**ConnectRemoteDevice**](docs/RemoteDevicesAPI.md#connectremotedevice) | **Post** /v1/api/remote-devices/{id}/connect | Get a token to open the device&#39;s relay socket
*RemoteDevicesAPI* | [**GetRemoteDevice**](docs/RemoteDevicesAPI.md#getremotedevice) | **Get** /v1/api/remote-devices/{id} | Read one device of the caller&#39;s own
*RemoteDevicesAPI* | [**ListRemoteDevices**](docs/RemoteDevicesAPI.md#listremotedevices) | **Get** /v1/api/remote-devices | List the caller&#39;s devices and which are online
*RemoteDevicesAPI* | [**NotifyPairedPhones**](docs/RemoteDevicesAPI.md#notifypairedphones) | **Post** /v1/api/remote-devices/{id}/alerts | Notify the signed-in person&#39;s paired phones about an agent on this device
*RemoteDevicesAPI* | [**RegisterRemoteDevice**](docs/RemoteDevicesAPI.md#registerremotedevice) | **Post** /v1/api/remote-devices | Register this device (the desktop app, on each start)
*RemoteDevicesAPI* | [**RemoveRemoteDevice**](docs/RemoteDevicesAPI.md#removeremotedevice) | **Delete** /v1/api/remote-devices/{id} | Remove a device; its relay connections close
*RemoteDevicesAPI* | [**RenameRemoteDevice**](docs/RemoteDevicesAPI.md#renameremotedevice) | **Patch** /v1/api/remote-devices/{id} | Rename a device
*RemoteDevicesAPI* | [**TurnOffRemoteDeviceBrowsers**](docs/RemoteDevicesAPI.md#turnoffremotedevicebrowsers) | **Patch** /v1/api/remote-devices/{id}/browsers | Turn off browsers starting work on a device without asking
*ReportsAPI* | [**GetBillingReport**](docs/ReportsAPI.md#getbillingreport) | **Get** /v1/api/reports/billing | Get billing health
*ReportsAPI* | [**GetClusterInsightsReport**](docs/ReportsAPI.md#getclusterinsightsreport) | **Get** /v1/api/reports/insights | Read the cluster Insights report
*ReportsAPI* | [**GetOverviewReport**](docs/ReportsAPI.md#getoverviewreport) | **Get** /v1/api/reports | Get the current portfolio overview
*ReportsAPI* | [**GetProductivityReport**](docs/ReportsAPI.md#getproductivityreport) | **Get** /v1/api/reports/productivity | Get tasks done, time per task and cost per task
*ReportsAPI* | [**GetQualityReport**](docs/ReportsAPI.md#getqualityreport) | **Get** /v1/api/reports/quality | Get first-pass rate, review reopen rate and retries
*ReportsAPI* | [**GetSpendingReport**](docs/ReportsAPI.md#getspendingreport) | **Get** /v1/api/reports/spending | Get Hlix Dollars charged by vector, per day and per project
*ReportsAPI* | [**GetUsageReport**](docs/ReportsAPI.md#getusagereport) | **Get** /v1/api/reports/usage | Get agent usage and cost
*ReportsAPI* | [**ListCustomerReports**](docs/ReportsAPI.md#listcustomerreports) | **Get** /v1/api/reports/customers | List customer portfolio reports
*ReportsAPI* | [**ListProjectReports**](docs/ReportsAPI.md#listprojectreports) | **Get** /v1/api/reports/projects | List project health reports
*ReposAPI* | [**CreateRepoAccess**](docs/ReposAPI.md#createrepoaccess) | **Post** /v1/api/projects/{id}/repos/{repoId}/access | Get short-lived Git access to a repository in HLIX Repos
*ReposAPI* | [**DeleteProjectProtectedFiles**](docs/ReposAPI.md#deleteprojectprotectedfiles) | **Delete** /v1/api/projects/{id}/protected-files | Remove stored protected files from a project with manage access
*ReposAPI* | [**GetProjectProtectedFiles**](docs/ReposAPI.md#getprojectprotectedfiles) | **Get** /v1/api/projects/{id}/protected-files | Read encrypted project files with manage access
*ReposAPI* | [**GetRepoHead**](docs/ReposAPI.md#getrepohead) | **Get** /v1/api/projects/{id}/repos/{repoId}/head | Read a repository head without starting a Cloud Machine
*ReposAPI* | [**NotifyRepoPushed**](docs/ReposAPI.md#notifyrepopushed) | **Post** /v1/api/projects/{id}/repos/{repoId}/pushed | Tell the project its source landed in HLIX Repos, so its apps, phone targets and commands are read
*SecretsAPI* | [**CreateProjectSecretsConfig**](docs/SecretsAPI.md#createprojectsecretsconfig) | **Post** /v1/api/secrets/project/{projectId} | Configure a secrets provider
*SecretsAPI* | [**DeleteProjectSecretEntry**](docs/SecretsAPI.md#deleteprojectsecretentry) | **Delete** /v1/api/secrets/project/{projectId}/entries/{key} | Remove one secret from the project store
*SecretsAPI* | [**DeleteProjectSecretsConfig**](docs/SecretsAPI.md#deleteprojectsecretsconfig) | **Delete** /v1/api/secrets/project/{projectId}/{configId} | Delete a secrets config
*SecretsAPI* | [**ExportProjectSecretFiles**](docs/SecretsAPI.md#exportprojectsecretfiles) | **Post** /v1/api/secrets/project/{projectId}/export-files | Export every secret file of the project, values in clear
*SecretsAPI* | [**ExportProjectSecrets**](docs/SecretsAPI.md#exportprojectsecrets) | **Post** /v1/api/secrets/project/{projectId}/export | Export one source file&#39;s secrets, values in clear
*SecretsAPI* | [**ImportProjectSecretFiles**](docs/SecretsAPI.md#importprojectsecretfiles) | **Put** /v1/api/secrets/project/{projectId}/files | Upload whole secret files and let the store parse them
*SecretsAPI* | [**ListProjectSecretEntries**](docs/SecretsAPI.md#listprojectsecretentries) | **Get** /v1/api/secrets/project/{projectId}/entries | List the project&#39;s secrets, masked, with the file each belongs to
*SecretsAPI* | [**ListProjectSecretsConfigs**](docs/SecretsAPI.md#listprojectsecretsconfigs) | **Get** /v1/api/secrets/project/{projectId} | List a project&#39;s secrets configs
*SecretsAPI* | [**TestProjectSecrets**](docs/SecretsAPI.md#testprojectsecrets) | **Post** /v1/api/secrets/project/{projectId}/test | Resolve the project&#39;s secrets and report the key names
*SecretsAPI* | [**UpdateProjectSecretsConfig**](docs/SecretsAPI.md#updateprojectsecretsconfig) | **Patch** /v1/api/secrets/project/{projectId}/{configId} | Update a secrets config
*SecretsAPI* | [**UpsertProjectSecretEntries**](docs/SecretsAPI.md#upsertprojectsecretentries) | **Put** /v1/api/secrets/project/{projectId}/entries | Create or replace secrets in the project store
*TasksAPI* | [**AddTaskComment**](docs/TasksAPI.md#addtaskcomment) | **Post** /v1/api/tasks/{id}/comments | Comment on a task
*TasksAPI* | [**CreateTask**](docs/TasksAPI.md#createtask) | **Post** /v1/api/tasks | Create a task; taskConfig delegates it through a one-task cycle
*TasksAPI* | [**GetTask**](docs/TasksAPI.md#gettask) | **Get** /v1/api/tasks/{id} | Get one task
*TasksAPI* | [**ListTaskComments**](docs/TasksAPI.md#listtaskcomments) | **Get** /v1/api/tasks/{id}/comments | List the comments on a task
*TasksAPI* | [**ListTasks**](docs/TasksAPI.md#listtasks) | **Get** /v1/api/tasks | List tasks in the workspace
*TasksAPI* | [**UpdateTask**](docs/TasksAPI.md#updatetask) | **Patch** /v1/api/tasks/{id} | Update a task&#39;s title, description or status
*TimeAPI* | [**ConnectClockify**](docs/TimeAPI.md#connectclockify) | **Put** /v1/api/time/connectors/clockify | Connect Clockify: approved time entries are pushed to the mapped projects
*TimeAPI* | [**CreateTimeEntry**](docs/TimeAPI.md#createtimeentry) | **Post** /v1/api/time/entries | Create a completed time entry
*TimeAPI* | [**CreateTimeRateCard**](docs/TimeAPI.md#createtimeratecard) | **Post** /v1/api/time/rate-cards | Create a workspace, project, or member time rate card
*TimeAPI* | [**DeleteTimeEntry**](docs/TimeAPI.md#deletetimeentry) | **Delete** /v1/api/time/entries/{id} | Delete an unlocked time entry
*TimeAPI* | [**DisconnectClockify**](docs/TimeAPI.md#disconnectclockify) | **Delete** /v1/api/time/connectors/clockify | Disconnect Clockify and delete the stored key
*TimeAPI* | [**DismissTimeSuggestion**](docs/TimeAPI.md#dismisstimesuggestion) | **Post** /v1/api/time/suggestions/{id}/dismiss | Dismiss a timer suggestion
*TimeAPI* | [**GetActiveTimeTimer**](docs/TimeAPI.md#getactivetimetimer) | **Get** /v1/api/time/timers/active | List the caller&#39;s active running timers
*TimeAPI* | [**GetClientVisibleTimeSummary**](docs/TimeAPI.md#getclientvisibletimesummary) | **Get** /v1/api/time/client/summary | Get client-visible time rollup summary
*TimeAPI* | [**GetClockifyCatalog**](docs/TimeAPI.md#getclockifycatalog) | **Post** /v1/api/time/connectors/clockify/catalog | Load or refresh the Clockify projects, tasks, and tags for a workspace
*TimeAPI* | [**GetClockifyConnection**](docs/TimeAPI.md#getclockifyconnection) | **Get** /v1/api/time/connectors/clockify | Read whether the workspace pushes approved time to Clockify
*TimeAPI* | [**GetClockifyTagMatch**](docs/TimeAPI.md#getclockifytagmatch) | **Get** /v1/api/time/connectors/clockify/tag-match | Read where each time tag goes in Clockify, per mapped project
*TimeAPI* | [**GetMyTimeSettings**](docs/TimeAPI.md#getmytimesettings) | **Get** /v1/api/time/settings/me | Read the caller&#39;s tracking rules, with the grouping an owner or admin set for them
*TimeAPI* | [**GetProjectBillingContract**](docs/TimeAPI.md#getprojectbillingcontract) | **Get** /v1/api/time/contracts/{projectId} | Get the active commercial billing contract for a project
*TimeAPI* | [**GetProjectPeopleSeconds**](docs/TimeAPI.md#getprojectpeopleseconds) | **Get** /v1/api/time/projects/{projectId}/people-seconds | Get your time and the whole team&#39;s time on a project in seconds
*TimeAPI* | [**GetTimeSettings**](docs/TimeAPI.md#gettimesettings) | **Get** /v1/api/time/settings | Read the workspace&#39;s time tracking settings
*TimeAPI* | [**IngestTimeSignals**](docs/TimeAPI.md#ingesttimesignals) | **Post** /v1/api/time/signals/ingest | Coalesce and ingest employee-private activity spans
*TimeAPI* | [**ListClientVisibleTimeEntries**](docs/TimeAPI.md#listclientvisibletimeentries) | **Get** /v1/api/time/client/entries | List client-visible submitted, approved, and locked time entries
*TimeAPI* | [**ListClockifyWorkspaces**](docs/TimeAPI.md#listclockifyworkspaces) | **Post** /v1/api/time/connectors/clockify/workspaces | List Clockify workspaces and the current user for the provided or stored API key
*TimeAPI* | [**ListPendingIdlePeriods**](docs/TimeAPI.md#listpendingidleperiods) | **Get** /v1/api/time/idle | List unresolved idle periods that overlap the caller&#39;s entries
*TimeAPI* | [**ListTimeEntries**](docs/TimeAPI.md#listtimeentries) | **Get** /v1/api/time/entries | List time entries
*TimeAPI* | [**ListTimeRateCards**](docs/TimeAPI.md#listtimeratecards) | **Get** /v1/api/time/rate-cards | List workspace, project, and member time rate cards
*TimeAPI* | [**ListTimeSignals**](docs/TimeAPI.md#listtimesignals) | **Get** /v1/api/time/signals | List the caller&#39;s private activity signals
*TimeAPI* | [**ListTimeSuggestions**](docs/TimeAPI.md#listtimesuggestions) | **Get** /v1/api/time/suggestions | List pending timer suggestions for the caller
*TimeAPI* | [**ListTimeTags**](docs/TimeAPI.md#listtimetags) | **Get** /v1/api/time/tags | List the workspace&#39;s time tags
*TimeAPI* | [**LockTimeEntriesForInvoice**](docs/TimeAPI.md#locktimeentriesforinvoice) | **Post** /v1/api/time/invoice-locks | Lock approved billable time entries into the client billable ledger
*TimeAPI* | [**PreviewTimeInvoiceLock**](docs/TimeAPI.md#previewtimeinvoicelock) | **Post** /v1/api/time/invoice-lock-preview | Preview time entries already billed as agent usage
*TimeAPI* | [**QueryActorTimeOverview**](docs/TimeAPI.md#queryactortimeoverview) | **Get** /v1/api/time/actor-overview | Query human and agent time for an overview
*TimeAPI* | [**QueryTimeReport**](docs/TimeAPI.md#querytimereport) | **Get** /v1/api/time/reports | Query aggregated daily rollup time reports
*TimeAPI* | [**ResolveIdlePeriod**](docs/TimeAPI.md#resolveidleperiod) | **Post** /v1/api/time/idle/resolve | Preview or apply an idle period resolution across overlapping entries
*TimeAPI* | [**StartTimeTimer**](docs/TimeAPI.md#starttimetimer) | **Post** /v1/api/time/timers/start | Start a work or break timer
*TimeAPI* | [**StopAllTimeTimers**](docs/TimeAPI.md#stopalltimetimers) | **Post** /v1/api/time/timers/stop-all | Stop all active running timers for the caller
*TimeAPI* | [**StopTimeTimer**](docs/TimeAPI.md#stoptimetimer) | **Post** /v1/api/time/timers/stop | Stop an active running timer
*TimeAPI* | [**TransitionTimeEntries**](docs/TimeAPI.md#transitiontimeentries) | **Post** /v1/api/time/entries/transition | Submit, approve, or return unlocked time entries
*TimeAPI* | [**UpdateTimeEntry**](docs/TimeAPI.md#updatetimeentry) | **Patch** /v1/api/time/entries/{id} | Update an unlocked time entry
*TimeAPI* | [**UpdateTimeSettings**](docs/TimeAPI.md#updatetimesettings) | **Put** /v1/api/time/settings | Update workspace time tracking settings and defaults
*TimeAPI* | [**UpdateTimeTags**](docs/TimeAPI.md#updatetimetags) | **Put** /v1/api/time/tags | Replace the workspace&#39;s time tags
*TimeAPI* | [**UpsertProjectBillingContract**](docs/TimeAPI.md#upsertprojectbillingcontract) | **Put** /v1/api/time/contracts/{projectId} | Create or update a project&#39;s commercial billing contract
*ToolsAPI* | [**CallTool**](docs/ToolsAPI.md#calltool) | **Post** /v1/api/tools/{toolId}/call | Create or revisit a durable tool invocation
*ToolsAPI* | [**DescribeTool**](docs/ToolsAPI.md#describetool) | **Get** /v1/api/tools/{toolId} | Read the accepted input schema and execution policy
*ToolsAPI* | [**GetToolCall**](docs/ToolsAPI.md#gettoolcall) | **Get** /v1/api/tool-calls/{callId} | Read a persisted tool result and cost status
*ToolsAPI* | [**GetToolConnection**](docs/ToolsAPI.md#gettoolconnection) | **Get** /v1/api/tools/connections/catalog | Read the state of the tool catalog connection
*ToolsAPI* | [**ListToolCalls**](docs/ToolsAPI.md#listtoolcalls) | **Get** /v1/api/tool-calls | List recent workspace tool invocations
*ToolsAPI* | [**RemoveToolConnection**](docs/ToolsAPI.md#removetoolconnection) | **Delete** /v1/api/tools/connections/catalog | Remove the workspace&#39;s own tool catalog connection
*ToolsAPI* | [**SaveToolConnection**](docs/ToolsAPI.md#savetoolconnection) | **Put** /v1/api/tools/connections/catalog | Save the workspace&#39;s own tool catalog connection
*ToolsAPI* | [**SearchTools**](docs/ToolsAPI.md#searchtools) | **Get** /v1/api/tools | Search available tools and inspect funding readiness
*WebProvidersAPI* | [**GetHlixCrawlStatus**](docs/WebProvidersAPI.md#gethlixcrawlstatus) | **Get** /v1/api/web-providers/crawl | Show hlix-crawl usage against the plan allowance
*WebProvidersAPI* | [**ListWebProviders**](docs/WebProvidersAPI.md#listwebproviders) | **Get** /v1/api/web-providers | List web-provider credential state
*WebProvidersAPI* | [**RemoveWebProviderKey**](docs/WebProvidersAPI.md#removewebproviderkey) | **Delete** /v1/api/web-providers/{provider}/key | Remove a stored web-provider key
*WebProvidersAPI* | [**SaveWebProviderKey**](docs/WebProvidersAPI.md#savewebproviderkey) | **Put** /v1/api/web-providers/{provider}/key | Add or replace a web-provider key
*WebProvidersAPI* | [**ToggleHlixCrawl**](docs/WebProvidersAPI.md#togglehlixcrawl) | **Patch** /v1/api/web-providers/crawl | Opt the workspace in or out of hlix-crawl
*WebProvidersAPI* | [**ToggleWebProvider**](docs/WebProvidersAPI.md#togglewebprovider) | **Patch** /v1/api/web-providers/{provider} | Enable or disable a stored web-provider key
*WorkspaceJoinAPI* | [**AddWorkspaceDomain**](docs/WorkspaceJoinAPI.md#addworkspacedomain) | **Post** /v1/api/workspace-domains | Allow a company email domain
*WorkspaceJoinAPI* | [**CreateWorkspaceInviteLink**](docs/WorkspaceJoinAPI.md#createworkspaceinvitelink) | **Post** /v1/api/workspace-invite-links | Create an invite link for the Member or Admin role
*WorkspaceJoinAPI* | [**JoinWorkspaceByEmailDomain**](docs/WorkspaceJoinAPI.md#joinworkspacebyemaildomain) | **Post** /v1/api/me/workspace-offers/{organizationId}/join | Join an offered workspace as Member
*WorkspaceJoinAPI* | [**JoinWorkspaceByInviteLink**](docs/WorkspaceJoinAPI.md#joinworkspacebyinvitelink) | **Post** /v1/api/invite-links/{token}/join | Join a workspace through an invite link
*WorkspaceJoinAPI* | [**ListWorkspaceDomains**](docs/WorkspaceJoinAPI.md#listworkspacedomains) | **Get** /v1/api/workspace-domains | List the company email domains people can join by
*WorkspaceJoinAPI* | [**ListWorkspaceInviteLinks**](docs/WorkspaceJoinAPI.md#listworkspaceinvitelinks) | **Get** /v1/api/workspace-invite-links | List the workspace&#39;s live invite links
*WorkspaceJoinAPI* | [**ListWorkspaceOffers**](docs/WorkspaceJoinAPI.md#listworkspaceoffers) | **Get** /v1/api/me/workspace-offers | Workspaces you can join by your verified email domain
*WorkspaceJoinAPI* | [**PreviewWorkspaceInviteLink**](docs/WorkspaceJoinAPI.md#previewworkspaceinvitelink) | **Get** /v1/api/invite-links/{token} | Read what an invite link opens
*WorkspaceJoinAPI* | [**RegenerateWorkspaceInviteLink**](docs/WorkspaceJoinAPI.md#regenerateworkspaceinvitelink) | **Post** /v1/api/workspace-invite-links/{id}/regenerate | Replace an invite link with a new one of the same role
*WorkspaceJoinAPI* | [**RemoveWorkspaceDomain**](docs/WorkspaceJoinAPI.md#removeworkspacedomain) | **Delete** /v1/api/workspace-domains/{id} | Stop allowing a company email domain
*WorkspaceJoinAPI* | [**RevokeWorkspaceInviteLink**](docs/WorkspaceJoinAPI.md#revokeworkspaceinvitelink) | **Delete** /v1/api/workspace-invite-links/{id} | Revoke an invite link
*WorkspacesAPI* | [**ListWorkspaces**](docs/WorkspacesAPI.md#listworkspaces) | **Get** /v1/api/workspaces | List the workspaces you belong to


## Documentation For Models

 - [ActivatePack](docs/ActivatePack.md)
 - [ActiveTimersResponse](docs/ActiveTimersResponse.md)
 - [ActiveTimersResponseTimersInner](docs/ActiveTimersResponseTimersInner.md)
 - [ActiveTimersResponseTimersInnerExcludedRangesInner](docs/ActiveTimersResponseTimersInnerExcludedRangesInner.md)
 - [ActivityEvent](docs/ActivityEvent.md)
 - [ActivitySummary](docs/ActivitySummary.md)
 - [ActivitySummaryActorsInner](docs/ActivitySummaryActorsInner.md)
 - [ActivitySummaryDailyInner](docs/ActivitySummaryDailyInner.md)
 - [ActivitySummaryEventTypesInner](docs/ActivitySummaryEventTypesInner.md)
 - [ActivitySummaryPeriod](docs/ActivitySummaryPeriod.md)
 - [ActorTimeResponse](docs/ActorTimeResponse.md)
 - [ActorTimeResponseDaysInner](docs/ActorTimeResponseDaysInner.md)
 - [ActorTimeResponsePeopleInner](docs/ActorTimeResponsePeopleInner.md)
 - [ActorTimeResponseProjectsInner](docs/ActorTimeResponseProjectsInner.md)
 - [ActorTimeResponseTotal](docs/ActorTimeResponseTotal.md)
 - [AddGrowthIndexLeads](docs/AddGrowthIndexLeads.md)
 - [AddGrowthSuppressions](docs/AddGrowthSuppressions.md)
 - [AddProjectMember](docs/AddProjectMember.md)
 - [AddTaskComment](docs/AddTaskComment.md)
 - [AddWorkspaceDomain](docs/AddWorkspaceDomain.md)
 - [AdhocPreview](docs/AdhocPreview.md)
 - [AdhocPreviewAccepted](docs/AdhocPreviewAccepted.md)
 - [AdhocPreviewAcceptedRepo](docs/AdhocPreviewAcceptedRepo.md)
 - [AdhocPreviewTarget](docs/AdhocPreviewTarget.md)
 - [AdhocPreviewTargetOneOf](docs/AdhocPreviewTargetOneOf.md)
 - [AdhocPreviewTargetOneOf1](docs/AdhocPreviewTargetOneOf1.md)
 - [AdhocPreviewTargetOneOf2](docs/AdhocPreviewTargetOneOf2.md)
 - [AdhocPreviewTargetOneOf3](docs/AdhocPreviewTargetOneOf3.md)
 - [AdjustBillable](docs/AdjustBillable.md)
 - [AgencyBillingProfileCleared](docs/AgencyBillingProfileCleared.md)
 - [AgencyBillingProfileState](docs/AgencyBillingProfileState.md)
 - [AgencyBillingProfileStateProfile](docs/AgencyBillingProfileStateProfile.md)
 - [AgencyBillingReport](docs/AgencyBillingReport.md)
 - [AgencyBillingReportBilling](docs/AgencyBillingReportBilling.md)
 - [AgencyBillingReportBillingCollectedInner](docs/AgencyBillingReportBillingCollectedInner.md)
 - [AgencyBillingReportBillingOverdueAging](docs/AgencyBillingReportBillingOverdueAging.md)
 - [AgencyBillingReportPeriod](docs/AgencyBillingReportPeriod.md)
 - [AgencyOverviewReport](docs/AgencyOverviewReport.md)
 - [AgencyOverviewReportAttentionInner](docs/AgencyOverviewReportAttentionInner.md)
 - [AgencyOverviewReportAttentionInnerAttentionItem](docs/AgencyOverviewReportAttentionInnerAttentionItem.md)
 - [AgencyOverviewReportCustomersInner](docs/AgencyOverviewReportCustomersInner.md)
 - [AgencyOverviewReportProjectsInner](docs/AgencyOverviewReportProjectsInner.md)
 - [AgencyOverviewReportProjectsInnerAgents](docs/AgencyOverviewReportProjectsInnerAgents.md)
 - [AgencyOverviewReportProjectsInnerApprovals](docs/AgencyOverviewReportProjectsInnerApprovals.md)
 - [AgencyOverviewReportProjectsInnerCycles](docs/AgencyOverviewReportProjectsInnerCycles.md)
 - [AgencyOverviewReportProjectsInnerDeployments](docs/AgencyOverviewReportProjectsInnerDeployments.md)
 - [AgencyOverviewReportProjectsInnerHealth](docs/AgencyOverviewReportProjectsInnerHealth.md)
 - [AgencyOverviewReportProjectsInnerHealthReasonsInner](docs/AgencyOverviewReportProjectsInnerHealthReasonsInner.md)
 - [AgencyOverviewReportProjectsInnerTasks](docs/AgencyOverviewReportProjectsInnerTasks.md)
 - [AgencyOverviewReportSummary](docs/AgencyOverviewReportSummary.md)
 - [AgencyOverviewReportUsage](docs/AgencyOverviewReportUsage.md)
 - [AgencyProjectsReport](docs/AgencyProjectsReport.md)
 - [Agent](docs/Agent.md)
 - [AgentAvatarImage](docs/AgentAvatarImage.md)
 - [AgentCapabilities](docs/AgentCapabilities.md)
 - [AgentCapabilitiesImage](docs/AgentCapabilitiesImage.md)
 - [AgentHome](docs/AgentHome.md)
 - [AgentHomeLookup](docs/AgentHomeLookup.md)
 - [AgentMatches](docs/AgentMatches.md)
 - [AgentMatchesMatchesInner](docs/AgentMatchesMatchesInner.md)
 - [AgentPublication](docs/AgentPublication.md)
 - [AgentPublicationPayment](docs/AgentPublicationPayment.md)
 - [AgentRun](docs/AgentRun.md)
 - [AgentRunSnapshot](docs/AgentRunSnapshot.md)
 - [AgentRunSummary](docs/AgentRunSummary.md)
 - [AgentUsageRollup](docs/AgentUsageRollup.md)
 - [AgentUsageRollupByPromptKeyInner](docs/AgentUsageRollupByPromptKeyInner.md)
 - [AgentUsageRollupByRoleInner](docs/AgentUsageRollupByRoleInner.md)
 - [AgentUsageRollupCharts](docs/AgentUsageRollupCharts.md)
 - [AgentUsageRollupChartsByModelInner](docs/AgentUsageRollupChartsByModelInner.md)
 - [AgentUsageRollupChartsDailyInner](docs/AgentUsageRollupChartsDailyInner.md)
 - [AgentUsageRollupTotals](docs/AgentUsageRollupTotals.md)
 - [AiBatchAccepted](docs/AiBatchAccepted.md)
 - [AiBatchAcceptedJob](docs/AiBatchAcceptedJob.md)
 - [AiBatchPoll](docs/AiBatchPoll.md)
 - [AiBatchRead](docs/AiBatchRead.md)
 - [AiBatchReadItemsInner](docs/AiBatchReadItemsInner.md)
 - [AiCapabilityDisabled](docs/AiCapabilityDisabled.md)
 - [AiDocument](docs/AiDocument.md)
 - [AiDocumentParsed](docs/AiDocumentParsed.md)
 - [AiDocumentParsedDocument](docs/AiDocumentParsedDocument.md)
 - [AiDocumentRead](docs/AiDocumentRead.md)
 - [AiGeneratedImages](docs/AiGeneratedImages.md)
 - [AiGeneratedImagesUsage](docs/AiGeneratedImagesUsage.md)
 - [AiInputRefused](docs/AiInputRefused.md)
 - [AiMediaJobAccepted](docs/AiMediaJobAccepted.md)
 - [AiMediaJobAcceptedJob](docs/AiMediaJobAcceptedJob.md)
 - [AiMediaJobRead](docs/AiMediaJobRead.md)
 - [AiSpeech](docs/AiSpeech.md)
 - [AiSpeechVoice](docs/AiSpeechVoice.md)
 - [AiTextResult](docs/AiTextResult.md)
 - [AiUpstreamFailed](docs/AiUpstreamFailed.md)
 - [AlertRoute](docs/AlertRoute.md)
 - [AlertRouteRemoved](docs/AlertRouteRemoved.md)
 - [AlertSettings](docs/AlertSettings.md)
 - [AlertSettingsSlack](docs/AlertSettingsSlack.md)
 - [AlertSettingsSlackRoute](docs/AlertSettingsSlackRoute.md)
 - [AlertSettingsSlackWorkspacesInner](docs/AlertSettingsSlackWorkspacesInner.md)
 - [AlertSettingsTelegram](docs/AlertSettingsTelegram.md)
 - [AlertSettingsTelegramChatsInner](docs/AlertSettingsTelegramChatsInner.md)
 - [AlertTestResult](docs/AlertTestResult.md)
 - [AnalyzeMedia](docs/AnalyzeMedia.md)
 - [AnalyzeMediaSource](docs/AnalyzeMediaSource.md)
 - [AnalyzeMediaSourceAnyOf](docs/AnalyzeMediaSourceAnyOf.md)
 - [AnalyzeMediaSourceAnyOf1](docs/AnalyzeMediaSourceAnyOf1.md)
 - [AnthropicError](docs/AnthropicError.md)
 - [AnthropicErrorError](docs/AnthropicErrorError.md)
 - [AnthropicMessage](docs/AnthropicMessage.md)
 - [AnthropicMessages](docs/AnthropicMessages.md)
 - [ApiError](docs/ApiError.md)
 - [ApplicationArchitecture](docs/ApplicationArchitecture.md)
 - [ApplicationArchitectureCoverage](docs/ApplicationArchitectureCoverage.md)
 - [ApplicationArchitectureCycle](docs/ApplicationArchitectureCycle.md)
 - [ApplicationArchitectureCycleChecks](docs/ApplicationArchitectureCycleChecks.md)
 - [ApplicationArchitectureEdgesInner](docs/ApplicationArchitectureEdgesInner.md)
 - [ApplicationArchitectureEdgesInnerEvidenceInner](docs/ApplicationArchitectureEdgesInnerEvidenceInner.md)
 - [ApplicationArchitectureNodesInner](docs/ApplicationArchitectureNodesInner.md)
 - [ApplicationArchitectureRepositoriesInner](docs/ApplicationArchitectureRepositoriesInner.md)
 - [Approval](docs/Approval.md)
 - [ApprovalListItem](docs/ApprovalListItem.md)
 - [ApproveClientRequest](docs/ApproveClientRequest.md)
 - [ApproveGrowthMessage](docs/ApproveGrowthMessage.md)
 - [AskClientQuestion](docs/AskClientQuestion.md)
 - [Assign](docs/Assign.md)
 - [AssignedServiceTools](docs/AssignedServiceTools.md)
 - [AssignedServiceToolsToolsInner](docs/AssignedServiceToolsToolsInner.md)
 - [AttachDesignSystem](docs/AttachDesignSystem.md)
 - [AttachGithubRepository](docs/AttachGithubRepository.md)
 - [AttachProjectRepo](docs/AttachProjectRepo.md)
 - [AttentionSummary](docs/AttentionSummary.md)
 - [AttentionSummaryCountsByKind](docs/AttentionSummaryCountsByKind.md)
 - [AttentionSummaryItemsInner](docs/AttentionSummaryItemsInner.md)
 - [AttentionSummaryItemsInnerSource](docs/AttentionSummaryItemsInnerSource.md)
 - [AttentionSummaryItemsInnerVault](docs/AttentionSummaryItemsInnerVault.md)
 - [AuditChainVerification](docs/AuditChainVerification.md)
 - [AuditEntryDetail](docs/AuditEntryDetail.md)
 - [AuditEntryDetailCorrelated](docs/AuditEntryDetailCorrelated.md)
 - [AuditEntryDetailCorrelatedAgentRunsInner](docs/AuditEntryDetailCorrelatedAgentRunsInner.md)
 - [AuditEntryDetailCorrelatedEventsInner](docs/AuditEntryDetailCorrelatedEventsInner.md)
 - [AuditEntryDetailEntry](docs/AuditEntryDetailEntry.md)
 - [AuditPage](docs/AuditPage.md)
 - [AutoRecharge](docs/AutoRecharge.md)
 - [AutoRechargeLastFailure](docs/AutoRechargeLastFailure.md)
 - [AutomationCapabilitiesResponse](docs/AutomationCapabilitiesResponse.md)
 - [AutomationCapabilitiesResponseCapabilitiesInner](docs/AutomationCapabilitiesResponseCapabilitiesInner.md)
 - [AutomationCapabilitiesResponseCapabilitiesInnerAvailability](docs/AutomationCapabilitiesResponseCapabilitiesInnerAvailability.md)
 - [AutomationCapabilityResponse](docs/AutomationCapabilityResponse.md)
 - [AutomationCapabilityResponseAgentsInner](docs/AutomationCapabilityResponseAgentsInner.md)
 - [AutomationCapabilityResponseDevicesInner](docs/AutomationCapabilityResponseDevicesInner.md)
 - [AutomationDetailResponse](docs/AutomationDetailResponse.md)
 - [AutomationDetailResponseAutomation](docs/AutomationDetailResponseAutomation.md)
 - [AutomationDetailResponseDraft](docs/AutomationDetailResponseDraft.md)
 - [AutomationDetailResponseDraftDefinition](docs/AutomationDetailResponseDraftDefinition.md)
 - [AutomationDetailResponseDraftDefinitionExecutionIdentity](docs/AutomationDetailResponseDraftDefinitionExecutionIdentity.md)
 - [AutomationDetailResponseDraftDefinitionStepsInner](docs/AutomationDetailResponseDraftDefinitionStepsInner.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue](docs/AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerBindingsValueAnyOf](docs/AutomationDetailResponseDraftDefinitionStepsInnerBindingsValueAnyOf.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerBindingsValueAnyOf1](docs/AutomationDetailResponseDraftDefinitionStepsInnerBindingsValueAnyOf1.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerCondition](docs/AutomationDetailResponseDraftDefinitionStepsInnerCondition.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerConditionEquals](docs/AutomationDetailResponseDraftDefinitionStepsInnerConditionEquals.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue](docs/AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerTarget](docs/AutomationDetailResponseDraftDefinitionStepsInnerTarget.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf](docs/AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf.md)
 - [AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1](docs/AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1.md)
 - [AutomationDetailResponseDraftDefinitionTrigger](docs/AutomationDetailResponseDraftDefinitionTrigger.md)
 - [AutomationDetailResponsePublished](docs/AutomationDetailResponsePublished.md)
 - [AutomationDeviceClaim](docs/AutomationDeviceClaim.md)
 - [AutomationDeviceClaimJob](docs/AutomationDeviceClaimJob.md)
 - [AutomationDeviceGrant](docs/AutomationDeviceGrant.md)
 - [AutomationDeviceProof](docs/AutomationDeviceProof.md)
 - [AutomationDeviceReceipt](docs/AutomationDeviceReceipt.md)
 - [AutomationDeviceReceiptOneOf](docs/AutomationDeviceReceiptOneOf.md)
 - [AutomationDeviceReceiptOneOf1](docs/AutomationDeviceReceiptOneOf1.md)
 - [AutomationDraftBody](docs/AutomationDraftBody.md)
 - [AutomationDraftBodyAnyOf](docs/AutomationDraftBodyAnyOf.md)
 - [AutomationDraftBodyAnyOf1](docs/AutomationDraftBodyAnyOf1.md)
 - [AutomationDraftBodyAnyOfDefinition](docs/AutomationDraftBodyAnyOfDefinition.md)
 - [AutomationDraftResponse](docs/AutomationDraftResponse.md)
 - [AutomationDraftResponseIssuesInner](docs/AutomationDraftResponseIssuesInner.md)
 - [AutomationDraftResponseWebhook](docs/AutomationDraftResponseWebhook.md)
 - [AutomationEnabledBody](docs/AutomationEnabledBody.md)
 - [AutomationEnabledResponse](docs/AutomationEnabledResponse.md)
 - [AutomationPreviewBody](docs/AutomationPreviewBody.md)
 - [AutomationPreviewResponse](docs/AutomationPreviewResponse.md)
 - [AutomationPreviewResponseStepsInner](docs/AutomationPreviewResponseStepsInner.md)
 - [AutomationPreviewResponseStepsInnerTarget](docs/AutomationPreviewResponseStepsInnerTarget.md)
 - [AutomationPublicationResponse](docs/AutomationPublicationResponse.md)
 - [AutomationPublishBody](docs/AutomationPublishBody.md)
 - [AutomationRunResponse](docs/AutomationRunResponse.md)
 - [AutomationRunResponseStepsInner](docs/AutomationRunResponseStepsInner.md)
 - [AutomationRunsResponse](docs/AutomationRunsResponse.md)
 - [AutomationRunsResponseItemsInner](docs/AutomationRunsResponseItemsInner.md)
 - [AutomationServiceFailure](docs/AutomationServiceFailure.md)
 - [AutomationStartBody](docs/AutomationStartBody.md)
 - [AutomationWebhookDeliveriesResponse](docs/AutomationWebhookDeliveriesResponse.md)
 - [AutomationWebhookDeliveriesResponseItemsInner](docs/AutomationWebhookDeliveriesResponseItemsInner.md)
 - [AutomationWebhookResponse](docs/AutomationWebhookResponse.md)
 - [AutomationWebhookResponseWebhook](docs/AutomationWebhookResponseWebhook.md)
 - [AutomationWebhookRotateResponse](docs/AutomationWebhookRotateResponse.md)
 - [AutomationsResponse](docs/AutomationsResponse.md)
 - [AutopilotCanceled](docs/AutopilotCanceled.md)
 - [AutopilotControl](docs/AutopilotControl.md)
 - [AutopilotControlOneOf](docs/AutopilotControlOneOf.md)
 - [AutopilotControlOneOf1](docs/AutopilotControlOneOf1.md)
 - [AutopilotControlOneOf1CyclesInner](docs/AutopilotControlOneOf1CyclesInner.md)
 - [AutopilotControlResult](docs/AutopilotControlResult.md)
 - [AutopilotControlResultCyclesInner](docs/AutopilotControlResultCyclesInner.md)
 - [AutopilotControlResultCyclesInnerTakeover](docs/AutopilotControlResultCyclesInnerTakeover.md)
 - [AutopilotControlResultCyclesInnerTakeoverSummary](docs/AutopilotControlResultCyclesInnerTakeoverSummary.md)
 - [AutopilotControlResultCyclesInnerTakeoverSummarySaved](docs/AutopilotControlResultCyclesInnerTakeoverSummarySaved.md)
 - [AutopilotPullRequest](docs/AutopilotPullRequest.md)
 - [AutopilotStarted](docs/AutopilotStarted.md)
 - [AutopilotStartedAutopilot](docs/AutopilotStartedAutopilot.md)
 - [AutopilotStartedAutopilotPendingBranchDeletesInner](docs/AutopilotStartedAutopilotPendingBranchDeletesInner.md)
 - [AutopilotStartedAutopilotRepoStatesValue](docs/AutopilotStartedAutopilotRepoStatesValue.md)
 - [AutopilotStartedAutopilotScope](docs/AutopilotStartedAutopilotScope.md)
 - [AutopilotStartedAutopilotScopeOneOf](docs/AutopilotStartedAutopilotScopeOneOf.md)
 - [AutopilotStartedAutopilotScopeOneOf1](docs/AutopilotStartedAutopilotScopeOneOf1.md)
 - [AvailablePack](docs/AvailablePack.md)
 - [BillingCheckout](docs/BillingCheckout.md)
 - [BillingCheckoutSession](docs/BillingCheckoutSession.md)
 - [BillingPortalSession](docs/BillingPortalSession.md)
 - [BillingRefresh](docs/BillingRefresh.md)
 - [BillingTopUp](docs/BillingTopUp.md)
 - [BonusActions](docs/BonusActions.md)
 - [BonusActionsActionsInner](docs/BonusActionsActionsInner.md)
 - [BonusClaim](docs/BonusClaim.md)
 - [BranchCycleOpened](docs/BranchCycleOpened.md)
 - [BrandAssetRecolored](docs/BrandAssetRecolored.md)
 - [BrandAssetUploaded](docs/BrandAssetUploaded.md)
 - [BrowsersOff](docs/BrowsersOff.md)
 - [BuildDesign](docs/BuildDesign.md)
 - [CampaignNumbersValue](docs/CampaignNumbersValue.md)
 - [CancelAutopilot](docs/CancelAutopilot.md)
 - [CanvasAgentOps](docs/CanvasAgentOps.md)
 - [CanvasAgentOpsOpsInner](docs/CanvasAgentOpsOpsInner.md)
 - [CanvasAgentOpsOpsInnerOneOf](docs/CanvasAgentOpsOpsInnerOneOf.md)
 - [CanvasAgentOpsOpsInnerOneOf1](docs/CanvasAgentOpsOpsInnerOneOf1.md)
 - [CanvasAgentOpsOpsInnerOneOf1Set](docs/CanvasAgentOpsOpsInnerOneOf1Set.md)
 - [CanvasAgentOpsOpsInnerOneOf1SetSketch](docs/CanvasAgentOpsOpsInnerOneOf1SetSketch.md)
 - [CanvasAgentOpsOpsInnerOneOf2](docs/CanvasAgentOpsOpsInnerOneOf2.md)
 - [CanvasAgentOpsOpsInnerOneOfElement](docs/CanvasAgentOpsOpsInnerOneOfElement.md)
 - [CanvasAgentOpsOpsInnerOneOfElementFrom](docs/CanvasAgentOpsOpsInnerOneOfElementFrom.md)
 - [CanvasAgentOpsOpsInnerOneOfElementFromAnyOf](docs/CanvasAgentOpsOpsInnerOneOfElementFromAnyOf.md)
 - [CanvasAgentOpsOpsInnerOneOfElementFromAnyOf1](docs/CanvasAgentOpsOpsInnerOneOfElementFromAnyOf1.md)
 - [CanvasAgentOpsOpsInnerOneOfElementSketch](docs/CanvasAgentOpsOpsInnerOneOfElementSketch.md)
 - [CanvasAgentOpsOpsInnerOneOfElementSketchAnyOfInner](docs/CanvasAgentOpsOpsInnerOneOfElementSketchAnyOfInner.md)
 - [CanvasAgentOpsOpsInnerOneOfElementTo](docs/CanvasAgentOpsOpsInnerOneOfElementTo.md)
 - [CanvasAgentUndo](docs/CanvasAgentUndo.md)
 - [CanvasAgentView](docs/CanvasAgentView.md)
 - [CanvasAgentViewElementsInner](docs/CanvasAgentViewElementsInner.md)
 - [CanvasAgentViewOccupiedInner](docs/CanvasAgentViewOccupiedInner.md)
 - [CanvasAgentWrite](docs/CanvasAgentWrite.md)
 - [CanvasAgentWriteOpsInner](docs/CanvasAgentWriteOpsInner.md)
 - [CanvasAgentWriteOpsInnerOneOf](docs/CanvasAgentWriteOpsInnerOneOf.md)
 - [CanvasCommentPage](docs/CanvasCommentPage.md)
 - [CanvasCommentPageCommentsInner](docs/CanvasCommentPageCommentsInner.md)
 - [CanvasCommentPageCommentsInnerAttachmentsInner](docs/CanvasCommentPageCommentsInnerAttachmentsInner.md)
 - [CanvasCommentPageCommentsInnerCycle](docs/CanvasCommentPageCommentsInnerCycle.md)
 - [CanvasCommentPageCommentsInnerElementHint](docs/CanvasCommentPageCommentsInnerElementHint.md)
 - [CanvasCommentResolved](docs/CanvasCommentResolved.md)
 - [CanvasCommentsSent](docs/CanvasCommentsSent.md)
 - [CanvasCommentsSentCommentsInner](docs/CanvasCommentsSentCommentsInner.md)
 - [ChangeFilePatch](docs/ChangeFilePatch.md)
 - [ChatAttachment](docs/ChatAttachment.md)
 - [ChatCompletion](docs/ChatCompletion.md)
 - [ChatCompletions](docs/ChatCompletions.md)
 - [ChatCompletionsStreamOptions](docs/ChatCompletionsStreamOptions.md)
 - [ChatDirectoryResponse](docs/ChatDirectoryResponse.md)
 - [ChatDirectoryResponseItemsInner](docs/ChatDirectoryResponseItemsInner.md)
 - [ChatDirectoryResponseProjectsInner](docs/ChatDirectoryResponseProjectsInner.md)
 - [ChatLinkCreated](docs/ChatLinkCreated.md)
 - [ChatLinkCreatedLink](docs/ChatLinkCreatedLink.md)
 - [ChatLinkResponse](docs/ChatLinkResponse.md)
 - [ChatLinkResponseLink](docs/ChatLinkResponseLink.md)
 - [ChatRefusal](docs/ChatRefusal.md)
 - [ChatUrgent](docs/ChatUrgent.md)
 - [ChatUrgentResponse](docs/ChatUrgentResponse.md)
 - [ChatUrgentResponseStoppedInner](docs/ChatUrgentResponseStoppedInner.md)
 - [ClassifyGrowthMessage](docs/ClassifyGrowthMessage.md)
 - [ClientAccount](docs/ClientAccount.md)
 - [ClientActionItem](docs/ClientActionItem.md)
 - [ClientActionItemInvoice](docs/ClientActionItemInvoice.md)
 - [ClientActionItemPlan](docs/ClientActionItemPlan.md)
 - [ClientActionItemSource](docs/ClientActionItemSource.md)
 - [ClientActivityItem](docs/ClientActivityItem.md)
 - [ClientActivityItemActor](docs/ClientActivityItemActor.md)
 - [ClientActivityItemSource](docs/ClientActivityItemSource.md)
 - [ClientBillable](docs/ClientBillable.md)
 - [ClientBillableRateSnapshot](docs/ClientBillableRateSnapshot.md)
 - [ClientBillableRateSnapshotAnyOf](docs/ClientBillableRateSnapshotAnyOf.md)
 - [ClientBillableRateSnapshotAnyOf1](docs/ClientBillableRateSnapshotAnyOf1.md)
 - [ClientBillableView](docs/ClientBillableView.md)
 - [ClientBillingReport](docs/ClientBillingReport.md)
 - [ClientBillingReportInvoicesInner](docs/ClientBillingReportInvoicesInner.md)
 - [ClientHistoryPage](docs/ClientHistoryPage.md)
 - [ClientHistoryPageItemsInner](docs/ClientHistoryPageItemsInner.md)
 - [ClientInvoice](docs/ClientInvoice.md)
 - [ClientInvoiceLinesInner](docs/ClientInvoiceLinesInner.md)
 - [ClientNoteRefusal](docs/ClientNoteRefusal.md)
 - [ClientOverviewReport](docs/ClientOverviewReport.md)
 - [ClientOverviewReportProjectsInner](docs/ClientOverviewReportProjectsInner.md)
 - [ClientOverviewReportSummary](docs/ClientOverviewReportSummary.md)
 - [ClientPaymentLink](docs/ClientPaymentLink.md)
 - [ClientPortalOverview](docs/ClientPortalOverview.md)
 - [ClientPortalOverviewProjectsInner](docs/ClientPortalOverviewProjectsInner.md)
 - [ClientPortalTimeResponse](docs/ClientPortalTimeResponse.md)
 - [ClientPortalTimeResponseBillingPeriod](docs/ClientPortalTimeResponseBillingPeriod.md)
 - [ClientPortalTimeResponseBillingSummary](docs/ClientPortalTimeResponseBillingSummary.md)
 - [ClientPortalTimeResponseBillingSummaryOneOf](docs/ClientPortalTimeResponseBillingSummaryOneOf.md)
 - [ClientPortalTimeResponseBillingSummaryOneOf1](docs/ClientPortalTimeResponseBillingSummaryOneOf1.md)
 - [ClientPortalTimeResponseBillingSummaryOneOf2](docs/ClientPortalTimeResponseBillingSummaryOneOf2.md)
 - [ClientPortalTimeResponseBillingSummaryOneOf3](docs/ClientPortalTimeResponseBillingSummaryOneOf3.md)
 - [ClientPortalTimeResponseBillingSummaryOneOf4](docs/ClientPortalTimeResponseBillingSummaryOneOf4.md)
 - [ClientPortalTimeResponseContract](docs/ClientPortalTimeResponseContract.md)
 - [ClientPortalTimeResponseContractRateTiersInner](docs/ClientPortalTimeResponseContractRateTiersInner.md)
 - [ClientPortalTimeResponseDaysInner](docs/ClientPortalTimeResponseDaysInner.md)
 - [ClientPortalTimeResponseDaysInnerGroupsInner](docs/ClientPortalTimeResponseDaysInnerGroupsInner.md)
 - [ClientPortalTimeResponseDaysInnerGroupsInnerSessionsInner](docs/ClientPortalTimeResponseDaysInnerGroupsInnerSessionsInner.md)
 - [ClientPortalTimeResponseHoursSplit](docs/ClientPortalTimeResponseHoursSplit.md)
 - [ClientPortalTimeResponseProjectsInner](docs/ClientPortalTimeResponseProjectsInner.md)
 - [ClientPortalTimeResponseSettings](docs/ClientPortalTimeResponseSettings.md)
 - [ClientPortalTimeResponseUsage](docs/ClientPortalTimeResponseUsage.md)
 - [ClientPortalUsageReport](docs/ClientPortalUsageReport.md)
 - [ClientPortalUsageReportActivityInner](docs/ClientPortalUsageReportActivityInner.md)
 - [ClientPortalUsageReportActivityInnerCycle](docs/ClientPortalUsageReportActivityInnerCycle.md)
 - [ClientPortalUsageReportActivityInnerWho](docs/ClientPortalUsageReportActivityInnerWho.md)
 - [ClientPortalUsageReportAgentCharges](docs/ClientPortalUsageReportAgentCharges.md)
 - [ClientPortalUsageReportAgentCostsInner](docs/ClientPortalUsageReportAgentCostsInner.md)
 - [ClientPortalUsageReportAgents](docs/ClientPortalUsageReportAgents.md)
 - [ClientPortalUsageReportBank](docs/ClientPortalUsageReportBank.md)
 - [ClientPortalUsageReportBankMonthsInner](docs/ClientPortalUsageReportBankMonthsInner.md)
 - [ClientPortalUsageReportBilling](docs/ClientPortalUsageReportBilling.md)
 - [ClientPortalUsageReportCyclesInner](docs/ClientPortalUsageReportCyclesInner.md)
 - [ClientPortalUsageReportDaysInner](docs/ClientPortalUsageReportDaysInner.md)
 - [ClientPortalUsageReportPeriod](docs/ClientPortalUsageReportPeriod.md)
 - [ClientPortalUsageReportPrevious](docs/ClientPortalUsageReportPrevious.md)
 - [ClientPortalUsageReportProjectsInner](docs/ClientPortalUsageReportProjectsInner.md)
 - [ClientPortalUsageReportRequestsInner](docs/ClientPortalUsageReportRequestsInner.md)
 - [ClientPortalUsageReportRetainer](docs/ClientPortalUsageReportRetainer.md)
 - [ClientPortalUsageReportTeam](docs/ClientPortalUsageReportTeam.md)
 - [ClientProjectsReport](docs/ClientProjectsReport.md)
 - [ClientRequestAgencyMessage](docs/ClientRequestAgencyMessage.md)
 - [ClientRequestAgencyMessageResult](docs/ClientRequestAgencyMessageResult.md)
 - [ClientRequestDetail](docs/ClientRequestDetail.md)
 - [ClientRequestDetailAttachmentsInner](docs/ClientRequestDetailAttachmentsInner.md)
 - [ClientRequestDetailCurrentPlan](docs/ClientRequestDetailCurrentPlan.md)
 - [ClientRequestDetailCurrentPlanPlan](docs/ClientRequestDetailCurrentPlanPlan.md)
 - [ClientRequestDetailCurrentPlanPlanDesign](docs/ClientRequestDetailCurrentPlanPlanDesign.md)
 - [ClientRequestDetailCurrentPlanPlanStepsInner](docs/ClientRequestDetailCurrentPlanPlanStepsInner.md)
 - [ClientRequestDetailCurrentPlanPlanWalkthroughInner](docs/ClientRequestDetailCurrentPlanPlanWalkthroughInner.md)
 - [ClientRequestDetailHistoryInner](docs/ClientRequestDetailHistoryInner.md)
 - [ClientRequestDetailMessagesInner](docs/ClientRequestDetailMessagesInner.md)
 - [ClientRequestDetailMessagesInnerAuthor](docs/ClientRequestDetailMessagesInnerAuthor.md)
 - [ClientRequestDetailMessagesInnerMetadata](docs/ClientRequestDetailMessagesInnerMetadata.md)
 - [ClientRequestDetailMessagesInnerPartsInner](docs/ClientRequestDetailMessagesInnerPartsInner.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf1](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf1.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf2](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf2.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf2Spec](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf2Spec.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf2SpecComponentsInner](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf2SpecComponentsInner.md)
 - [ClientRequestDetailMessagesInnerPartsInnerOneOf3](docs/ClientRequestDetailMessagesInnerPartsInnerOneOf3.md)
 - [ClientRequestList](docs/ClientRequestList.md)
 - [ClientRequestListRequestsInner](docs/ClientRequestListRequestsInner.md)
 - [ClientRequestListRequestsInnerLastMessage](docs/ClientRequestListRequestsInnerLastMessage.md)
 - [ClientRequestNote](docs/ClientRequestNote.md)
 - [ClientRequestNoteResult](docs/ClientRequestNoteResult.md)
 - [ClientRequestPlanRevision](docs/ClientRequestPlanRevision.md)
 - [ClientTimeSummaryResponse](docs/ClientTimeSummaryResponse.md)
 - [ClientTimeSummaryResponseBucketsInner](docs/ClientTimeSummaryResponseBucketsInner.md)
 - [ClientTimeSummaryResponseProjectsInner](docs/ClientTimeSummaryResponseProjectsInner.md)
 - [ClockifyCatalogRequest](docs/ClockifyCatalogRequest.md)
 - [ClockifyCatalogResponse](docs/ClockifyCatalogResponse.md)
 - [ClockifyCatalogResponseProjectsInner](docs/ClockifyCatalogResponseProjectsInner.md)
 - [ClockifyCatalogResponseProjectsInnerTasksInner](docs/ClockifyCatalogResponseProjectsInnerTasksInner.md)
 - [ClockifyCatalogResponseTagsInner](docs/ClockifyCatalogResponseTagsInner.md)
 - [ClockifyCatalogResponseUser](docs/ClockifyCatalogResponseUser.md)
 - [ClockifyConnectionResponse](docs/ClockifyConnectionResponse.md)
 - [ClockifyConnectionResponseSettings](docs/ClockifyConnectionResponseSettings.md)
 - [ClockifyConnectionResponseSettingsProjectMapValue](docs/ClockifyConnectionResponseSettingsProjectMapValue.md)
 - [ClockifyConnectionResponseSettingsSendTiming](docs/ClockifyConnectionResponseSettingsSendTiming.md)
 - [ClockifyConnectionResponseSettingsSendTimingOneOf](docs/ClockifyConnectionResponseSettingsSendTimingOneOf.md)
 - [ClockifyConnectionResponseSettingsSendTimingOneOf1](docs/ClockifyConnectionResponseSettingsSendTimingOneOf1.md)
 - [ClockifyDisconnectedResponse](docs/ClockifyDisconnectedResponse.md)
 - [ClockifyTagMatchResponseInner](docs/ClockifyTagMatchResponseInner.md)
 - [ClockifyTagMatchResponseInnerMatchesInner](docs/ClockifyTagMatchResponseInnerMatchesInner.md)
 - [ClockifyWorkspacesRequest](docs/ClockifyWorkspacesRequest.md)
 - [ClockifyWorkspacesResponse](docs/ClockifyWorkspacesResponse.md)
 - [ClockifyWorkspacesResponseWorkspacesInner](docs/ClockifyWorkspacesResponseWorkspacesInner.md)
 - [ClusterAgentListResponseInner](docs/ClusterAgentListResponseInner.md)
 - [ClusterBenchmarkEstimate](docs/ClusterBenchmarkEstimate.md)
 - [ClusterBenchmarkFixPr](docs/ClusterBenchmarkFixPr.md)
 - [ClusterBenchmarkFixPrBody](docs/ClusterBenchmarkFixPrBody.md)
 - [ClusterBenchmarkList](docs/ClusterBenchmarkList.md)
 - [ClusterBenchmarkListBenchmarksInner](docs/ClusterBenchmarkListBenchmarksInner.md)
 - [ClusterBenchmarkListBenchmarksInnerLastRun](docs/ClusterBenchmarkListBenchmarksInnerLastRun.md)
 - [ClusterBenchmarkListBenchmarksInnerLastRunCases](docs/ClusterBenchmarkListBenchmarksInnerLastRunCases.md)
 - [ClusterBenchmarkRefusal](docs/ClusterBenchmarkRefusal.md)
 - [ClusterBenchmarkReplayOptions](docs/ClusterBenchmarkReplayOptions.md)
 - [ClusterBenchmarkReplayOptionsCyclesInner](docs/ClusterBenchmarkReplayOptionsCyclesInner.md)
 - [ClusterBenchmarkReplayOptionsRevisionsInner](docs/ClusterBenchmarkReplayOptionsRevisionsInner.md)
 - [ClusterBenchmarkRun](docs/ClusterBenchmarkRun.md)
 - [ClusterBenchmarkRunList](docs/ClusterBenchmarkRunList.md)
 - [ClusterBenchmarkRunListRunsInner](docs/ClusterBenchmarkRunListRunsInner.md)
 - [ClusterBenchmarkRunResultsInner](docs/ClusterBenchmarkRunResultsInner.md)
 - [ClusterBenchmarkRunResultsInnerScoresInner](docs/ClusterBenchmarkRunResultsInnerScoresInner.md)
 - [ClusterBenchmarkStartBody](docs/ClusterBenchmarkStartBody.md)
 - [ClusterBenchmarkStartBodyReplay](docs/ClusterBenchmarkStartBodyReplay.md)
 - [ClusterCheck](docs/ClusterCheck.md)
 - [ClusterCheckBody](docs/ClusterCheckBody.md)
 - [ClusterCheckBodyAnyOf](docs/ClusterCheckBodyAnyOf.md)
 - [ClusterCheckBodyAnyOf1](docs/ClusterCheckBodyAnyOf1.md)
 - [ClusterCheckBodyAnyOf1ChangesInner](docs/ClusterCheckBodyAnyOf1ChangesInner.md)
 - [ClusterCheckBodyAnyOfFilesInner](docs/ClusterCheckBodyAnyOfFilesInner.md)
 - [ClusterCheckIssuesInner](docs/ClusterCheckIssuesInner.md)
 - [ClusterCheckNoticesInner](docs/ClusterCheckNoticesInner.md)
 - [ClusterCostDays](docs/ClusterCostDays.md)
 - [ClusterCostDaysDaysInner](docs/ClusterCostDaysDaysInner.md)
 - [ClusterCreateBody](docs/ClusterCreateBody.md)
 - [ClusterCreated](docs/ClusterCreated.md)
 - [ClusterCreatedRebuilt](docs/ClusterCreatedRebuilt.md)
 - [ClusterDeleted](docs/ClusterDeleted.md)
 - [ClusterDetail](docs/ClusterDetail.md)
 - [ClusterDetailProjectsInner](docs/ClusterDetailProjectsInner.md)
 - [ClusterDetailRecentRunsInner](docs/ClusterDetailRecentRunsInner.md)
 - [ClusterDetailRecentRunsInnerScoresInner](docs/ClusterDetailRecentRunsInnerScoresInner.md)
 - [ClusterDraft](docs/ClusterDraft.md)
 - [ClusterDraftBody](docs/ClusterDraftBody.md)
 - [ClusterDraftBodyStart](docs/ClusterDraftBodyStart.md)
 - [ClusterDraftBodyStartOneOf](docs/ClusterDraftBodyStartOneOf.md)
 - [ClusterDraftBodyStartOneOf1](docs/ClusterDraftBodyStartOneOf1.md)
 - [ClusterDraftBodyStartOneOf2](docs/ClusterDraftBodyStartOneOf2.md)
 - [ClusterDraftSummary](docs/ClusterDraftSummary.md)
 - [ClusterDraftSummaryEstimate](docs/ClusterDraftSummaryEstimate.md)
 - [ClusterFiles](docs/ClusterFiles.md)
 - [ClusterFilesRepository](docs/ClusterFilesRepository.md)
 - [ClusterFilesWriteBody](docs/ClusterFilesWriteBody.md)
 - [ClusterFilesWritten](docs/ClusterFilesWritten.md)
 - [ClusterFlow](docs/ClusterFlow.md)
 - [ClusterFlowCycleTimeMs](docs/ClusterFlowCycleTimeMs.md)
 - [ClusterGrowthCampaigns](docs/ClusterGrowthCampaigns.md)
 - [ClusterGrowthCampaignsCampaignsInner](docs/ClusterGrowthCampaignsCampaignsInner.md)
 - [ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner](docs/ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner.md)
 - [ClusterGrowthCampaignsCampaignsInnerEmailVariantsInnerFirstEmail](docs/ClusterGrowthCampaignsCampaignsInnerEmailVariantsInnerFirstEmail.md)
 - [ClusterGrowthCampaignsCampaignsInnerFirstEmail](docs/ClusterGrowthCampaignsCampaignsInnerFirstEmail.md)
 - [ClusterGrowthCampaignsCampaignsInnerReach](docs/ClusterGrowthCampaignsCampaignsInnerReach.md)
 - [ClusterGrowthCampaignsCampaignsInnerReachSample](docs/ClusterGrowthCampaignsCampaignsInnerReachSample.md)
 - [ClusterGrowthCampaignsCampaignsInnerReachSampleCompany](docs/ClusterGrowthCampaignsCampaignsInnerReachSampleCompany.md)
 - [ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner](docs/ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner.md)
 - [ClusterGrowthCampaignsCampaignsInnerReachSamplePerson](docs/ClusterGrowthCampaignsCampaignsInnerReachSamplePerson.md)
 - [ClusterGrowthCampaignsCampaignsInnerSendingSchedule](docs/ClusterGrowthCampaignsCampaignsInnerSendingSchedule.md)
 - [ClusterGrowthCampaignsCampaignsInnerSendingScheduleCountryOverridesValue](docs/ClusterGrowthCampaignsCampaignsInnerSendingScheduleCountryOverridesValue.md)
 - [ClusterGrowthCampaignsCampaignsInnerSequence](docs/ClusterGrowthCampaignsCampaignsInnerSequence.md)
 - [ClusterGrowthCampaignsCampaignsInnerWhyNow](docs/ClusterGrowthCampaignsCampaignsInnerWhyNow.md)
 - [ClusterGrowthInbox](docs/ClusterGrowthInbox.md)
 - [ClusterGrowthInboxItemsInner](docs/ClusterGrowthInboxItemsInner.md)
 - [ClusterGrowthLeads](docs/ClusterGrowthLeads.md)
 - [ClusterGrowthLeadsItemsInner](docs/ClusterGrowthLeadsItemsInner.md)
 - [ClusterGrowthLeadsItemsInnerCompany](docs/ClusterGrowthLeadsItemsInnerCompany.md)
 - [ClusterGrowthLeadsItemsInnerPerson](docs/ClusterGrowthLeadsItemsInnerPerson.md)
 - [ClusterGrowthLeadsItemsInnerProvenance](docs/ClusterGrowthLeadsItemsInnerProvenance.md)
 - [ClusterGrowthLeadsItemsInnerProvenanceCompanyValue](docs/ClusterGrowthLeadsItemsInnerProvenanceCompanyValue.md)
 - [ClusterGrowthSent](docs/ClusterGrowthSent.md)
 - [ClusterGrowthSentItemsInner](docs/ClusterGrowthSentItemsInner.md)
 - [ClusterInsightsReport](docs/ClusterInsightsReport.md)
 - [ClusterInsightsReportClustersInner](docs/ClusterInsightsReportClustersInner.md)
 - [ClusterInsightsReportDelivery](docs/ClusterInsightsReportDelivery.md)
 - [ClusterInsightsReportDeliveryBefore](docs/ClusterInsightsReportDeliveryBefore.md)
 - [ClusterInsightsReportDeliveryNow](docs/ClusterInsightsReportDeliveryNow.md)
 - [ClusterInsightsReportDeliverySizesInner](docs/ClusterInsightsReportDeliverySizesInner.md)
 - [ClusterInsightsReportDeliveryTime](docs/ClusterInsightsReportDeliveryTime.md)
 - [ClusterInsightsReportDeliveryTimeStagesInner](docs/ClusterInsightsReportDeliveryTimeStagesInner.md)
 - [ClusterInsightsReportDeliveryWeeksInner](docs/ClusterInsightsReportDeliveryWeeksInner.md)
 - [ClusterInsightsReportFlow](docs/ClusterInsightsReportFlow.md)
 - [ClusterInsightsReportProject](docs/ClusterInsightsReportProject.md)
 - [ClusterInsightsReportProjectsInner](docs/ClusterInsightsReportProjectsInner.md)
 - [ClusterInsightsReportScoreDaysInner](docs/ClusterInsightsReportScoreDaysInner.md)
 - [ClusterInsightsReportStorage](docs/ClusterInsightsReportStorage.md)
 - [ClusterInsightsReportStorageByProjectInner](docs/ClusterInsightsReportStorageByProjectInner.md)
 - [ClusterListResponseInner](docs/ClusterListResponseInner.md)
 - [ClusterPatchBody](docs/ClusterPatchBody.md)
 - [ClusterRefusal](docs/ClusterRefusal.md)
 - [ClusterRenamed](docs/ClusterRenamed.md)
 - [ClusterScoreDays](docs/ClusterScoreDays.md)
 - [ClusterScoreDaysDaysInner](docs/ClusterScoreDaysDaysInner.md)
 - [ClusterScoreList](docs/ClusterScoreList.md)
 - [ClusterScoreListScoresInner](docs/ClusterScoreListScoresInner.md)
 - [ClusterStageItems](docs/ClusterStageItems.md)
 - [ClusterStageItemsItemsInner](docs/ClusterStageItemsItemsInner.md)
 - [ClusterStageItemsItemsInnerOneOf](docs/ClusterStageItemsItemsInnerOneOf.md)
 - [ClusterStageItemsItemsInnerOneOf1](docs/ClusterStageItemsItemsInnerOneOf1.md)
 - [ClusterStageItemsItemsInnerOneOf1Draft](docs/ClusterStageItemsItemsInnerOneOf1Draft.md)
 - [ClusterStageItemsItemsInnerOneOf1Next](docs/ClusterStageItemsItemsInnerOneOf1Next.md)
 - [ClusterStageItemsItemsInnerOneOf2](docs/ClusterStageItemsItemsInnerOneOf2.md)
 - [ClusterStageItemsItemsInnerOneOf3](docs/ClusterStageItemsItemsInnerOneOf3.md)
 - [ClusterTemplateListResponseInner](docs/ClusterTemplateListResponseInner.md)
 - [ClusterTriggerListResponseInner](docs/ClusterTriggerListResponseInner.md)
 - [ClusterWork](docs/ClusterWork.md)
 - [ClusterWorkStagesInner](docs/ClusterWorkStagesInner.md)
 - [ClusterWorkWeek](docs/ClusterWorkWeek.md)
 - [CoderAccount](docs/CoderAccount.md)
 - [CoderAccountFunding](docs/CoderAccountFunding.md)
 - [CoderAccountFundingFundingValue](docs/CoderAccountFundingFundingValue.md)
 - [CoderAccountFundingFundingValueAnyOf](docs/CoderAccountFundingFundingValueAnyOf.md)
 - [CoderAccountModelCatalog](docs/CoderAccountModelCatalog.md)
 - [CoderAccountModelCatalogModelsInner](docs/CoderAccountModelCatalogModelsInner.md)
 - [CoderAccountProbe](docs/CoderAccountProbe.md)
 - [CoderAccountUsage](docs/CoderAccountUsage.md)
 - [CoderAccountUsageCredits](docs/CoderAccountUsageCredits.md)
 - [CoderAccountUsageError](docs/CoderAccountUsageError.md)
 - [CoderAccountUsageWindowsInner](docs/CoderAccountUsageWindowsInner.md)
 - [CoderConnect](docs/CoderConnect.md)
 - [CoderConnectResult](docs/CoderConnectResult.md)
 - [CommitEdits](docs/CommitEdits.md)
 - [CommitEditsFilesInner](docs/CommitEditsFilesInner.md)
 - [CommitEditsResult](docs/CommitEditsResult.md)
 - [CompareGrowthProviders](docs/CompareGrowthProviders.md)
 - [CompleteCoderConnect](docs/CompleteCoderConnect.md)
 - [ConnectCard](docs/ConnectCard.md)
 - [ConnectCardOneOf](docs/ConnectCardOneOf.md)
 - [ConnectCardOneOf1](docs/ConnectCardOneOf1.md)
 - [ConnectCardOneOf2](docs/ConnectCardOneOf2.md)
 - [ConnectCardState](docs/ConnectCardState.md)
 - [ConnectFromChat](docs/ConnectFromChat.md)
 - [ConnectGrowthMailbox](docs/ConnectGrowthMailbox.md)
 - [ConnectMcpServer](docs/ConnectMcpServer.md)
 - [ConnectRemoteDevice](docs/ConnectRemoteDevice.md)
 - [ConnectRemoteDeviceOneOf](docs/ConnectRemoteDeviceOneOf.md)
 - [ConnectRemoteDeviceOneOf1](docs/ConnectRemoteDeviceOneOf1.md)
 - [ConnectRemoteDeviceOneOf2](docs/ConnectRemoteDeviceOneOf2.md)
 - [ConnectRemoteDeviceOneOf3](docs/ConnectRemoteDeviceOneOf3.md)
 - [ConversationAgain](docs/ConversationAgain.md)
 - [ConversationApproval](docs/ConversationApproval.md)
 - [ConversationApprovalAlways](docs/ConversationApprovalAlways.md)
 - [ConversationApprovalCurrentFrame](docs/ConversationApprovalCurrentFrame.md)
 - [ConversationApprovalResult](docs/ConversationApprovalResult.md)
 - [ConversationApprovalResultCursor](docs/ConversationApprovalResultCursor.md)
 - [ConversationChatCreate](docs/ConversationChatCreate.md)
 - [ConversationChatCreated](docs/ConversationChatCreated.md)
 - [ConversationChats](docs/ConversationChats.md)
 - [ConversationChatsChatsInner](docs/ConversationChatsChatsInner.md)
 - [ConversationConnect](docs/ConversationConnect.md)
 - [ConversationConnection](docs/ConversationConnection.md)
 - [ConversationDeviceRun](docs/ConversationDeviceRun.md)
 - [ConversationDeviceTake](docs/ConversationDeviceTake.md)
 - [ConversationDeviceTakeResult](docs/ConversationDeviceTakeResult.md)
 - [ConversationMessages](docs/ConversationMessages.md)
 - [ConversationMessagesMessagesInner](docs/ConversationMessagesMessagesInner.md)
 - [ConversationMessagesMessagesInnerConnectorSetupsInner](docs/ConversationMessagesMessagesInnerConnectorSetupsInner.md)
 - [ConversationMessagesMessagesInnerFailed](docs/ConversationMessagesMessagesInnerFailed.md)
 - [ConversationMessagesMessagesInnerGuest](docs/ConversationMessagesMessagesInnerGuest.md)
 - [ConversationMessagesMessagesInnerPresentation](docs/ConversationMessagesMessagesInnerPresentation.md)
 - [ConversationMessagesMessagesInnerToolCallsInner](docs/ConversationMessagesMessagesInnerToolCallsInner.md)
 - [ConversationModel](docs/ConversationModel.md)
 - [ConversationPrivateInput](docs/ConversationPrivateInput.md)
 - [ConversationPrivateInputResult](docs/ConversationPrivateInputResult.md)
 - [ConversationReceipt](docs/ConversationReceipt.md)
 - [ConversationSend](docs/ConversationSend.md)
 - [ConversationSendAttachmentsInner](docs/ConversationSendAttachmentsInner.md)
 - [ConversationSendContext](docs/ConversationSendContext.md)
 - [ConversationStop](docs/ConversationStop.md)
 - [ConversationStopResponse](docs/ConversationStopResponse.md)
 - [ConversationVoice](docs/ConversationVoice.md)
 - [ConversationVoiceQuestion](docs/ConversationVoiceQuestion.md)
 - [ConversationVoiceVideo](docs/ConversationVoiceVideo.md)
 - [ConversationWaiting](docs/ConversationWaiting.md)
 - [ConversationWaitingRequestsInner](docs/ConversationWaitingRequestsInner.md)
 - [ConversationXray](docs/ConversationXray.md)
 - [ConversationXrayBlocksInner](docs/ConversationXrayBlocksInner.md)
 - [ConversationXrayBlocksInnerCost](docs/ConversationXrayBlocksInnerCost.md)
 - [ConversationXrayBlocksInnerRun](docs/ConversationXrayBlocksInnerRun.md)
 - [ConversationXrayBlocksInnerStepsInner](docs/ConversationXrayBlocksInnerStepsInner.md)
 - [ConversationXrayBlocksInnerStepsInnerDetails](docs/ConversationXrayBlocksInnerStepsInnerDetails.md)
 - [ConversationXrayBlocksInnerWho](docs/ConversationXrayBlocksInnerWho.md)
 - [CoreSettingsRow](docs/CoreSettingsRow.md)
 - [CoreSettingsRowFunding](docs/CoreSettingsRowFunding.md)
 - [CreateAgent](docs/CreateAgent.md)
 - [CreateAgent400Response](docs/CreateAgent400Response.md)
 - [CreateBillable](docs/CreateBillable.md)
 - [CreateBillableOneOf](docs/CreateBillableOneOf.md)
 - [CreateBillableOneOf1](docs/CreateBillableOneOf1.md)
 - [CreateBillableOneOf2](docs/CreateBillableOneOf2.md)
 - [CreateCanvasComments](docs/CreateCanvasComments.md)
 - [CreateCanvasCommentsCommentsInner](docs/CreateCanvasCommentsCommentsInner.md)
 - [CreateChatLink](docs/CreateChatLink.md)
 - [CreateClientAccount](docs/CreateClientAccount.md)
 - [CreateClientRequest](docs/CreateClientRequest.md)
 - [CreateCoderAccount](docs/CreateCoderAccount.md)
 - [CreateContact](docs/CreateContact.md)
 - [CreateCustomSkill](docs/CreateCustomSkill.md)
 - [CreateCycle](docs/CreateCycle.md)
 - [CreateCycleTask](docs/CreateCycleTask.md)
 - [CreateCycleTaskConfig](docs/CreateCycleTaskConfig.md)
 - [CreateCycleTaskConfigFunding](docs/CreateCycleTaskConfigFunding.md)
 - [CreateDeal](docs/CreateDeal.md)
 - [CreateDeliverablePackage](docs/CreateDeliverablePackage.md)
 - [CreateDeliverablePackagePresentationSlidesInner](docs/CreateDeliverablePackagePresentationSlidesInner.md)
 - [CreateDesign](docs/CreateDesign.md)
 - [CreateDesignComment](docs/CreateDesignComment.md)
 - [CreateDesignSourcesInner](docs/CreateDesignSourcesInner.md)
 - [CreateDesignSourcesInnerOneOf](docs/CreateDesignSourcesInnerOneOf.md)
 - [CreateDesignSourcesInnerOneOf1](docs/CreateDesignSourcesInnerOneOf1.md)
 - [CreateEnvironment](docs/CreateEnvironment.md)
 - [CreateEnvironmentConfig](docs/CreateEnvironmentConfig.md)
 - [CreateEnvironmentConfigFilesInner](docs/CreateEnvironmentConfigFilesInner.md)
 - [CreateGrowthPlay](docs/CreateGrowthPlay.md)
 - [CreateGrowthPlayFirstEmail](docs/CreateGrowthPlayFirstEmail.md)
 - [CreateGrowthPlayWho](docs/CreateGrowthPlayWho.md)
 - [CreateGrowthPlayWhoLocalSearch](docs/CreateGrowthPlayWhoLocalSearch.md)
 - [CreateGrowthPlayWhyNow](docs/CreateGrowthPlayWhyNow.md)
 - [CreateGrowthProject](docs/CreateGrowthProject.md)
 - [CreateHlixCodeChatCompletion400Response](docs/CreateHlixCodeChatCompletion400Response.md)
 - [CreateHlixCodeChatCompletion403Response](docs/CreateHlixCodeChatCompletion403Response.md)
 - [CreateHlixCodeMessage400Response](docs/CreateHlixCodeMessage400Response.md)
 - [CreateHlixCodeMessage403Response](docs/CreateHlixCodeMessage403Response.md)
 - [CreateInitialProposalComment](docs/CreateInitialProposalComment.md)
 - [CreateInviteLink](docs/CreateInviteLink.md)
 - [CreateInvoiceDraft](docs/CreateInvoiceDraft.md)
 - [CreateInvoiceDraftTaxRatesBps](docs/CreateInvoiceDraftTaxRatesBps.md)
 - [CreateMcpServer](docs/CreateMcpServer.md)
 - [CreateMcpServerUrl](docs/CreateMcpServerUrl.md)
 - [CreateMemory](docs/CreateMemory.md)
 - [CreateNote](docs/CreateNote.md)
 - [CreatePartnerApp](docs/CreatePartnerApp.md)
 - [CreatePartnerWorkspace](docs/CreatePartnerWorkspace.md)
 - [CreatePlugin](docs/CreatePlugin.md)
 - [CreatePluginManifest](docs/CreatePluginManifest.md)
 - [CreatePluginManifestOneOf](docs/CreatePluginManifestOneOf.md)
 - [CreatePluginManifestOneOf1](docs/CreatePluginManifestOneOf1.md)
 - [CreatePluginManifestOneOf1Contributes](docs/CreatePluginManifestOneOf1Contributes.md)
 - [CreatePluginManifestOneOf1ContributesAgentAdaptersInner](docs/CreatePluginManifestOneOf1ContributesAgentAdaptersInner.md)
 - [CreatePluginManifestOneOf1ContributesAgentProfilesInner](docs/CreatePluginManifestOneOf1ContributesAgentProfilesInner.md)
 - [CreatePluginManifestOneOf1ContributesCommandsInner](docs/CreatePluginManifestOneOf1ContributesCommandsInner.md)
 - [CreatePluginManifestOneOf1ContributesThemesInner](docs/CreatePluginManifestOneOf1ContributesThemesInner.md)
 - [CreatePluginManifestOneOf1ContributesViewsInner](docs/CreatePluginManifestOneOf1ContributesViewsInner.md)
 - [CreatePluginManifestOneOf1Engines](docs/CreatePluginManifestOneOf1Engines.md)
 - [CreatePluginManifestOneOf1Entrypoints](docs/CreatePluginManifestOneOf1Entrypoints.md)
 - [CreatePluginManifestOneOf1FilesInner](docs/CreatePluginManifestOneOf1FilesInner.md)
 - [CreatePluginManifestOneOfInputsInner](docs/CreatePluginManifestOneOfInputsInner.md)
 - [CreatePluginManifestOneOfMcpServersInner](docs/CreatePluginManifestOneOfMcpServersInner.md)
 - [CreatePluginManifestOneOfSkillsInner](docs/CreatePluginManifestOneOfSkillsInner.md)
 - [CreatePluginManifestOneOfSkillsInnerFilesInner](docs/CreatePluginManifestOneOfSkillsInnerFilesInner.md)
 - [CreatePluginManifestOneOfSource](docs/CreatePluginManifestOneOfSource.md)
 - [CreatePortalProject](docs/CreatePortalProject.md)
 - [CreateProject](docs/CreateProject.md)
 - [CreateProjectReposInner](docs/CreateProjectReposInner.md)
 - [CreateProjectRuntime](docs/CreateProjectRuntime.md)
 - [CreateProjectRuntimeDeployment](docs/CreateProjectRuntimeDeployment.md)
 - [CreateProjectRuntimeDeploymentOneOf](docs/CreateProjectRuntimeDeploymentOneOf.md)
 - [CreateProjectRuntimeDeploymentOneOf1](docs/CreateProjectRuntimeDeploymentOneOf1.md)
 - [CreateProjectRuntimePreview](docs/CreateProjectRuntimePreview.md)
 - [CreateProjectRuntimeServicesInner](docs/CreateProjectRuntimeServicesInner.md)
 - [CreateProjectRuntimeToolchain](docs/CreateProjectRuntimeToolchain.md)
 - [CreateProjectRuntimeToolchainBun](docs/CreateProjectRuntimeToolchainBun.md)
 - [CreateProjectRuntimeToolchainValue](docs/CreateProjectRuntimeToolchainValue.md)
 - [CreateReviewComment](docs/CreateReviewComment.md)
 - [CreateReviewCommentVisualContext](docs/CreateReviewCommentVisualContext.md)
 - [CreateReviewCommentVisualContextViewport](docs/CreateReviewCommentVisualContextViewport.md)
 - [CreateSecretsConfig](docs/CreateSecretsConfig.md)
 - [CreateSecretsConfigOneOf](docs/CreateSecretsConfigOneOf.md)
 - [CreateSecretsConfigOneOf1](docs/CreateSecretsConfigOneOf1.md)
 - [CreateSecretsConfigOneOfConfig](docs/CreateSecretsConfigOneOfConfig.md)
 - [CreateTask](docs/CreateTask.md)
 - [CreateTaskTaskConfig](docs/CreateTaskTaskConfig.md)
 - [CreateTaskTaskConfigFunding](docs/CreateTaskTaskConfigFunding.md)
 - [CreateTimeEntry](docs/CreateTimeEntry.md)
 - [CreateTimeEntryExcludedRangesInner](docs/CreateTimeEntryExcludedRangesInner.md)
 - [CreateTimeRateCard](docs/CreateTimeRateCard.md)
 - [CrmActivity](docs/CrmActivity.md)
 - [CrmBoard](docs/CrmBoard.md)
 - [CrmBoardForecastInner](docs/CrmBoardForecastInner.md)
 - [CrmBoardFunnel](docs/CrmBoardFunnel.md)
 - [CrmBoardPipeline](docs/CrmBoardPipeline.md)
 - [CrmBoardStagesInner](docs/CrmBoardStagesInner.md)
 - [CrmBoardStagesInnerDealsInner](docs/CrmBoardStagesInnerDealsInner.md)
 - [CrmBoardStagesInnerDealsInnerClientAccount](docs/CrmBoardStagesInnerDealsInnerClientAccount.md)
 - [CrmBoardStagesInnerDealsInnerOwner](docs/CrmBoardStagesInnerDealsInnerOwner.md)
 - [CrmBoardStagesInnerDealsInnerPrimaryContact](docs/CrmBoardStagesInnerDealsInnerPrimaryContact.md)
 - [CrmBoardStagesInnerDealsInnerSourcePlay](docs/CrmBoardStagesInnerDealsInnerSourcePlay.md)
 - [CrmBoardStagesInnerDealsInnerSuggestion](docs/CrmBoardStagesInnerDealsInnerSuggestion.md)
 - [CrmClientRecord](docs/CrmClientRecord.md)
 - [CrmClientRecordAccount](docs/CrmClientRecordAccount.md)
 - [CrmClientRecordActivitiesInner](docs/CrmClientRecordActivitiesInner.md)
 - [CrmClientRecordContactsInner](docs/CrmClientRecordContactsInner.md)
 - [CrmClientRecordConversationInner](docs/CrmClientRecordConversationInner.md)
 - [CrmClientRecordConversationInnerCampaign](docs/CrmClientRecordConversationInnerCampaign.md)
 - [CrmClientRecordConversationInnerMessagesInner](docs/CrmClientRecordConversationInnerMessagesInner.md)
 - [CrmClientRecordDealsInner](docs/CrmClientRecordDealsInner.md)
 - [CrmClientRecordInvoices](docs/CrmClientRecordInvoices.md)
 - [CrmClientRecordProjectsInner](docs/CrmClientRecordProjectsInner.md)
 - [CrmClientRecordSuggestionsInner](docs/CrmClientRecordSuggestionsInner.md)
 - [CrmContact](docs/CrmContact.md)
 - [CrmDeal](docs/CrmDeal.md)
 - [CrmDealSuggestion](docs/CrmDealSuggestion.md)
 - [CrmPipeline](docs/CrmPipeline.md)
 - [CrmRegeneratedSuggestion](docs/CrmRegeneratedSuggestion.md)
 - [CustomDomain](docs/CustomDomain.md)
 - [CustomDomainStatus](docs/CustomDomainStatus.md)
 - [CustomDomainStatusRecordsInner](docs/CustomDomainStatusRecordsInner.md)
 - [CustomSkill](docs/CustomSkill.md)
 - [CustomerAccessRemoved](docs/CustomerAccessRemoved.md)
 - [CustomerAccessRemovedGrantsInner](docs/CustomerAccessRemovedGrantsInner.md)
 - [CustomerAccessRestored](docs/CustomerAccessRestored.md)
 - [CustomersReport](docs/CustomersReport.md)
 - [Cycle](docs/Cycle.md)
 - [CycleDetail](docs/CycleDetail.md)
 - [CycleDetailCost](docs/CycleDetailCost.md)
 - [CycleDetailCreatedByRun](docs/CycleDetailCreatedByRun.md)
 - [CycleDetailRunningMachinesInner](docs/CycleDetailRunningMachinesInner.md)
 - [CycleDetailTasksInner](docs/CycleDetailTasksInner.md)
 - [CycleDetailTasksInnerDeliveryEvidence](docs/CycleDetailTasksInnerDeliveryEvidence.md)
 - [CycleDetailTasksInnerRunning](docs/CycleDetailTasksInnerRunning.md)
 - [CycleE2eReport](docs/CycleE2eReport.md)
 - [CycleE2eReportJourneysInner](docs/CycleE2eReportJourneysInner.md)
 - [CycleExecutionStarted](docs/CycleExecutionStarted.md)
 - [CycleMessage](docs/CycleMessage.md)
 - [CycleMetrics](docs/CycleMetrics.md)
 - [CycleMetricsAgingWipInner](docs/CycleMetricsAgingWipInner.md)
 - [CycleMetricsAutomationQuality](docs/CycleMetricsAutomationQuality.md)
 - [CycleMetricsCycleTimeMs](docs/CycleMetricsCycleTimeMs.md)
 - [CycleMetricsPerCycleInner](docs/CycleMetricsPerCycleInner.md)
 - [CycleMetricsPerCycleInnerStageTimesInner](docs/CycleMetricsPerCycleInnerStageTimesInner.md)
 - [CycleMetricsPerStageMediansInner](docs/CycleMetricsPerStageMediansInner.md)
 - [CycleMetricsThroughput](docs/CycleMetricsThroughput.md)
 - [CycleMetricsWip](docs/CycleMetricsWip.md)
 - [CycleMetricsWipByStatusInner](docs/CycleMetricsWipByStatusInner.md)
 - [CycleReviewEvidence](docs/CycleReviewEvidence.md)
 - [CycleReviewEvidenceComparison](docs/CycleReviewEvidenceComparison.md)
 - [CycleReviewEvidenceEvaluator](docs/CycleReviewEvidenceEvaluator.md)
 - [CycleReviewEvidenceFilesInner](docs/CycleReviewEvidenceFilesInner.md)
 - [CycleReviewEvidenceReviewRequest](docs/CycleReviewEvidenceReviewRequest.md)
 - [CycleReviewEvidenceTestProof](docs/CycleReviewEvidenceTestProof.md)
 - [CycleReviewEvidenceTestProofChecksInner](docs/CycleReviewEvidenceTestProofChecksInner.md)
 - [CycleReviewEvidenceTestProofStepsInner](docs/CycleReviewEvidenceTestProofStepsInner.md)
 - [CycleRunActivity](docs/CycleRunActivity.md)
 - [CycleRunActivityEventsInner](docs/CycleRunActivityEventsInner.md)
 - [CycleRunPin](docs/CycleRunPin.md)
 - [CycleRunPinFunding](docs/CycleRunPinFunding.md)
 - [CycleRuns](docs/CycleRuns.md)
 - [CycleRunsRunsInner](docs/CycleRunsRunsInner.md)
 - [CycleSlotChange](docs/CycleSlotChange.md)
 - [CycleSlotChangeResult](docs/CycleSlotChangeResult.md)
 - [CycleStageHistoryInner](docs/CycleStageHistoryInner.md)
 - [CycleStageHistoryInnerActor](docs/CycleStageHistoryInnerActor.md)
 - [CycleStageHistoryInnerSources](docs/CycleStageHistoryInnerSources.md)
 - [CycleStopped](docs/CycleStopped.md)
 - [CycleSummary](docs/CycleSummary.md)
 - [CycleSummaryAssignedUser](docs/CycleSummaryAssignedUser.md)
 - [CycleSummaryCampaign](docs/CycleSummaryCampaign.md)
 - [CycleSummaryRunsInner](docs/CycleSummaryRunsInner.md)
 - [CycleTakeover](docs/CycleTakeover.md)
 - [CycleTurn](docs/CycleTurn.md)
 - [DealSuggestion](docs/DealSuggestion.md)
 - [DecideDeliverableApproval](docs/DecideDeliverableApproval.md)
 - [DeleteProtectedFiles](docs/DeleteProtectedFiles.md)
 - [DeleteTimeEntryResponse](docs/DeleteTimeEntryResponse.md)
 - [DeletedAck](docs/DeletedAck.md)
 - [DeliverCycle](docs/DeliverCycle.md)
 - [Deliverable](docs/Deliverable.md)
 - [DeliverableApproval](docs/DeliverableApproval.md)
 - [DeliverableDecision](docs/DeliverableDecision.md)
 - [DeliverableDecisionDeployment](docs/DeliverableDecisionDeployment.md)
 - [DeliverablePackageDraft](docs/DeliverablePackageDraft.md)
 - [DeliverablePackageView](docs/DeliverablePackageView.md)
 - [DeliverablePackageViewApproval](docs/DeliverablePackageViewApproval.md)
 - [DeliverablePackageViewDraft](docs/DeliverablePackageViewDraft.md)
 - [DeliverablePreparationView](docs/DeliverablePreparationView.md)
 - [DeliverablePreparationViewResult](docs/DeliverablePreparationViewResult.md)
 - [DeliverablePreparationViewResultCoverageInner](docs/DeliverablePreparationViewResultCoverageInner.md)
 - [DeliverablePreparationViewResultPresentationSlidesInner](docs/DeliverablePreparationViewResultPresentationSlidesInner.md)
 - [DeliverableSuggestionInput](docs/DeliverableSuggestionInput.md)
 - [DeliverableSuggestionsView](docs/DeliverableSuggestionsView.md)
 - [DeliverableSuggestionsViewSuggestionsInner](docs/DeliverableSuggestionsViewSuggestionsInner.md)
 - [DeliverableView](docs/DeliverableView.md)
 - [DeliverableViewProgress](docs/DeliverableViewProgress.md)
 - [DeliverableViewProgressEvidence](docs/DeliverableViewProgressEvidence.md)
 - [DeliveryMonthlyLimit](docs/DeliveryMonthlyLimit.md)
 - [DeployProduction](docs/DeployProduction.md)
 - [DeployProduction403Response](docs/DeployProduction403Response.md)
 - [Deployment](docs/Deployment.md)
 - [DeploymentAccepted](docs/DeploymentAccepted.md)
 - [DeploymentPages](docs/DeploymentPages.md)
 - [DeploymentPagesEdgesInner](docs/DeploymentPagesEdgesInner.md)
 - [DeploymentPagesPagesInner](docs/DeploymentPagesPagesInner.md)
 - [DeploymentRepoAmbiguous](docs/DeploymentRepoAmbiguous.md)
 - [DeploymentRepoAmbiguousReposInner](docs/DeploymentRepoAmbiguousReposInner.md)
 - [DeploymentTouched](docs/DeploymentTouched.md)
 - [Design](docs/Design.md)
 - [DesignComment](docs/DesignComment.md)
 - [DesignDecision](docs/DesignDecision.md)
 - [DesignDetail](docs/DesignDetail.md)
 - [DesignDetailCommentsInner](docs/DesignDetailCommentsInner.md)
 - [DesignDetailDesign](docs/DesignDetailDesign.md)
 - [DesignDetailRevision](docs/DesignDetailRevision.md)
 - [DesignDetailRevisionContext](docs/DesignDetailRevisionContext.md)
 - [DesignDetailRevisionEvidenceInner](docs/DesignDetailRevisionEvidenceInner.md)
 - [DesignDetailRevisionFlowsInner](docs/DesignDetailRevisionFlowsInner.md)
 - [DesignDetailRevisionFramesInner](docs/DesignDetailRevisionFramesInner.md)
 - [DesignDetailRevisionsInner](docs/DesignDetailRevisionsInner.md)
 - [Desktop](docs/Desktop.md)
 - [DesktopControl](docs/DesktopControl.md)
 - [DesktopControlResult](docs/DesktopControlResult.md)
 - [DesktopControlledBy](docs/DesktopControlledBy.md)
 - [Desktops](docs/Desktops.md)
 - [DesktopsDesktopsInner](docs/DesktopsDesktopsInner.md)
 - [DesktopsEnvironment](docs/DesktopsEnvironment.md)
 - [DirectCycle](docs/DirectCycle.md)
 - [DirectCycleConflict](docs/DirectCycleConflict.md)
 - [DirectorState](docs/DirectorState.md)
 - [DirectorStateClipsInner](docs/DirectorStateClipsInner.md)
 - [DirectoryDetail](docs/DirectoryDetail.md)
 - [DirectoryDetailPublisher](docs/DirectoryDetailPublisher.md)
 - [DirectoryDetailReleasesInner](docs/DirectoryDetailReleasesInner.md)
 - [DirectoryPage](docs/DirectoryPage.md)
 - [DirectoryPagePluginsInner](docs/DirectoryPagePluginsInner.md)
 - [DismissRoutineEntryResponse](docs/DismissRoutineEntryResponse.md)
 - [DismissSuggestionResponse](docs/DismissSuggestionResponse.md)
 - [EditBranch](docs/EditBranch.md)
 - [EnqueueLocalMirrorSteer](docs/EnqueueLocalMirrorSteer.md)
 - [EnterpriseAgreementTerms](docs/EnterpriseAgreementTerms.md)
 - [Environment](docs/Environment.md)
 - [ExportSecretFiles](docs/ExportSecretFiles.md)
 - [ExportSecrets](docs/ExportSecrets.md)
 - [ExternalPublishingRefusal](docs/ExternalPublishingRefusal.md)
 - [ExtractBrandKit](docs/ExtractBrandKit.md)
 - [FeedbackAccepted](docs/FeedbackAccepted.md)
 - [FeedbackInput](docs/FeedbackInput.md)
 - [FileContent](docs/FileContent.md)
 - [FileContentRef](docs/FileContentRef.md)
 - [Follow](docs/Follow.md)
 - [FollowTarget](docs/FollowTarget.md)
 - [FollowedTarget](docs/FollowedTarget.md)
 - [ForkAgent](docs/ForkAgent.md)
 - [GenerateAgentAvatar](docs/GenerateAgentAvatar.md)
 - [GenerateCustomSkill](docs/GenerateCustomSkill.md)
 - [GenerateImages](docs/GenerateImages.md)
 - [GenerateVideo](docs/GenerateVideo.md)
 - [GeneratedAgentAvatar](docs/GeneratedAgentAvatar.md)
 - [GeneratedSkillDraft](docs/GeneratedSkillDraft.md)
 - [GetBillingReport200Response](docs/GetBillingReport200Response.md)
 - [GetOverviewReport200Response](docs/GetOverviewReport200Response.md)
 - [GithubReachability](docs/GithubReachability.md)
 - [GrowthAutopilot](docs/GrowthAutopilot.md)
 - [GrowthBatchApproved](docs/GrowthBatchApproved.md)
 - [GrowthBatchApprovedBatch](docs/GrowthBatchApprovedBatch.md)
 - [GrowthBatchPage](docs/GrowthBatchPage.md)
 - [GrowthBrain](docs/GrowthBrain.md)
 - [GrowthBrainCompetitorsInner](docs/GrowthBrainCompetitorsInner.md)
 - [GrowthBrainLanguagesInner](docs/GrowthBrainLanguagesInner.md)
 - [GrowthBrainOffer](docs/GrowthBrainOffer.md)
 - [GrowthBrainRow](docs/GrowthBrainRow.md)
 - [GrowthBrainRowContent](docs/GrowthBrainRowContent.md)
 - [GrowthCampaignProgress](docs/GrowthCampaignProgress.md)
 - [GrowthCampaignProgressContacted](docs/GrowthCampaignProgressContacted.md)
 - [GrowthCampaignProgressEmails](docs/GrowthCampaignProgressEmails.md)
 - [GrowthCampaignProgressFound](docs/GrowthCampaignProgressFound.md)
 - [GrowthCampaignProgressNext](docs/GrowthCampaignProgressNext.md)
 - [GrowthCampaignProgressNextFollowUpsInner](docs/GrowthCampaignProgressNextFollowUpsInner.md)
 - [GrowthCampaignProgressTargetsInner](docs/GrowthCampaignProgressTargetsInner.md)
 - [GrowthCampaignProgressWhoReplies](docs/GrowthCampaignProgressWhoReplies.md)
 - [GrowthCampaignProgressWhoRepliesCountry](docs/GrowthCampaignProgressWhoRepliesCountry.md)
 - [GrowthCampaignProgressWhoRepliesCountryOther](docs/GrowthCampaignProgressWhoRepliesCountryOther.md)
 - [GrowthCampaignProgressWhoRepliesCountryRowsInner](docs/GrowthCampaignProgressWhoRepliesCountryRowsInner.md)
 - [GrowthChain](docs/GrowthChain.md)
 - [GrowthChainStats](docs/GrowthChainStats.md)
 - [GrowthChainStatsByProviderValue](docs/GrowthChainStatsByProviderValue.md)
 - [GrowthChainStatsChain](docs/GrowthChainStatsChain.md)
 - [GrowthChainUpdated](docs/GrowthChainUpdated.md)
 - [GrowthCitableProject](docs/GrowthCitableProject.md)
 - [GrowthClassification](docs/GrowthClassification.md)
 - [GrowthCompanyPage](docs/GrowthCompanyPage.md)
 - [GrowthCompanyPageItemsInner](docs/GrowthCompanyPageItemsInner.md)
 - [GrowthEmailInstructions](docs/GrowthEmailInstructions.md)
 - [GrowthEmailPreview](docs/GrowthEmailPreview.md)
 - [GrowthEmailPreviewItemsInner](docs/GrowthEmailPreviewItemsInner.md)
 - [GrowthEmailPreviewItemsInnerAfterInner](docs/GrowthEmailPreviewItemsInnerAfterInner.md)
 - [GrowthEmailRewrite](docs/GrowthEmailRewrite.md)
 - [GrowthEmailScreen](docs/GrowthEmailScreen.md)
 - [GrowthEmailScreenCampaignsInner](docs/GrowthEmailScreenCampaignsInner.md)
 - [GrowthEmailScreenLeadsInner](docs/GrowthEmailScreenLeadsInner.md)
 - [GrowthEmailScreenLeadsInnerEmailsInner](docs/GrowthEmailScreenLeadsInnerEmailsInner.md)
 - [GrowthEmailScreenLeadsInnerEmailsInnerFactsInner](docs/GrowthEmailScreenLeadsInnerEmailsInnerFactsInner.md)
 - [GrowthEmailScreenResultsInner](docs/GrowthEmailScreenResultsInner.md)
 - [GrowthEmailScreenWaiting](docs/GrowthEmailScreenWaiting.md)
 - [GrowthEnrich](docs/GrowthEnrich.md)
 - [GrowthEnrichOtherUnitPriceMicros](docs/GrowthEnrichOtherUnitPriceMicros.md)
 - [GrowthFoundCompanies](docs/GrowthFoundCompanies.md)
 - [GrowthFoundCompaniesFound](docs/GrowthFoundCompaniesFound.md)
 - [GrowthFoundCompaniesFoundCounts](docs/GrowthFoundCompaniesFoundCounts.md)
 - [GrowthFoundCompaniesFoundItemsInner](docs/GrowthFoundCompaniesFoundItemsInner.md)
 - [GrowthInboxPage](docs/GrowthInboxPage.md)
 - [GrowthInboxPageItemsInner](docs/GrowthInboxPageItemsInner.md)
 - [GrowthIndexSearchPage](docs/GrowthIndexSearchPage.md)
 - [GrowthIndexSearchPageItemsInner](docs/GrowthIndexSearchPageItemsInner.md)
 - [GrowthIndexSearchPageItemsInnerPeopleInner](docs/GrowthIndexSearchPageItemsInnerPeopleInner.md)
 - [GrowthIndexStats](docs/GrowthIndexStats.md)
 - [GrowthLeadExportFilters](docs/GrowthLeadExportFilters.md)
 - [GrowthLeadExportPreview](docs/GrowthLeadExportPreview.md)
 - [GrowthLeadExportResult](docs/GrowthLeadExportResult.md)
 - [GrowthLeadExportResultFilters](docs/GrowthLeadExportResultFilters.md)
 - [GrowthLeadListResult](docs/GrowthLeadListResult.md)
 - [GrowthLeadListResultSkipped](docs/GrowthLeadListResultSkipped.md)
 - [GrowthLeadPage](docs/GrowthLeadPage.md)
 - [GrowthLeadPageItemsInner](docs/GrowthLeadPageItemsInner.md)
 - [GrowthLeadPageMailboxes](docs/GrowthLeadPageMailboxes.md)
 - [GrowthLeadRefusal](docs/GrowthLeadRefusal.md)
 - [GrowthLeadStatus](docs/GrowthLeadStatus.md)
 - [GrowthMailbox](docs/GrowthMailbox.md)
 - [GrowthMailboxConnect](docs/GrowthMailboxConnect.md)
 - [GrowthMailboxDisconnected](docs/GrowthMailboxDisconnected.md)
 - [GrowthMailboxDns](docs/GrowthMailboxDns.md)
 - [GrowthMailboxDnsDkim](docs/GrowthMailboxDnsDkim.md)
 - [GrowthMailboxDnsDmarc](docs/GrowthMailboxDnsDmarc.md)
 - [GrowthMailboxDnsList](docs/GrowthMailboxDnsList.md)
 - [GrowthMailboxDnsListItemsInner](docs/GrowthMailboxDnsListItemsInner.md)
 - [GrowthMailboxDnsSpf](docs/GrowthMailboxDnsSpf.md)
 - [GrowthMailboxList](docs/GrowthMailboxList.md)
 - [GrowthMailboxListItemsInner](docs/GrowthMailboxListItemsInner.md)
 - [GrowthMessage](docs/GrowthMessage.md)
 - [GrowthMessageProblemsInner](docs/GrowthMessageProblemsInner.md)
 - [GrowthMessageResolved](docs/GrowthMessageResolved.md)
 - [GrowthOverview](docs/GrowthOverview.md)
 - [GrowthOverviewAutopilot](docs/GrowthOverviewAutopilot.md)
 - [GrowthOverviewAutopilotChangesInner](docs/GrowthOverviewAutopilotChangesInner.md)
 - [GrowthOverviewAutopilotChangesInnerEvidence](docs/GrowthOverviewAutopilotChangesInnerEvidence.md)
 - [GrowthOverviewBudget](docs/GrowthOverviewBudget.md)
 - [GrowthOverviewCampaignsInner](docs/GrowthOverviewCampaignsInner.md)
 - [GrowthOverviewDaysInner](docs/GrowthOverviewDaysInner.md)
 - [GrowthOverviewLastRepliesInner](docs/GrowthOverviewLastRepliesInner.md)
 - [GrowthOverviewPrevious](docs/GrowthOverviewPrevious.md)
 - [GrowthOverviewRange](docs/GrowthOverviewRange.md)
 - [GrowthOverviewRangeDays](docs/GrowthOverviewRangeDays.md)
 - [GrowthOverviewTotals](docs/GrowthOverviewTotals.md)
 - [GrowthOverviewWaiting](docs/GrowthOverviewWaiting.md)
 - [GrowthOverviewWaitingLeadBatch](docs/GrowthOverviewWaitingLeadBatch.md)
 - [GrowthPlay](docs/GrowthPlay.md)
 - [GrowthPlayConflict](docs/GrowthPlayConflict.md)
 - [GrowthPlaySpend](docs/GrowthPlaySpend.md)
 - [GrowthProjectBudget](docs/GrowthProjectBudget.md)
 - [GrowthProjectCreated](docs/GrowthProjectCreated.md)
 - [GrowthProjectCreatedProject](docs/GrowthProjectCreatedProject.md)
 - [GrowthProjectCreatedRun](docs/GrowthProjectCreatedRun.md)
 - [GrowthProjectCreatedRunInput](docs/GrowthProjectCreatedRunInput.md)
 - [GrowthProjectSendingSchedule](docs/GrowthProjectSendingSchedule.md)
 - [GrowthProjectSendingScheduleCampaignsInner](docs/GrowthProjectSendingScheduleCampaignsInner.md)
 - [GrowthProjectSendingScheduleCampaignsInnerEffective](docs/GrowthProjectSendingScheduleCampaignsInnerEffective.md)
 - [GrowthProjectSendingScheduleCampaignsInnerRowsInner](docs/GrowthProjectSendingScheduleCampaignsInnerRowsInner.md)
 - [GrowthProvider](docs/GrowthProvider.md)
 - [GrowthProviderComparison](docs/GrowthProviderComparison.md)
 - [GrowthProviderComparisonResultsInner](docs/GrowthProviderComparisonResultsInner.md)
 - [GrowthProviderEuHosted](docs/GrowthProviderEuHosted.md)
 - [GrowthProviderOrganization](docs/GrowthProviderOrganization.md)
 - [GrowthRefinedReply](docs/GrowthRefinedReply.md)
 - [GrowthReplySent](docs/GrowthReplySent.md)
 - [GrowthResearchResult](docs/GrowthResearchResult.md)
 - [GrowthRun](docs/GrowthRun.md)
 - [GrowthSegments](docs/GrowthSegments.md)
 - [GrowthSegmentsCountry](docs/GrowthSegmentsCountry.md)
 - [GrowthSegmentsCountryRowsInner](docs/GrowthSegmentsCountryRowsInner.md)
 - [GrowthSendkitReadiness](docs/GrowthSendkitReadiness.md)
 - [GrowthSendkitReadinessMailboxesInner](docs/GrowthSendkitReadinessMailboxesInner.md)
 - [GrowthSettingsState](docs/GrowthSettingsState.md)
 - [GrowthSettingsStateSettings](docs/GrowthSettingsStateSettings.md)
 - [GrowthSettingsStateSpend](docs/GrowthSettingsStateSpend.md)
 - [GrowthState](docs/GrowthState.md)
 - [GrowthStateBrain](docs/GrowthStateBrain.md)
 - [GrowthStateCampaignsInner](docs/GrowthStateCampaignsInner.md)
 - [GrowthStateLastRun](docs/GrowthStateLastRun.md)
 - [GrowthStateLeadList](docs/GrowthStateLeadList.md)
 - [GrowthStateReachValue](docs/GrowthStateReachValue.md)
 - [GrowthStateWritingValue](docs/GrowthStateWritingValue.md)
 - [GrowthSuppressionPage](docs/GrowthSuppressionPage.md)
 - [GrowthSuppressionPageItemsInner](docs/GrowthSuppressionPageItemsInner.md)
 - [GrowthSuppressionRemoved](docs/GrowthSuppressionRemoved.md)
 - [GrowthSuppressionsAdded](docs/GrowthSuppressionsAdded.md)
 - [GrowthThread](docs/GrowthThread.md)
 - [GrowthThreadDeal](docs/GrowthThreadDeal.md)
 - [GrowthThreadLead](docs/GrowthThreadLead.md)
 - [GrowthThreadLeadCompany](docs/GrowthThreadLeadCompany.md)
 - [GrowthThreadLeadPerson](docs/GrowthThreadLeadPerson.md)
 - [GrowthThreadMessagesInner](docs/GrowthThreadMessagesInner.md)
 - [GuestMessage](docs/GuestMessage.md)
 - [GuestMessageReceipt](docs/GuestMessageReceipt.md)
 - [HlixCodeModels](docs/HlixCodeModels.md)
 - [HlixCrawlStatus](docs/HlixCrawlStatus.md)
 - [HostingCatalog](docs/HostingCatalog.md)
 - [HostingCatalogRegionsInner](docs/HostingCatalogRegionsInner.md)
 - [ImportAgent](docs/ImportAgent.md)
 - [ImportMcp](docs/ImportMcp.md)
 - [ImportSecretFiles](docs/ImportSecretFiles.md)
 - [ImportSecretFilesFilesInner](docs/ImportSecretFilesFilesInner.md)
 - [ImportSkill](docs/ImportSkill.md)
 - [ImportedAgent](docs/ImportedAgent.md)
 - [ImportedAgentAgent](docs/ImportedAgentAgent.md)
 - [ImportedMcp](docs/ImportedMcp.md)
 - [ImportedMcpMcpServer](docs/ImportedMcpMcpServer.md)
 - [ImportedSkill](docs/ImportedSkill.md)
 - [ImportedSkillSkill](docs/ImportedSkillSkill.md)
 - [IngestSpans](docs/IngestSpans.md)
 - [IngestSpansResponse](docs/IngestSpansResponse.md)
 - [IngestSpansSpansInner](docs/IngestSpansSpansInner.md)
 - [InitialProposal](docs/InitialProposal.md)
 - [InitialProposalApprove](docs/InitialProposalApprove.md)
 - [InitialProposalClientDecision](docs/InitialProposalClientDecision.md)
 - [InitialProposalComment](docs/InitialProposalComment.md)
 - [InitialProposalCommentsResponse](docs/InitialProposalCommentsResponse.md)
 - [InitialProposalCommentsResponseItemsInner](docs/InitialProposalCommentsResponseItemsInner.md)
 - [InitialProposalCommentsResponseNextCursor](docs/InitialProposalCommentsResponseNextCursor.md)
 - [InitialProposalDetailResponse](docs/InitialProposalDetailResponse.md)
 - [InitialProposalDetailResponseEstimate](docs/InitialProposalDetailResponseEstimate.md)
 - [InitialProposalDetailResponseEstimateTasksValue](docs/InitialProposalDetailResponseEstimateTasksValue.md)
 - [InitialProposalDetailResponseProposal](docs/InitialProposalDetailResponseProposal.md)
 - [InitialProposalDetailResponseRevision](docs/InitialProposalDetailResponseRevision.md)
 - [InitialProposalDetailResponseRevisionAgencyReviewDecision](docs/InitialProposalDetailResponseRevisionAgencyReviewDecision.md)
 - [InitialProposalDetailResponseRevisionContent](docs/InitialProposalDetailResponseRevisionContent.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInner](docs/InitialProposalDetailResponseRevisionContentBlocksInner.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInnerOneOf](docs/InitialProposalDetailResponseRevisionContentBlocksInnerOneOf.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInnerOneOf1](docs/InitialProposalDetailResponseRevisionContentBlocksInnerOneOf1.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2](docs/InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2EdgesInner](docs/InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2EdgesInner.md)
 - [InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2NodesInner](docs/InitialProposalDetailResponseRevisionContentBlocksInnerOneOf2NodesInner.md)
 - [InitialProposalDetailResponseRevisionContentBrand](docs/InitialProposalDetailResponseRevisionContentBrand.md)
 - [InitialProposalDetailResponseRevisionContentBrandKit](docs/InitialProposalDetailResponseRevisionContentBrandKit.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitClientReports](docs/InitialProposalDetailResponseRevisionContentBrandKitClientReports.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitClientReportsReports](docs/InitialProposalDetailResponseRevisionContentBrandKitClientReportsReports.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitColors](docs/InitialProposalDetailResponseRevisionContentBrandKitColors.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitDark](docs/InitialProposalDetailResponseRevisionContentBrandKitDark.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitDarkColors](docs/InitialProposalDetailResponseRevisionContentBrandKitDarkColors.md)
 - [InitialProposalDetailResponseRevisionContentBrandKitTypography](docs/InitialProposalDetailResponseRevisionContentBrandKitTypography.md)
 - [InitialProposalDetailResponseRevisionContentCyclesInner](docs/InitialProposalDetailResponseRevisionContentCyclesInner.md)
 - [InitialProposalDetailResponseRevisionContentCyclesInnerTasksInner](docs/InitialProposalDetailResponseRevisionContentCyclesInnerTasksInner.md)
 - [InitialProposalHistoryResponse](docs/InitialProposalHistoryResponse.md)
 - [InitialProposalHistoryResponseItemsInner](docs/InitialProposalHistoryResponseItemsInner.md)
 - [InitialProposalManualRevision](docs/InitialProposalManualRevision.md)
 - [InitialProposalPublish](docs/InitialProposalPublish.md)
 - [InitialProposalResolveComment](docs/InitialProposalResolveComment.md)
 - [InitialProposalRevision](docs/InitialProposalRevision.md)
 - [InitialProposalRevisionTarget](docs/InitialProposalRevisionTarget.md)
 - [InvalidRequest](docs/InvalidRequest.md)
 - [InviteLink](docs/InviteLink.md)
 - [InviteLinkCreated](docs/InviteLinkCreated.md)
 - [InviteLinkCreatedLink](docs/InviteLinkCreatedLink.md)
 - [InviteLinkPreview](docs/InviteLinkPreview.md)
 - [InviteLinkPreviewBrand](docs/InviteLinkPreviewBrand.md)
 - [InviteWorkspacePortal](docs/InviteWorkspacePortal.md)
 - [InviteWorkspacePortalProjectGrantsInner](docs/InviteWorkspacePortalProjectGrantsInner.md)
 - [InvoiceLockPreviewResponse](docs/InvoiceLockPreviewResponse.md)
 - [InvoiceLockResponse](docs/InvoiceLockResponse.md)
 - [InvoiceLockResponseEvaluation](docs/InvoiceLockResponseEvaluation.md)
 - [InvoiceLockResponseEvaluationOneOf](docs/InvoiceLockResponseEvaluationOneOf.md)
 - [InvoiceLockResponseEvaluationOneOf1](docs/InvoiceLockResponseEvaluationOneOf1.md)
 - [JoinedWorkspace](docs/JoinedWorkspace.md)
 - [LeaveEditBranchResult](docs/LeaveEditBranchResult.md)
 - [LinearBindingInput](docs/LinearBindingInput.md)
 - [LinearBindingResponse](docs/LinearBindingResponse.md)
 - [LinearBindingResponseBinding](docs/LinearBindingResponseBinding.md)
 - [LinearBindingsResponse](docs/LinearBindingsResponse.md)
 - [LinearBindingsResponseBindingsInner](docs/LinearBindingsResponseBindingsInner.md)
 - [LinearCatalogResponse](docs/LinearCatalogResponse.md)
 - [LinearCatalogResponseTeamsInner](docs/LinearCatalogResponseTeamsInner.md)
 - [LinearDeleteResponse](docs/LinearDeleteResponse.md)
 - [LinearIssueResponse](docs/LinearIssueResponse.md)
 - [LinearIssueResponseContext](docs/LinearIssueResponseContext.md)
 - [LinearIssueResponseContextAttachmentsInner](docs/LinearIssueResponseContextAttachmentsInner.md)
 - [LinearIssueResponseContextChildrenInner](docs/LinearIssueResponseContextChildrenInner.md)
 - [LinearIssueResponseContextCommentsInner](docs/LinearIssueResponseContextCommentsInner.md)
 - [LinearIssueResponseContextParent](docs/LinearIssueResponseContextParent.md)
 - [LinearIssueResponseContextProject](docs/LinearIssueResponseContextProject.md)
 - [LinearIssueResponseContextState](docs/LinearIssueResponseContextState.md)
 - [LinearIssueResponseIssue](docs/LinearIssueResponseIssue.md)
 - [LinearIssuesResponse](docs/LinearIssuesResponse.md)
 - [LinearStartResponse](docs/LinearStartResponse.md)
 - [LinearSyncResponse](docs/LinearSyncResponse.md)
 - [ListIdlePeriodsResponse](docs/ListIdlePeriodsResponse.md)
 - [ListIdlePeriodsResponseIdlePeriodsInner](docs/ListIdlePeriodsResponseIdlePeriodsInner.md)
 - [ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner](docs/ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner.md)
 - [ListPlugins400Response](docs/ListPlugins400Response.md)
 - [ListProjectReports200Response](docs/ListProjectReports200Response.md)
 - [ListingPage](docs/ListingPage.md)
 - [LocalActivity](docs/LocalActivity.md)
 - [LocalActivityRecorded](docs/LocalActivityRecorded.md)
 - [LocalActivitySwitch](docs/LocalActivitySwitch.md)
 - [LocalCycle](docs/LocalCycle.md)
 - [LocalCycleCreated](docs/LocalCycleCreated.md)
 - [LocalCycleCredential](docs/LocalCycleCredential.md)
 - [LocalCycleStatus](docs/LocalCycleStatus.md)
 - [LocalMirrorDetailResponse](docs/LocalMirrorDetailResponse.md)
 - [LocalMirrorDetailResponseEntriesInner](docs/LocalMirrorDetailResponseEntriesInner.md)
 - [LocalMirrorDetailResponseMirror](docs/LocalMirrorDetailResponseMirror.md)
 - [LocalMirrorDetailResponseMirrorChecklistInner](docs/LocalMirrorDetailResponseMirrorChecklistInner.md)
 - [LocalMirrorDetailResponseSteersInner](docs/LocalMirrorDetailResponseSteersInner.md)
 - [LocalMirrorPendingSteersResponse](docs/LocalMirrorPendingSteersResponse.md)
 - [LocalMirrorSteerResponse](docs/LocalMirrorSteerResponse.md)
 - [LocalMirrorUpsertResponse](docs/LocalMirrorUpsertResponse.md)
 - [LocalMirrorUpsertResponseMirror](docs/LocalMirrorUpsertResponseMirror.md)
 - [LocalMirrorsListResponse](docs/LocalMirrorsListResponse.md)
 - [LockEntriesForInvoice](docs/LockEntriesForInvoice.md)
 - [ManagedMailboxConfiguration](docs/ManagedMailboxConfiguration.md)
 - [ManagedMailboxDraftSave](docs/ManagedMailboxDraftSave.md)
 - [ManagedMailboxDraftSaveDomainsInner](docs/ManagedMailboxDraftSaveDomainsInner.md)
 - [ManagedMailboxDraftSaveDomainsInnerMailboxesInner](docs/ManagedMailboxDraftSaveDomainsInnerMailboxesInner.md)
 - [ManagedMailboxDraftSaved](docs/ManagedMailboxDraftSaved.md)
 - [ManagedMailboxImportInput](docs/ManagedMailboxImportInput.md)
 - [ManagedMailboxMonthlyPrice](docs/ManagedMailboxMonthlyPrice.md)
 - [ManagedMailboxOrder](docs/ManagedMailboxOrder.md)
 - [ManagedMailboxOrderList](docs/ManagedMailboxOrderList.md)
 - [ManagedMailboxOrderListItemsInner](docs/ManagedMailboxOrderListItemsInner.md)
 - [ManagedMailboxOrderQuote](docs/ManagedMailboxOrderQuote.md)
 - [ManagedMailboxOrderQuoteDomainsInner](docs/ManagedMailboxOrderQuoteDomainsInner.md)
 - [ManagedMailboxOrderQuoteItemsInner](docs/ManagedMailboxOrderQuoteItemsInner.md)
 - [ManagedMailboxOrderRequest](docs/ManagedMailboxOrderRequest.md)
 - [ManagedMailboxOrderRequestContact](docs/ManagedMailboxOrderRequestContact.md)
 - [ManagedMailboxOrderRequestDraft](docs/ManagedMailboxOrderRequestDraft.md)
 - [ManagedMailboxOrderResourcesInner](docs/ManagedMailboxOrderResourcesInner.md)
 - [ManagedMailboxOverview](docs/ManagedMailboxOverview.md)
 - [ManagedMailboxOverviewDraft](docs/ManagedMailboxOverviewDraft.md)
 - [ManagedMailboxOverviewSent](docs/ManagedMailboxOverviewSent.md)
 - [ManagedMailboxQuote](docs/ManagedMailboxQuote.md)
 - [ManagedMailboxQuoteInput](docs/ManagedMailboxQuoteInput.md)
 - [ManagedMailboxQuoteInputDomainsInner](docs/ManagedMailboxQuoteInputDomainsInner.md)
 - [ManagedMailboxQuoteInputDomainsInnerMailboxesInner](docs/ManagedMailboxQuoteInputDomainsInnerMailboxesInner.md)
 - [ManagedMailboxResourceActionInput](docs/ManagedMailboxResourceActionInput.md)
 - [ManagedMailboxResourceList](docs/ManagedMailboxResourceList.md)
 - [ManifestV2](docs/ManifestV2.md)
 - [MarkDesignContext](docs/MarkDesignContext.md)
 - [MarkProjectsSeen](docs/MarkProjectsSeen.md)
 - [MatchAgents](docs/MatchAgents.md)
 - [McpConnect](docs/McpConnect.md)
 - [McpConnectServer](docs/McpConnectServer.md)
 - [McpConnectServerConnection](docs/McpConnectServerConnection.md)
 - [McpConnectServerToolsInner](docs/McpConnectServerToolsInner.md)
 - [McpServer](docs/McpServer.md)
 - [MediaSettings](docs/MediaSettings.md)
 - [MediaSettingsModels](docs/MediaSettingsModels.md)
 - [MediaSettingsRow](docs/MediaSettingsRow.md)
 - [MediaSettingsRowModels](docs/MediaSettingsRowModels.md)
 - [Memory](docs/Memory.md)
 - [MemoryEvidenceInner](docs/MemoryEvidenceInner.md)
 - [MentionInbox](docs/MentionInbox.md)
 - [MentionInboxItemsInner](docs/MentionInboxItemsInner.md)
 - [MentionInboxItemsInnerAuthor](docs/MentionInboxItemsInnerAuthor.md)
 - [MentionRead](docs/MentionRead.md)
 - [MentionReadAck](docs/MentionReadAck.md)
 - [MentionRoster](docs/MentionRoster.md)
 - [MentionRosterUsersInner](docs/MentionRosterUsersInner.md)
 - [MergeEditBranch](docs/MergeEditBranch.md)
 - [MergeEditBranchResult](docs/MergeEditBranchResult.md)
 - [MergeOutputRequest](docs/MergeOutputRequest.md)
 - [MergeProjectReview](docs/MergeProjectReview.md)
 - [MessageAck](docs/MessageAck.md)
 - [MobileAgentSession](docs/MobileAgentSession.md)
 - [MobileAgentSessionStart](docs/MobileAgentSessionStart.md)
 - [MobileBuild](docs/MobileBuild.md)
 - [MobileBuildStart](docs/MobileBuildStart.md)
 - [MobileBuildsView](docs/MobileBuildsView.md)
 - [MobileBuildsViewBuildsInner](docs/MobileBuildsViewBuildsInner.md)
 - [MobileProviderState](docs/MobileProviderState.md)
 - [MobileProviderTest](docs/MobileProviderTest.md)
 - [MobileSession](docs/MobileSession.md)
 - [MobileSessionStart](docs/MobileSessionStart.md)
 - [MobileStopped](docs/MobileStopped.md)
 - [MobileTargetsInput](docs/MobileTargetsInput.md)
 - [MobileTargetsInputTargetsInner](docs/MobileTargetsInputTargetsInner.md)
 - [MobileTargetsSaved](docs/MobileTargetsSaved.md)
 - [MobileTargetsView](docs/MobileTargetsView.md)
 - [ModelCatalog](docs/ModelCatalog.md)
 - [ModelCatalogModelsInner](docs/ModelCatalogModelsInner.md)
 - [ModelCatalogModelsInnerCapabilities](docs/ModelCatalogModelsInnerCapabilities.md)
 - [ModelCatalogModelsInnerCapabilitiesReasoning](docs/ModelCatalogModelsInnerCapabilitiesReasoning.md)
 - [ModelCatalogModelsInnerFit](docs/ModelCatalogModelsInnerFit.md)
 - [ModelCatalogModelsInnerFitAnyOf](docs/ModelCatalogModelsInnerFitAnyOf.md)
 - [ModelCatalogModelsInnerFitAnyOf1](docs/ModelCatalogModelsInnerFitAnyOf1.md)
 - [ModelCatalogModelsInnerMedia](docs/ModelCatalogModelsInnerMedia.md)
 - [ModelCatalogModelsInnerMediaLimits](docs/ModelCatalogModelsInnerMediaLimits.md)
 - [ModelCatalogModelsInnerMediaPrice](docs/ModelCatalogModelsInnerMediaPrice.md)
 - [ModelProviderConfig](docs/ModelProviderConfig.md)
 - [ModelProviderProbe](docs/ModelProviderProbe.md)
 - [ModelProviderRemoved](docs/ModelProviderRemoved.md)
 - [MonthlySpendLimits](docs/MonthlySpendLimits.md)
 - [MonthlySpendLimitsDelivery](docs/MonthlySpendLimitsDelivery.md)
 - [OfferSettings](docs/OfferSettings.md)
 - [OpenAiError](docs/OpenAiError.md)
 - [OpenAiErrorError](docs/OpenAiErrorError.md)
 - [OpenAutopilotPr](docs/OpenAutopilotPr.md)
 - [OpenBranchCycle](docs/OpenBranchCycle.md)
 - [OrgBillingState](docs/OrgBillingState.md)
 - [OrgBillingStateActiveMetersInner](docs/OrgBillingStateActiveMetersInner.md)
 - [OrgBillingStateActiveSubscriptionsInner](docs/OrgBillingStateActiveSubscriptionsInner.md)
 - [OrgBillingStateActiveSubscriptionsInnerProduct](docs/OrgBillingStateActiveSubscriptionsInnerProduct.md)
 - [OrgBillingStateCredit](docs/OrgBillingStateCredit.md)
 - [OrgBillingStateEntitlement](docs/OrgBillingStateEntitlement.md)
 - [OrgBillingStateEntitlementAnyOf](docs/OrgBillingStateEntitlementAnyOf.md)
 - [OrgBillingStateEntitlementAnyOf1](docs/OrgBillingStateEntitlementAnyOf1.md)
 - [OrgBillingStateEntitlementAnyOf1Balance](docs/OrgBillingStateEntitlementAnyOf1Balance.md)
 - [OrgBillingStateEntitlementAnyOf1BalancePromotionalCredit](docs/OrgBillingStateEntitlementAnyOf1BalancePromotionalCredit.md)
 - [OrgBillingStateEntitlementAnyOf1Plan](docs/OrgBillingStateEntitlementAnyOf1Plan.md)
 - [OrgBillingStateEntitlementAnyOf1PlanSlots](docs/OrgBillingStateEntitlementAnyOf1PlanSlots.md)
 - [OrgBillingStateEntitlementAnyOf2](docs/OrgBillingStateEntitlementAnyOf2.md)
 - [OrgBillingStateEntitlementAnyOf3](docs/OrgBillingStateEntitlementAnyOf3.md)
 - [OrgBillingStateOrdersInner](docs/OrgBillingStateOrdersInner.md)
 - [OrgBillingStatePlanStarts](docs/OrgBillingStatePlanStarts.md)
 - [OutputFile](docs/OutputFile.md)
 - [OutputGroupDetail](docs/OutputGroupDetail.md)
 - [OutputGroupDetailRoundsInner](docs/OutputGroupDetailRoundsInner.md)
 - [OutputGroupDetailRoundsInnerPartsInner](docs/OutputGroupDetailRoundsInnerPartsInner.md)
 - [OutputParts](docs/OutputParts.md)
 - [OutputRequestKey](docs/OutputRequestKey.md)
 - [OutputsPage](docs/OutputsPage.md)
 - [OutputsPageGroupsInner](docs/OutputsPageGroupsInner.md)
 - [OutputsPageRunningInner](docs/OutputsPageRunningInner.md)
 - [OwnCycleDelivery](docs/OwnCycleDelivery.md)
 - [OwnedListing](docs/OwnedListing.md)
 - [OwnedListingListing](docs/OwnedListingListing.md)
 - [OwnedOfferSettings](docs/OwnedOfferSettings.md)
 - [OwnedOfferSettingsSettings](docs/OwnedOfferSettingsSettings.md)
 - [OwnedSmartOfferRules](docs/OwnedSmartOfferRules.md)
 - [OwnedSmartOfferRulesRules](docs/OwnedSmartOfferRulesRules.md)
 - [PairedAlert](docs/PairedAlert.md)
 - [ParseDocument](docs/ParseDocument.md)
 - [ParseDocumentSource](docs/ParseDocumentSource.md)
 - [ParseDocumentSourceAnyOf](docs/ParseDocumentSourceAnyOf.md)
 - [ParseDocumentSourceAnyOf1](docs/ParseDocumentSourceAnyOf1.md)
 - [PartnerApp](docs/PartnerApp.md)
 - [PartnerAppApp](docs/PartnerAppApp.md)
 - [PartnerAppAppLiveApplication](docs/PartnerAppAppLiveApplication.md)
 - [PartnerAppAppModes](docs/PartnerAppAppModes.md)
 - [PartnerAppAppModesLive](docs/PartnerAppAppModesLive.md)
 - [PartnerAppDeleted](docs/PartnerAppDeleted.md)
 - [PartnerAppLimits](docs/PartnerAppLimits.md)
 - [PartnerAppList](docs/PartnerAppList.md)
 - [PartnerAppListAppsInner](docs/PartnerAppListAppsInner.md)
 - [PartnerAppOfferAccept](docs/PartnerAppOfferAccept.md)
 - [PartnerAppRequestInput](docs/PartnerAppRequestInput.md)
 - [PartnerAppRequestProgress](docs/PartnerAppRequestProgress.md)
 - [PartnerAppRequestProgressDelivery](docs/PartnerAppRequestProgressDelivery.md)
 - [PartnerAppRequestProgressDeliveryPartsInner](docs/PartnerAppRequestProgressDeliveryPartsInner.md)
 - [PartnerAppRequestProgressDeliveryPartsInnerOneOf](docs/PartnerAppRequestProgressDeliveryPartsInnerOneOf.md)
 - [PartnerAppRequestProgressDeliveryPartsInnerOneOf1](docs/PartnerAppRequestProgressDeliveryPartsInnerOneOf1.md)
 - [PartnerAppRequestProgressDeliveryPartsInnerOneOf1Value](docs/PartnerAppRequestProgressDeliveryPartsInnerOneOf1Value.md)
 - [PartnerAppRequestProgressDeliveryPartsInnerOneOf2](docs/PartnerAppRequestProgressDeliveryPartsInnerOneOf2.md)
 - [PartnerAppRequestProgressDeliveryPartsInnerOneOf3](docs/PartnerAppRequestProgressDeliveryPartsInnerOneOf3.md)
 - [PartnerAppRequestProgressOffer](docs/PartnerAppRequestProgressOffer.md)
 - [PartnerAppRequestSent](docs/PartnerAppRequestSent.md)
 - [PartnerAppRequestUpdate](docs/PartnerAppRequestUpdate.md)
 - [PartnerClientSecret](docs/PartnerClientSecret.md)
 - [PartnerConnectionList](docs/PartnerConnectionList.md)
 - [PartnerConnectionListConnectionsInner](docs/PartnerConnectionListConnectionsInner.md)
 - [PartnerConnectionListConnectionsInnerAgent](docs/PartnerConnectionListConnectionsInnerAgent.md)
 - [PartnerConnectionRemoved](docs/PartnerConnectionRemoved.md)
 - [PartnerCreatedApp](docs/PartnerCreatedApp.md)
 - [PartnerCreatedAppMode](docs/PartnerCreatedAppMode.md)
 - [PartnerCreatedAppSecrets](docs/PartnerCreatedAppSecrets.md)
 - [PartnerEventDetail](docs/PartnerEventDetail.md)
 - [PartnerEventDetailPayload](docs/PartnerEventDetailPayload.md)
 - [PartnerEventList](docs/PartnerEventList.md)
 - [PartnerEventListEventsInner](docs/PartnerEventListEventsInner.md)
 - [PartnerEventResend](docs/PartnerEventResend.md)
 - [PartnerEventResendEvent](docs/PartnerEventResendEvent.md)
 - [PartnerEventResendResult](docs/PartnerEventResendResult.md)
 - [PartnerEventSecret](docs/PartnerEventSecret.md)
 - [PartnerEventUrl](docs/PartnerEventUrl.md)
 - [PartnerLiveAccess](docs/PartnerLiveAccess.md)
 - [PartnerModeUpdated](docs/PartnerModeUpdated.md)
 - [PartnerOfferRefused](docs/PartnerOfferRefused.md)
 - [PartnerPortalConnections](docs/PartnerPortalConnections.md)
 - [PartnerPortalConnectionsConnectionsInner](docs/PartnerPortalConnectionsConnectionsInner.md)
 - [PartnerPortalConnectionsConnectionsInnerAgent](docs/PartnerPortalConnectionsConnectionsInnerAgent.md)
 - [PartnerRequestEnded](docs/PartnerRequestEnded.md)
 - [PartnerReturnUrls](docs/PartnerReturnUrls.md)
 - [PartnerSignupMark](docs/PartnerSignupMark.md)
 - [PartnerStats](docs/PartnerStats.md)
 - [PartnerStatsLimits](docs/PartnerStatsLimits.md)
 - [PartnerTestEvent](docs/PartnerTestEvent.md)
 - [PartnerWorkspace](docs/PartnerWorkspace.md)
 - [PartnerWorkspaceConnections](docs/PartnerWorkspaceConnections.md)
 - [PartnerWorkspaceConnectionsAppsInner](docs/PartnerWorkspaceConnectionsAppsInner.md)
 - [PartnerWorkspaceConnectionsAppsInnerConnectionsInner](docs/PartnerWorkspaceConnectionsAppsInnerConnectionsInner.md)
 - [PartnerWorkspaceConnectionsAppsInnerConnectionsInnerConnectedBy](docs/PartnerWorkspaceConnectionsAppsInnerConnectionsInnerConnectedBy.md)
 - [PartnerWorkspaceWorkspace](docs/PartnerWorkspaceWorkspace.md)
 - [PatchCoderAccount](docs/PatchCoderAccount.md)
 - [PatchProvider](docs/PatchProvider.md)
 - [PaymentLink](docs/PaymentLink.md)
 - [PaymentRefusal](docs/PaymentRefusal.md)
 - [PersonalTimeSettingsResponse](docs/PersonalTimeSettingsResponse.md)
 - [PersonalTimeSettingsResponseTracking](docs/PersonalTimeSettingsResponseTracking.md)
 - [PersonalTimeSettingsResponseTrackingBillableCap](docs/PersonalTimeSettingsResponseTrackingBillableCap.md)
 - [PersonalTimeSettingsResponseTrackingBillableCapByProjectValue](docs/PersonalTimeSettingsResponseTrackingBillableCapByProjectValue.md)
 - [PersonalTimeSettingsResponseTrackingTagsInner](docs/PersonalTimeSettingsResponseTrackingTagsInner.md)
 - [PersonalWorkspace](docs/PersonalWorkspace.md)
 - [PluginArchivePreviewResponse](docs/PluginArchivePreviewResponse.md)
 - [PluginCatalogDetailResponse](docs/PluginCatalogDetailResponse.md)
 - [PluginCatalogDetailResponseReadme](docs/PluginCatalogDetailResponseReadme.md)
 - [PluginCatalogDetailResponseReadmeAnyOf](docs/PluginCatalogDetailResponseReadmeAnyOf.md)
 - [PluginCatalogDetailResponseReadmeAnyOf1](docs/PluginCatalogDetailResponseReadmeAnyOf1.md)
 - [PluginCatalogDetailResponseServer](docs/PluginCatalogDetailResponseServer.md)
 - [PluginCatalogDetailResponseServerRecipesInner](docs/PluginCatalogDetailResponseServerRecipesInner.md)
 - [PluginCatalogResponse](docs/PluginCatalogResponse.md)
 - [PluginContextResponse](docs/PluginContextResponse.md)
 - [PluginContextResponseTasksInner](docs/PluginContextResponseTasksInner.md)
 - [PluginListResponse](docs/PluginListResponse.md)
 - [PluginListResponsePluginsInner](docs/PluginListResponsePluginsInner.md)
 - [PluginPreviewResponse](docs/PluginPreviewResponse.md)
 - [PluginRemoveResponse](docs/PluginRemoveResponse.md)
 - [PluginReportsResponse](docs/PluginReportsResponse.md)
 - [PluginReportsResponseReportsInner](docs/PluginReportsResponseReportsInner.md)
 - [PluginResponse](docs/PluginResponse.md)
 - [PluginShareResponse](docs/PluginShareResponse.md)
 - [PluginSharedResponse](docs/PluginSharedResponse.md)
 - [PluginSharedResponseSharedInner](docs/PluginSharedResponseSharedInner.md)
 - [PluginSubmission](docs/PluginSubmission.md)
 - [PortalAccepted](docs/PortalAccepted.md)
 - [PortalIdentity](docs/PortalIdentity.md)
 - [PortalIdentityBrand](docs/PortalIdentityBrand.md)
 - [PortalProjectGrant](docs/PortalProjectGrant.md)
 - [PortalProjectPermissions](docs/PortalProjectPermissions.md)
 - [PortalSessionRefusal](docs/PortalSessionRefusal.md)
 - [PosthogAuthorization](docs/PosthogAuthorization.md)
 - [PosthogAuthorize](docs/PosthogAuthorize.md)
 - [PosthogConfig](docs/PosthogConfig.md)
 - [PosthogConnected](docs/PosthogConnected.md)
 - [PosthogConnectedConnection](docs/PosthogConnectedConnection.md)
 - [PosthogDisconnected](docs/PosthogDisconnected.md)
 - [PosthogSelect](docs/PosthogSelect.md)
 - [PosthogSelected](docs/PosthogSelected.md)
 - [PosthogStatus](docs/PosthogStatus.md)
 - [PosthogStatusAuthorization](docs/PosthogStatusAuthorization.md)
 - [PosthogStatusBodyTemplate](docs/PosthogStatusBodyTemplate.md)
 - [PosthogStatusConnection](docs/PosthogStatusConnection.md)
 - [PosthogStatusDeliveriesInner](docs/PosthogStatusDeliveriesInner.md)
 - [PosthogStatusDeliveriesInnerWorkInner](docs/PosthogStatusDeliveriesInnerWorkInner.md)
 - [PosthogStatusDeliveriesInnerWorkInnerCycle](docs/PosthogStatusDeliveriesInnerWorkInnerCycle.md)
 - [PreparationRecordingUrl](docs/PreparationRecordingUrl.md)
 - [PreviewGrowthEmails](docs/PreviewGrowthEmails.md)
 - [PreviewInvoiceLock](docs/PreviewInvoiceLock.md)
 - [PreviewPages](docs/PreviewPages.md)
 - [PreviewPagesEdgesInner](docs/PreviewPagesEdgesInner.md)
 - [PreviewPagesPagesInner](docs/PreviewPagesPagesInner.md)
 - [PreviewPagesPagesInnerDraft](docs/PreviewPagesPagesInnerDraft.md)
 - [PreviewPlugin](docs/PreviewPlugin.md)
 - [PreviewSharing](docs/PreviewSharing.md)
 - [PreviewSharingSaved](docs/PreviewSharingSaved.md)
 - [PrivateChatModelResponse](docs/PrivateChatModelResponse.md)
 - [ProductivityReport](docs/ProductivityReport.md)
 - [ProductivityReportTasksPerDayInner](docs/ProductivityReportTasksPerDayInner.md)
 - [Project](docs/Project.md)
 - [ProjectAutopilotState](docs/ProjectAutopilotState.md)
 - [ProjectBoard](docs/ProjectBoard.md)
 - [ProjectBoardActivityInner](docs/ProjectBoardActivityInner.md)
 - [ProjectBoardActivityInnerDetail](docs/ProjectBoardActivityInnerDetail.md)
 - [ProjectBoardAgentsInner](docs/ProjectBoardAgentsInner.md)
 - [ProjectBoardCyclesInner](docs/ProjectBoardCyclesInner.md)
 - [ProjectBoardCyclesInnerActiveRun](docs/ProjectBoardCyclesInnerActiveRun.md)
 - [ProjectBoardCyclesInnerLiveRun](docs/ProjectBoardCyclesInnerLiveRun.md)
 - [ProjectBoardPreview](docs/ProjectBoardPreview.md)
 - [ProjectBoardProject](docs/ProjectBoardProject.md)
 - [ProjectBoardTasksInner](docs/ProjectBoardTasksInner.md)
 - [ProjectBranches](docs/ProjectBranches.md)
 - [ProjectBranchesBranchesInner](docs/ProjectBranchesBranchesInner.md)
 - [ProjectBudget](docs/ProjectBudget.md)
 - [ProjectBudgetCostInsight](docs/ProjectBudgetCostInsight.md)
 - [ProjectBudgetDefaults](docs/ProjectBudgetDefaults.md)
 - [ProjectBudgetEffective](docs/ProjectBudgetEffective.md)
 - [ProjectBudgetOverrides](docs/ProjectBudgetOverrides.md)
 - [ProjectCanvas](docs/ProjectCanvas.md)
 - [ProjectCanvasActivityInner](docs/ProjectCanvasActivityInner.md)
 - [ProjectCanvasPreview](docs/ProjectCanvasPreview.md)
 - [ProjectCanvasPreviewJourneysInner](docs/ProjectCanvasPreviewJourneysInner.md)
 - [ProjectCanvasPreviewThumbnail](docs/ProjectCanvasPreviewThumbnail.md)
 - [ProjectCanvasRepositoriesInner](docs/ProjectCanvasRepositoriesInner.md)
 - [ProjectCanvasSources](docs/ProjectCanvasSources.md)
 - [ProjectCanvasWorkspace](docs/ProjectCanvasWorkspace.md)
 - [ProjectCanvasWorkspaceServicesInner](docs/ProjectCanvasWorkspaceServicesInner.md)
 - [ProjectChanges](docs/ProjectChanges.md)
 - [ProjectChangesInFlightInner](docs/ProjectChangesInFlightInner.md)
 - [ProjectChangesInFlightInnerFilesInner](docs/ProjectChangesInFlightInnerFilesInner.md)
 - [ProjectChangesReposInner](docs/ProjectChangesReposInner.md)
 - [ProjectChangesReposInnerCommitsInner](docs/ProjectChangesReposInnerCommitsInner.md)
 - [ProjectChatDirectory](docs/ProjectChatDirectory.md)
 - [ProjectChatDirectoryAgentsInner](docs/ProjectChatDirectoryAgentsInner.md)
 - [ProjectChatDirectoryAgentsInnerScope](docs/ProjectChatDirectoryAgentsInnerScope.md)
 - [ProjectChatDirectoryAgentsInnerScopeOneOf](docs/ProjectChatDirectoryAgentsInnerScopeOneOf.md)
 - [ProjectChatDirectoryAgentsInnerScopeOneOf1](docs/ProjectChatDirectoryAgentsInnerScopeOneOf1.md)
 - [ProjectChatDirectoryAgentsInnerScopeOneOf2](docs/ProjectChatDirectoryAgentsInnerScopeOneOf2.md)
 - [ProjectChatDirectoryAgentsInnerScopeOneOf3](docs/ProjectChatDirectoryAgentsInnerScopeOneOf3.md)
 - [ProjectChatDirectoryProjectManager](docs/ProjectChatDirectoryProjectManager.md)
 - [ProjectChatDirectoryWorkGroupsInner](docs/ProjectChatDirectoryWorkGroupsInner.md)
 - [ProjectClusterChange](docs/ProjectClusterChange.md)
 - [ProjectClusterChangeBody](docs/ProjectClusterChangeBody.md)
 - [ProjectClusterChangeClustersInner](docs/ProjectClusterChangeClustersInner.md)
 - [ProjectClusterListResponseInner](docs/ProjectClusterListResponseInner.md)
 - [ProjectClusterReferences](docs/ProjectClusterReferences.md)
 - [ProjectClusterReferencesSharedInner](docs/ProjectClusterReferencesSharedInner.md)
 - [ProjectClusterReferencesSharedInnerNewer](docs/ProjectClusterReferencesSharedInnerNewer.md)
 - [ProjectClustersApply](docs/ProjectClustersApply.md)
 - [ProjectClustersApplyAttachmentsInner](docs/ProjectClustersApplyAttachmentsInner.md)
 - [ProjectClustersApplyBody](docs/ProjectClustersApplyBody.md)
 - [ProjectClustersApplyClustersInner](docs/ProjectClustersApplyClustersInner.md)
 - [ProjectClustersApplyDetachedInner](docs/ProjectClustersApplyDetachedInner.md)
 - [ProjectClustersApplyLock](docs/ProjectClustersApplyLock.md)
 - [ProjectClustersApplyLockBlueprintsValue](docs/ProjectClustersApplyLockBlueprintsValue.md)
 - [ProjectClustersApplyLockClustersValue](docs/ProjectClustersApplyLockClustersValue.md)
 - [ProjectClustersApplyLockProvidersValue](docs/ProjectClustersApplyLockProvidersValue.md)
 - [ProjectClustersApplyLockReferencesValue](docs/ProjectClustersApplyLockReferencesValue.md)
 - [ProjectClustersApplyReferencesInner](docs/ProjectClustersApplyReferencesInner.md)
 - [ProjectClustersApplyTriggers](docs/ProjectClustersApplyTriggers.md)
 - [ProjectClustersApplyTriggersWaitingInner](docs/ProjectClustersApplyTriggersWaitingInner.md)
 - [ProjectCommandDetection](docs/ProjectCommandDetection.md)
 - [ProjectCommandDetectionProject](docs/ProjectCommandDetectionProject.md)
 - [ProjectCommandDetectionProjectDetected](docs/ProjectCommandDetectionProjectDetected.md)
 - [ProjectCommandDetectionReposInner](docs/ProjectCommandDetectionReposInner.md)
 - [ProjectConnectorConnectionSummary](docs/ProjectConnectorConnectionSummary.md)
 - [ProjectConnectorProjectList](docs/ProjectConnectorProjectList.md)
 - [ProjectConnectorProjectListItemsInner](docs/ProjectConnectorProjectListItemsInner.md)
 - [ProjectCreated](docs/ProjectCreated.md)
 - [ProjectDelivery](docs/ProjectDelivery.md)
 - [ProjectDeliveryState](docs/ProjectDeliveryState.md)
 - [ProjectDeliveryStateControls](docs/ProjectDeliveryStateControls.md)
 - [ProjectDeliveryStateControlsCyclesInner](docs/ProjectDeliveryStateControlsCyclesInner.md)
 - [ProjectDeliveryStateLegacyPreview](docs/ProjectDeliveryStateLegacyPreview.md)
 - [ProjectDesignSystemInvalid](docs/ProjectDesignSystemInvalid.md)
 - [ProjectDesignSystemRemoved](docs/ProjectDesignSystemRemoved.md)
 - [ProjectDesignSystemState](docs/ProjectDesignSystemState.md)
 - [ProjectDesignSystemStateDesignSystem](docs/ProjectDesignSystemStateDesignSystem.md)
 - [ProjectDesignSystemStateDesignSystemSummary](docs/ProjectDesignSystemStateDesignSystemSummary.md)
 - [ProjectDetail](docs/ProjectDetail.md)
 - [ProjectDetailClustersInner](docs/ProjectDetailClustersInner.md)
 - [ProjectDetectedCommands](docs/ProjectDetectedCommands.md)
 - [ProjectDetectedCommandsAppsInner](docs/ProjectDetectedCommandsAppsInner.md)
 - [ProjectDetectedCommandsMobileTargetsInner](docs/ProjectDetectedCommandsMobileTargetsInner.md)
 - [ProjectDetectedStack](docs/ProjectDetectedStack.md)
 - [ProjectDiagnostics](docs/ProjectDiagnostics.md)
 - [ProjectDiagnosticsRoadmapInner](docs/ProjectDiagnosticsRoadmapInner.md)
 - [ProjectEntry](docs/ProjectEntry.md)
 - [ProjectEntryBoard](docs/ProjectEntryBoard.md)
 - [ProjectEntryBudget](docs/ProjectEntryBudget.md)
 - [ProjectEntryCycle](docs/ProjectEntryCycle.md)
 - [ProjectEntryCyclesInner](docs/ProjectEntryCyclesInner.md)
 - [ProjectEntryEnvironment](docs/ProjectEntryEnvironment.md)
 - [ProjectEntryProject](docs/ProjectEntryProject.md)
 - [ProjectEntryRoutineInbox](docs/ProjectEntryRoutineInbox.md)
 - [ProjectEnvironment](docs/ProjectEnvironment.md)
 - [ProjectEnvironmentCapabilities](docs/ProjectEnvironmentCapabilities.md)
 - [ProjectEnvironmentKeepAlive](docs/ProjectEnvironmentKeepAlive.md)
 - [ProjectEnvironmentRebuild](docs/ProjectEnvironmentRebuild.md)
 - [ProjectEnvironmentSnapshot](docs/ProjectEnvironmentSnapshot.md)
 - [ProjectImageBuild](docs/ProjectImageBuild.md)
 - [ProjectKnowledge](docs/ProjectKnowledge.md)
 - [ProjectKnowledgeExtractionsInner](docs/ProjectKnowledgeExtractionsInner.md)
 - [ProjectKnowledgeExtractionsInnerDisposition](docs/ProjectKnowledgeExtractionsInnerDisposition.md)
 - [ProjectKnowledgeMemoriesInner](docs/ProjectKnowledgeMemoriesInner.md)
 - [ProjectLinearSessions](docs/ProjectLinearSessions.md)
 - [ProjectLinearSessionsSessionsInner](docs/ProjectLinearSessionsSessionsInner.md)
 - [ProjectMediaSettings](docs/ProjectMediaSettings.md)
 - [ProjectMember](docs/ProjectMember.md)
 - [ProjectMemberRemoved](docs/ProjectMemberRemoved.md)
 - [ProjectMembersList](docs/ProjectMembersList.md)
 - [ProjectMembersListMembersInner](docs/ProjectMembersListMembersInner.md)
 - [ProjectPack](docs/ProjectPack.md)
 - [ProjectPeopleSecondsResponse](docs/ProjectPeopleSecondsResponse.md)
 - [ProjectProjectMirrorPolicy](docs/ProjectProjectMirrorPolicy.md)
 - [ProjectProtectedFiles](docs/ProjectProtectedFiles.md)
 - [ProjectProtectedFilesFilesInner](docs/ProjectProtectedFilesFilesInner.md)
 - [ProjectRepo](docs/ProjectRepo.md)
 - [ProjectReposInner](docs/ProjectReposInner.md)
 - [ProjectResumed](docs/ProjectResumed.md)
 - [ProjectReview](docs/ProjectReview.md)
 - [ProjectReviewJourneysInner](docs/ProjectReviewJourneysInner.md)
 - [ProjectReviewManualRequestsInner](docs/ProjectReviewManualRequestsInner.md)
 - [ProjectReviewPullRequestsInner](docs/ProjectReviewPullRequestsInner.md)
 - [ProjectReviewUnavailableInner](docs/ProjectReviewUnavailableInner.md)
 - [ProjectRoadmap](docs/ProjectRoadmap.md)
 - [ProjectRoadmapCyclesInner](docs/ProjectRoadmapCyclesInner.md)
 - [ProjectRoadmapCyclesInnerAgentsInner](docs/ProjectRoadmapCyclesInnerAgentsInner.md)
 - [ProjectRoadmapRequestsInner](docs/ProjectRoadmapRequestsInner.md)
 - [ProjectRoutineInbox](docs/ProjectRoutineInbox.md)
 - [ProjectRoutineInboxEntriesInner](docs/ProjectRoutineInboxEntriesInner.md)
 - [ProjectRow](docs/ProjectRow.md)
 - [ProjectRuntime](docs/ProjectRuntime.md)
 - [ProjectSetupReport](docs/ProjectSetupReport.md)
 - [ProjectSetupReportStepsInner](docs/ProjectSetupReportStepsInner.md)
 - [ProjectSources](docs/ProjectSources.md)
 - [ProjectStackSuggestion](docs/ProjectStackSuggestion.md)
 - [ProjectStarted](docs/ProjectStarted.md)
 - [ProjectStatusSummary](docs/ProjectStatusSummary.md)
 - [ProjectStatusSummaryCurrentCycle](docs/ProjectStatusSummaryCurrentCycle.md)
 - [ProjectStatusSummaryCyclesInner](docs/ProjectStatusSummaryCyclesInner.md)
 - [ProjectStatusSummaryDeclinedInner](docs/ProjectStatusSummaryDeclinedInner.md)
 - [ProjectStatusSummaryDelivery](docs/ProjectStatusSummaryDelivery.md)
 - [ProjectStatusSummaryNeedsYouInner](docs/ProjectStatusSummaryNeedsYouInner.md)
 - [ProjectStatusSummaryProgress](docs/ProjectStatusSummaryProgress.md)
 - [ProjectStopped](docs/ProjectStopped.md)
 - [ProjectSummary](docs/ProjectSummary.md)
 - [ProjectSummaryRow](docs/ProjectSummaryRow.md)
 - [ProjectTeamInsights](docs/ProjectTeamInsights.md)
 - [ProjectTerminalAccess](docs/ProjectTerminalAccess.md)
 - [ProjectTerminalGit](docs/ProjectTerminalGit.md)
 - [ProjectTriggerListResponseInner](docs/ProjectTriggerListResponseInner.md)
 - [ProjectTriggerListResponseInnerState](docs/ProjectTriggerListResponseInnerState.md)
 - [ProjectTriggerListResponseInnerStateOneOf](docs/ProjectTriggerListResponseInnerStateOneOf.md)
 - [ProjectTriggerListResponseInnerStateOneOf1](docs/ProjectTriggerListResponseInnerStateOneOf1.md)
 - [ProjectTriggerListResponseInnerStateOneOf2](docs/ProjectTriggerListResponseInnerStateOneOf2.md)
 - [ProjectTriggerListResponseInnerStateOneOf3](docs/ProjectTriggerListResponseInnerStateOneOf3.md)
 - [ProjectWorkspaceExec](docs/ProjectWorkspaceExec.md)
 - [ProjectWorkspaceFs](docs/ProjectWorkspaceFs.md)
 - [ProjectWorkspaceFsOptions](docs/ProjectWorkspaceFsOptions.md)
 - [ProjectWorkspaceFsOptionsExtension](docs/ProjectWorkspaceFsOptionsExtension.md)
 - [PromoteRoutineEntry](docs/PromoteRoutineEntry.md)
 - [PromoteRoutineEntryResponse](docs/PromoteRoutineEntryResponse.md)
 - [PromotionAnalyticsConsent](docs/PromotionAnalyticsConsent.md)
 - [PromotionConsentRevoked](docs/PromotionConsentRevoked.md)
 - [PromotionCurrent](docs/PromotionCurrent.md)
 - [PromotionCurrentGrant](docs/PromotionCurrentGrant.md)
 - [PromotionCurrentGrantPolicy](docs/PromotionCurrentGrantPolicy.md)
 - [PromotionCurrentOffer](docs/PromotionCurrentOffer.md)
 - [PromotionCurrentOfferPartner](docs/PromotionCurrentOfferPartner.md)
 - [PromotionCurrentOfferQuotesInner](docs/PromotionCurrentOfferQuotesInner.md)
 - [PromotionOffer](docs/PromotionOffer.md)
 - [PromotionPartnerSummary](docs/PromotionPartnerSummary.md)
 - [PromotionPartnerSummaryPartner](docs/PromotionPartnerSummaryPartner.md)
 - [PromotionPartnerSummaryRewardsInner](docs/PromotionPartnerSummaryRewardsInner.md)
 - [PromotionResolveInput](docs/PromotionResolveInput.md)
 - [PublicListing](docs/PublicListing.md)
 - [PublishAgentService400Response](docs/PublishAgentService400Response.md)
 - [PublishDesignRevision](docs/PublishDesignRevision.md)
 - [QualificationRequest](docs/QualificationRequest.md)
 - [QualityReport](docs/QualityReport.md)
 - [RebuildPreview](docs/RebuildPreview.md)
 - [RecolorBrandAsset](docs/RecolorBrandAsset.md)
 - [ReconnectCoderAccount](docs/ReconnectCoderAccount.md)
 - [RecordedTimeEntryResponse](docs/RecordedTimeEntryResponse.md)
 - [RefineGrowthReply](docs/RefineGrowthReply.md)
 - [RegisterPushDevice](docs/RegisterPushDevice.md)
 - [RegisterRemoteDevice](docs/RegisterRemoteDevice.md)
 - [RegisterRemoteDeviceRelink](docs/RegisterRemoteDeviceRelink.md)
 - [RelinkChallenge](docs/RelinkChallenge.md)
 - [RemoteChallenge](docs/RemoteChallenge.md)
 - [RemoteConnect](docs/RemoteConnect.md)
 - [RemoteDesktopsView](docs/RemoteDesktopsView.md)
 - [RemoteDesktopsViewDesktopsInner](docs/RemoteDesktopsViewDesktopsInner.md)
 - [RemoteDevice](docs/RemoteDevice.md)
 - [RemoteDeviceName](docs/RemoteDeviceName.md)
 - [RemoteDeviceRemoved](docs/RemoteDeviceRemoved.md)
 - [RemoteDevices](docs/RemoteDevices.md)
 - [RemoteDevicesDevicesInner](docs/RemoteDevicesDevicesInner.md)
 - [RemoteRelinkChallenge](docs/RemoteRelinkChallenge.md)
 - [RenameRemoteDevice](docs/RenameRemoteDevice.md)
 - [RepoAccess](docs/RepoAccess.md)
 - [RepoAccessResponse](docs/RepoAccessResponse.md)
 - [RepoHeadResponse](docs/RepoHeadResponse.md)
 - [RepoPushedResponse](docs/RepoPushedResponse.md)
 - [RequestDeliverableApproval](docs/RequestDeliverableApproval.md)
 - [RequestRevision](docs/RequestRevision.md)
 - [RequestSubmitted](docs/RequestSubmitted.md)
 - [RerunGrowth](docs/RerunGrowth.md)
 - [ResolveApproval](docs/ResolveApproval.md)
 - [ResolveCanvasComment](docs/ResolveCanvasComment.md)
 - [ResolveDesignComment](docs/ResolveDesignComment.md)
 - [ResolveGrowthMessage](docs/ResolveGrowthMessage.md)
 - [ResolveIdlePeriod](docs/ResolveIdlePeriod.md)
 - [ResolveIdlePeriodResponse](docs/ResolveIdlePeriodResponse.md)
 - [ResolveIdlePeriodResponseResolutionsInner](docs/ResolveIdlePeriodResponseResolutionsInner.md)
 - [ResolveIdlePeriodResponseResolutionsInnerSegmentsInner](docs/ResolveIdlePeriodResponseResolutionsInnerSegmentsInner.md)
 - [ResolveLocalMirrorSteer](docs/ResolveLocalMirrorSteer.md)
 - [ResolvedSettings](docs/ResolvedSettings.md)
 - [ResolvedSettingsCycle](docs/ResolvedSettingsCycle.md)
 - [ResolvedSettingsCycleFunding](docs/ResolvedSettingsCycleFunding.md)
 - [ResolvedSettingsCycleSource](docs/ResolvedSettingsCycleSource.md)
 - [ResolvedSettingsMedia](docs/ResolvedSettingsMedia.md)
 - [ResolvedSettingsMediaImage](docs/ResolvedSettingsMediaImage.md)
 - [ResolvedSettingsProjectManager](docs/ResolvedSettingsProjectManager.md)
 - [ResolvedSettingsProjectManagerSource](docs/ResolvedSettingsProjectManagerSource.md)
 - [Responses](docs/Responses.md)
 - [ResponsesInput](docs/ResponsesInput.md)
 - [ResponsesResult](docs/ResponsesResult.md)
 - [RestoreCustomerAccess](docs/RestoreCustomerAccess.md)
 - [ReviewComment](docs/ReviewComment.md)
 - [ReviewCommentList](docs/ReviewCommentList.md)
 - [ReviewCommentListCommentsInner](docs/ReviewCommentListCommentsInner.md)
 - [ReviewCommentListVisualContext](docs/ReviewCommentListVisualContext.md)
 - [ReviewCommentListVisualContextOneOf](docs/ReviewCommentListVisualContextOneOf.md)
 - [ReviewCommentListVisualContextOneOf1](docs/ReviewCommentListVisualContextOneOf1.md)
 - [ReviewMediaJob](docs/ReviewMediaJob.md)
 - [ReviewRevisionRequest](docs/ReviewRevisionRequest.md)
 - [RewriteGrowthEmails](docs/RewriteGrowthEmails.md)
 - [Role](docs/Role.md)
 - [SaveBrandKit](docs/SaveBrandKit.md)
 - [SaveBrandKitDraft](docs/SaveBrandKitDraft.md)
 - [SaveGrowthEmailInstructions](docs/SaveGrowthEmailInstructions.md)
 - [SaveGrowthProviderKey](docs/SaveGrowthProviderKey.md)
 - [SaveMobileProviderKey](docs/SaveMobileProviderKey.md)
 - [SaveSlackAlertRoute](docs/SaveSlackAlertRoute.md)
 - [SaveTelegramAlertRoute](docs/SaveTelegramAlertRoute.md)
 - [SaveToolConnection](docs/SaveToolConnection.md)
 - [SaveWebProviderKey](docs/SaveWebProviderKey.md)
 - [SaveWorkingFileResult](docs/SaveWorkingFileResult.md)
 - [SecretEntries](docs/SecretEntries.md)
 - [SecretEntriesEntriesInner](docs/SecretEntriesEntriesInner.md)
 - [SecretEntriesNoticesInner](docs/SecretEntriesNoticesInner.md)
 - [SecretEntriesNoticesInnerOneOf](docs/SecretEntriesNoticesInnerOneOf.md)
 - [SecretEntriesNoticesInnerOneOf1](docs/SecretEntriesNoticesInnerOneOf1.md)
 - [SecretEntriesWritten](docs/SecretEntriesWritten.md)
 - [SecretEntryDeleted](docs/SecretEntryDeleted.md)
 - [SecretFilesExported](docs/SecretFilesExported.md)
 - [SecretFilesExportedFilesInner](docs/SecretFilesExportedFilesInner.md)
 - [SecretFilesImported](docs/SecretFilesImported.md)
 - [SecretFilesImportedImportedInner](docs/SecretFilesImportedImportedInner.md)
 - [SecretFilesImportedSkippedInner](docs/SecretFilesImportedSkippedInner.md)
 - [SecretsConfig](docs/SecretsConfig.md)
 - [SecretsConfigSummary](docs/SecretsConfigSummary.md)
 - [SecretsConfigSummaryRemote](docs/SecretsConfigSummaryRemote.md)
 - [SecretsProbe](docs/SecretsProbe.md)
 - [SecretsProbeFailure](docs/SecretsProbeFailure.md)
 - [SendGrowthReply](docs/SendGrowthReply.md)
 - [Sequence](docs/Sequence.md)
 - [SequenceCycle](docs/SequenceCycle.md)
 - [SequenceEventsInner](docs/SequenceEventsInner.md)
 - [SequenceExplainer](docs/SequenceExplainer.md)
 - [SequenceExplainerNodesInner](docs/SequenceExplainerNodesInner.md)
 - [SequenceNarrationInner](docs/SequenceNarrationInner.md)
 - [SequenceNarrationInnerActor](docs/SequenceNarrationInnerActor.md)
 - [SequenceProgressInner](docs/SequenceProgressInner.md)
 - [SequenceStatus](docs/SequenceStatus.md)
 - [SequenceTeam](docs/SequenceTeam.md)
 - [SequenceTeamEdgesInner](docs/SequenceTeamEdgesInner.md)
 - [SequenceTeamNodesInner](docs/SequenceTeamNodesInner.md)
 - [SequenceTimeOnTaskInner](docs/SequenceTimeOnTaskInner.md)
 - [ServiceDelivery](docs/ServiceDelivery.md)
 - [ServiceDeliveryPartsInner](docs/ServiceDeliveryPartsInner.md)
 - [ServiceDeliveryPartsInnerOneOf](docs/ServiceDeliveryPartsInnerOneOf.md)
 - [ServiceDeliveryUpload](docs/ServiceDeliveryUpload.md)
 - [ServiceDeliveryUploadFile](docs/ServiceDeliveryUploadFile.md)
 - [ServiceInquiries](docs/ServiceInquiries.md)
 - [ServiceInquiriesRequestsInner](docs/ServiceInquiriesRequestsInner.md)
 - [ServiceProgress](docs/ServiceProgress.md)
 - [ServiceReceipt](docs/ServiceReceipt.md)
 - [ServiceRequestInput](docs/ServiceRequestInput.md)
 - [ServiceTemplate](docs/ServiceTemplate.md)
 - [ServiceToolInput](docs/ServiceToolInput.md)
 - [SetAutoRecharge](docs/SetAutoRecharge.md)
 - [SetPreviewSharing403Response](docs/SetPreviewSharing403Response.md)
 - [SharePluginData](docs/SharePluginData.md)
 - [SharePluginDataChangesValue](docs/SharePluginDataChangesValue.md)
 - [SharedChatConnection](docs/SharedChatConnection.md)
 - [SharedChatMessages](docs/SharedChatMessages.md)
 - [SharedChatMessagesMessagesInner](docs/SharedChatMessagesMessagesInner.md)
 - [SharedChatMessagesPeopleInner](docs/SharedChatMessagesPeopleInner.md)
 - [SharedChatPreview](docs/SharedChatPreview.md)
 - [SignedArtifactUrl](docs/SignedArtifactUrl.md)
 - [SingleProjectBillingContractResponse](docs/SingleProjectBillingContractResponse.md)
 - [SingleProjectBillingContractResponseContract](docs/SingleProjectBillingContractResponseContract.md)
 - [SingleProjectBillingContractResponseContractAgentBilling](docs/SingleProjectBillingContractResponseContractAgentBilling.md)
 - [SingleProjectBillingContractResponseContractProjectAgentBilling](docs/SingleProjectBillingContractResponseContractProjectAgentBilling.md)
 - [SingleTimeEntryResponse](docs/SingleTimeEntryResponse.md)
 - [SingleTimeRateCardResponse](docs/SingleTimeRateCardResponse.md)
 - [SingleTimeRateCardResponseRateCard](docs/SingleTimeRateCardResponseRateCard.md)
 - [SkippedAgentUsage](docs/SkippedAgentUsage.md)
 - [SlackChannelPage](docs/SlackChannelPage.md)
 - [SlackChannelPageChannelsInner](docs/SlackChannelPageChannelsInner.md)
 - [SmartOfferRules](docs/SmartOfferRules.md)
 - [SpendingReport](docs/SpendingReport.md)
 - [SpendingReportByDayInner](docs/SpendingReportByDayInner.md)
 - [SpendingReportByProjectInner](docs/SpendingReportByProjectInner.md)
 - [SpendingReportCredit](docs/SpendingReportCredit.md)
 - [SpendingReportTotals](docs/SpendingReportTotals.md)
 - [StageProbability](docs/StageProbability.md)
 - [StartAutopilot](docs/StartAutopilot.md)
 - [StartAutopilotHandoffsInner](docs/StartAutopilotHandoffsInner.md)
 - [StartAutopilotScope](docs/StartAutopilotScope.md)
 - [StartAutopilotScopeOneOf](docs/StartAutopilotScopeOneOf.md)
 - [StartCoderConnect](docs/StartCoderConnect.md)
 - [StartEditBranch](docs/StartEditBranch.md)
 - [StartGrowthCampaign](docs/StartGrowthCampaign.md)
 - [StartProject](docs/StartProject.md)
 - [StartTimer](docs/StartTimer.md)
 - [StartTimerResponse](docs/StartTimerResponse.md)
 - [StartTimerResponseStoppedPrevious](docs/StartTimerResponseStoppedPrevious.md)
 - [StartedService](docs/StartedService.md)
 - [StopAllTimers](docs/StopAllTimers.md)
 - [StopAllTimersResponse](docs/StopAllTimersResponse.md)
 - [StopTimer](docs/StopTimer.md)
 - [StopTimerResponse](docs/StopTimerResponse.md)
 - [StoredArtifact](docs/StoredArtifact.md)
 - [SubmissionPage](docs/SubmissionPage.md)
 - [SubmissionPageSubmissionsInner](docs/SubmissionPageSubmissionsInner.md)
 - [SubmitBatch](docs/SubmitBatch.md)
 - [SubmitBatchItemsInner](docs/SubmitBatchItemsInner.md)
 - [SubmitBatchPolicy](docs/SubmitBatchPolicy.md)
 - [SubmittedRelease](docs/SubmittedRelease.md)
 - [SynthesizeSpeech](docs/SynthesizeSpeech.md)
 - [Task](docs/Task.md)
 - [TaskComment](docs/TaskComment.md)
 - [TaskWithInsight](docs/TaskWithInsight.md)
 - [TerminalGit](docs/TerminalGit.md)
 - [TestMobileProviderKey](docs/TestMobileProviderKey.md)
 - [TestModelProvider](docs/TestModelProvider.md)
 - [TimeEntriesListResponse](docs/TimeEntriesListResponse.md)
 - [TimeRateCardsListResponse](docs/TimeRateCardsListResponse.md)
 - [TimeReportResponse](docs/TimeReportResponse.md)
 - [TimeReportResponseActiveTimersInner](docs/TimeReportResponseActiveTimersInner.md)
 - [TimeReportResponseBucketsInner](docs/TimeReportResponseBucketsInner.md)
 - [TimeReportResponseContractsByProjectValue](docs/TimeReportResponseContractsByProjectValue.md)
 - [TimeReportResponseContractsByProjectValueContract](docs/TimeReportResponseContractsByProjectValueContract.md)
 - [TimeReportResponseContractsByProjectValueUsage](docs/TimeReportResponseContractsByProjectValueUsage.md)
 - [TimeReportResponseMatrixInner](docs/TimeReportResponseMatrixInner.md)
 - [TimeReportResponsePaidHours](docs/TimeReportResponsePaidHours.md)
 - [TimeReportResponsePaidHoursPeopleInner](docs/TimeReportResponsePaidHoursPeopleInner.md)
 - [TimeReportResponsePaidHoursPeopleInnerBucketsInner](docs/TimeReportResponsePaidHoursPeopleInnerBucketsInner.md)
 - [TimeReportResponsePaidHoursPeopleInnerDaysInner](docs/TimeReportResponsePaidHoursPeopleInnerDaysInner.md)
 - [TimeReportResponseRowsInner](docs/TimeReportResponseRowsInner.md)
 - [TimeReportResponseRowsInnerChildrenInner](docs/TimeReportResponseRowsInnerChildrenInner.md)
 - [TimeSettingsResponse](docs/TimeSettingsResponse.md)
 - [TimeSettingsResponseDefaultRateTiers](docs/TimeSettingsResponseDefaultRateTiers.md)
 - [TimeSignalsListResponse](docs/TimeSignalsListResponse.md)
 - [TimeSignalsListResponseSignalsInner](docs/TimeSignalsListResponseSignalsInner.md)
 - [TimeSuggestionsListResponse](docs/TimeSuggestionsListResponse.md)
 - [TimeSuggestionsListResponseSuggestionsInner](docs/TimeSuggestionsListResponseSuggestionsInner.md)
 - [TimeTagsResponse](docs/TimeTagsResponse.md)
 - [ToggleMobileProvider](docs/ToggleMobileProvider.md)
 - [ToggleWebProvider](docs/ToggleWebProvider.md)
 - [ToolCall](docs/ToolCall.md)
 - [ToolCallError](docs/ToolCallError.md)
 - [ToolCallInput](docs/ToolCallInput.md)
 - [ToolCallList](docs/ToolCallList.md)
 - [ToolCallListCallsInner](docs/ToolCallListCallsInner.md)
 - [ToolCallMediaCost](docs/ToolCallMediaCost.md)
 - [ToolConnection](docs/ToolConnection.md)
 - [ToolDescriptor](docs/ToolDescriptor.md)
 - [ToolDescriptorAvailability](docs/ToolDescriptorAvailability.md)
 - [ToolDescriptorRetry](docs/ToolDescriptorRetry.md)
 - [ToolSearchResult](docs/ToolSearchResult.md)
 - [ToolSearchResultToolsInner](docs/ToolSearchResultToolsInner.md)
 - [TopUpOffer](docs/TopUpOffer.md)
 - [TranscribeAudio](docs/TranscribeAudio.md)
 - [TransitionTimeEntries](docs/TransitionTimeEntries.md)
 - [TransitionedTimeEntriesResponse](docs/TransitionedTimeEntriesResponse.md)
 - [TreeListing](docs/TreeListing.md)
 - [TypicalTask](docs/TypicalTask.md)
 - [Unfollowed](docs/Unfollowed.md)
 - [UnregisterPushDevice](docs/UnregisterPushDevice.md)
 - [UpdateAgent](docs/UpdateAgent.md)
 - [UpdateClientAccount](docs/UpdateClientAccount.md)
 - [UpdateCustomSkill](docs/UpdateCustomSkill.md)
 - [UpdateCycle](docs/UpdateCycle.md)
 - [UpdateCycleTask](docs/UpdateCycleTask.md)
 - [UpdateDeal](docs/UpdateDeal.md)
 - [UpdateEnvironment](docs/UpdateEnvironment.md)
 - [UpdateGrowthAutopilot](docs/UpdateGrowthAutopilot.md)
 - [UpdateGrowthChain](docs/UpdateGrowthChain.md)
 - [UpdateGrowthLead](docs/UpdateGrowthLead.md)
 - [UpdateGrowthMailbox](docs/UpdateGrowthMailbox.md)
 - [UpdateGrowthPlay](docs/UpdateGrowthPlay.md)
 - [UpdateGrowthPlayWas](docs/UpdateGrowthPlayWas.md)
 - [UpdateGrowthPlayWho](docs/UpdateGrowthPlayWho.md)
 - [UpdateGrowthPlayWhoLocalSearch](docs/UpdateGrowthPlayWhoLocalSearch.md)
 - [UpdateGrowthProjectBudget](docs/UpdateGrowthProjectBudget.md)
 - [UpdateGrowthProvider](docs/UpdateGrowthProvider.md)
 - [UpdateGrowthSendingSchedule](docs/UpdateGrowthSendingSchedule.md)
 - [UpdateGrowthSettings](docs/UpdateGrowthSettings.md)
 - [UpdateMcpServer](docs/UpdateMcpServer.md)
 - [UpdateMemory](docs/UpdateMemory.md)
 - [UpdatePack](docs/UpdatePack.md)
 - [UpdatePartnerApp](docs/UpdatePartnerApp.md)
 - [UpdatePartnerApp400Response](docs/UpdatePartnerApp400Response.md)
 - [UpdatePlugin](docs/UpdatePlugin.md)
 - [UpdatePluginInputsValue](docs/UpdatePluginInputsValue.md)
 - [UpdateProject](docs/UpdateProject.md)
 - [UpdateProjectRepo](docs/UpdateProjectRepo.md)
 - [UpdateProjectSources](docs/UpdateProjectSources.md)
 - [UpdateReviewComment](docs/UpdateReviewComment.md)
 - [UpdateSecretsConfig](docs/UpdateSecretsConfig.md)
 - [UpdateTask](docs/UpdateTask.md)
 - [UpdateTimeEntry](docs/UpdateTimeEntry.md)
 - [UpdateTimeSettings](docs/UpdateTimeSettings.md)
 - [UpdateTimeSettingsDefaultAgentBilling](docs/UpdateTimeSettingsDefaultAgentBilling.md)
 - [UpdateTimeSettingsDefaultRateTiers](docs/UpdateTimeSettingsDefaultRateTiers.md)
 - [UpdateTimeSettingsDefaultRateTiersTiersInner](docs/UpdateTimeSettingsDefaultRateTiersTiersInner.md)
 - [UpdateTimeSettingsTracking](docs/UpdateTimeSettingsTracking.md)
 - [UpdateTimeTags](docs/UpdateTimeTags.md)
 - [UpdateTimeTagsTagsInner](docs/UpdateTimeTagsTagsInner.md)
 - [UploadBrandAsset](docs/UploadBrandAsset.md)
 - [UploadGrowthLeadList](docs/UploadGrowthLeadList.md)
 - [UpsertBillingProfile](docs/UpsertBillingProfile.md)
 - [UpsertBillingProfileLogo](docs/UpsertBillingProfileLogo.md)
 - [UpsertClockifyConnection](docs/UpsertClockifyConnection.md)
 - [UpsertClockifyConnectionProjectMapValue](docs/UpsertClockifyConnectionProjectMapValue.md)
 - [UpsertDeliverable](docs/UpsertDeliverable.md)
 - [UpsertLocalMirror](docs/UpsertLocalMirror.md)
 - [UpsertLocalMirrorEntriesInner](docs/UpsertLocalMirrorEntriesInner.md)
 - [UpsertProjectBillingContract](docs/UpsertProjectBillingContract.md)
 - [UpsertProjectBillingContractProjectAgentBilling](docs/UpsertProjectBillingContractProjectAgentBilling.md)
 - [UpsertProvider](docs/UpsertProvider.md)
 - [UpsertSecretEntries](docs/UpsertSecretEntries.md)
 - [UpsertSecretEntriesEntriesInner](docs/UpsertSecretEntriesEntriesInner.md)
 - [UpsertSettings](docs/UpsertSettings.md)
 - [UpsertSettingsFunding](docs/UpsertSettingsFunding.md)
 - [UsageLimit](docs/UsageLimit.md)
 - [UsageLimitResponse](docs/UsageLimitResponse.md)
 - [UsageReport](docs/UsageReport.md)
 - [ValidationError](docs/ValidationError.md)
 - [ValidationErrorError](docs/ValidationErrorError.md)
 - [VoiceAnswer](docs/VoiceAnswer.md)
 - [VoiceGiftStanding](docs/VoiceGiftStanding.md)
 - [VoiceVideoResult](docs/VoiceVideoResult.md)
 - [VoidBillable](docs/VoidBillable.md)
 - [VoidInvoice](docs/VoidInvoice.md)
 - [WalletCampaignOffer](docs/WalletCampaignOffer.md)
 - [WalletCampaignOfferCampaign](docs/WalletCampaignOfferCampaign.md)
 - [WebProviderState](docs/WebProviderState.md)
 - [WesamQualification](docs/WesamQualification.md)
 - [WhatYouMissed](docs/WhatYouMissed.md)
 - [WhatYouMissedProjectsInner](docs/WhatYouMissedProjectsInner.md)
 - [WhatYouMissedProjectsInnerRowsInner](docs/WhatYouMissedProjectsInnerRowsInner.md)
 - [WireMessage](docs/WireMessage.md)
 - [WireMessagePage](docs/WireMessagePage.md)
 - [WorkspaceBrandKitState](docs/WorkspaceBrandKitState.md)
 - [WorkspaceBrandKitStateReading](docs/WorkspaceBrandKitStateReading.md)
 - [WorkspaceDomain](docs/WorkspaceDomain.md)
 - [WorkspaceExecResult](docs/WorkspaceExecResult.md)
 - [WorkspaceFsResult](docs/WorkspaceFsResult.md)
 - [WorkspaceFsResultResult](docs/WorkspaceFsResultResult.md)
 - [WorkspaceFsResultResultAnyOf](docs/WorkspaceFsResultResultAnyOf.md)
 - [WorkspaceFsResultResultAnyOf1](docs/WorkspaceFsResultResultAnyOf1.md)
 - [WorkspaceFsResultResultAnyOf1Inner](docs/WorkspaceFsResultResultAnyOf1Inner.md)
 - [WorkspaceHosting](docs/WorkspaceHosting.md)
 - [WorkspaceMediaSettings](docs/WorkspaceMediaSettings.md)
 - [WorkspaceMembership](docs/WorkspaceMembership.md)
 - [WorkspaceOffer](docs/WorkspaceOffer.md)
 - [WorkspacePortal](docs/WorkspacePortal.md)
 - [WorkspacePortalClient](docs/WorkspacePortalClient.md)
 - [WorkspacePortalClientPermissions](docs/WorkspacePortalClientPermissions.md)
 - [WorkspacePortalClientReports](docs/WorkspacePortalClientReports.md)
 - [WorkspacePortalClientReportsReports](docs/WorkspacePortalClientReportsReports.md)
 - [WorkspacePortalInvitation](docs/WorkspacePortalInvitation.md)
 - [WorkspacePortalInvitationCreated](docs/WorkspacePortalInvitationCreated.md)
 - [WorkspacePortalInvitationResent](docs/WorkspacePortalInvitationResent.md)
 - [WorkspacePortalMember](docs/WorkspacePortalMember.md)
 - [WorkspacePortalSettings](docs/WorkspacePortalSettings.md)
 - [WorkspaceRunList](docs/WorkspaceRunList.md)
 - [WorkspaceRunListProjectsInner](docs/WorkspaceRunListProjectsInner.md)
 - [WorkspaceRunListRunsInner](docs/WorkspaceRunListRunsInner.md)
 - [WorkspaceRunListRunsInnerProof](docs/WorkspaceRunListRunsInnerProof.md)
 - [WorkspaceUsage](docs/WorkspaceUsage.md)
 - [WorkspaceUsageByDayInner](docs/WorkspaceUsageByDayInner.md)
 - [WorkspaceUsageByModelInner](docs/WorkspaceUsageByModelInner.md)
 - [WorkspaceUsageByProjectInner](docs/WorkspaceUsageByProjectInner.md)
 - [WorkspaceUsageRunsInner](docs/WorkspaceUsageRunsInner.md)
 - [WorkspaceUsageTotals](docs/WorkspaceUsageTotals.md)
 - [WorkspaceUsageVectors](docs/WorkspaceUsageVectors.md)
 - [WorkspaceUsageVectorsMachines](docs/WorkspaceUsageVectorsMachines.md)
 - [WorkspaceUsageVectorsMachinesPartsInner](docs/WorkspaceUsageVectorsMachinesPartsInner.md)
 - [WriteWorkingFile](docs/WriteWorkingFile.md)


## Documentation For Authorization


Authentication schemes defined for the API:
### apiKey

- **Type**: API key
- **API key parameter name**: x-api-key
- **Location**: HTTP header

The getting-started example above configures the `apiKey` authentication context.

### sessionCookie

Use the complete Cookie header issued by a signed-in user session. Preserve its issued cookie names; they vary by hosting region and environment. For a server client, set `configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))`. An API key cannot replace this session on session-only operations.

## Documentation for Utility Methods

Due to the fact that model structure members are all pointers, this package contains
a number of utility functions to easily obtain pointers to values of basic types.
Each of these functions takes a value of the given basic type and returns a pointer to it:

* `PtrBool`
* `PtrInt`
* `PtrInt32`
* `PtrInt64`
* `PtrFloat`
* `PtrFloat32`
* `PtrFloat64`
* `PtrString`
* `PtrTime`

