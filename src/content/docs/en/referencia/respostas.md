---
title: Protocol responses
description: "The 109 response variants of POST /api/rpc on Rustploy, the type each one carries, and how to recognize an error."
---

Each [command](/en/referencia/comandos/) returns one of these variants. A response **with fields** is a one-key object; **without fields**, the bare string (`"Ok"`).

An error comes as `{"Err":{"code":"…","message":"…"}}`.

| Response | Carries |
|---|---|
| `Ok` | — |
| `Project` | `Project` |
| `Projects` | `Vec<Project>` |
| `Service` | `Service` |
| `Services` | `Vec<Service>` |
| `Deployment` | `Deployment` |
| `Deployments` | `Vec<Deployment>` |
| `Volumes` | `Vec<VolumeInfo>` |
| `ComposeWithVolume` | `content: String`, `key: String` |
| `Routes` | `Vec<Route>` |
| `Route` | `Route` |
| `Environments` | `Vec<EnvironmentSummary>` |
| `EnvironmentComparison` | `EnvironmentComparison` |
| `Releases` | `Vec<Release>` |
| `ReleaseDiff` | `ReleaseDiff` |
| `DeployBatch` | `Vec<DeployBatchItem>` |
| `Logs` | `Vec<LogEntry>` |
| `LogsHistory` | `entries: Vec<LogHistoryEntry>`, `next_before: Option<chrono::DateTime<chrono::Utc>>` |
| `LogsExecutions` | `Vec<LogExecution>` |
| `LogsExecutionsDeleted` | `deleted: u32`, `freed_bytes: u64` |
| `BuildLogs` | `Vec<BuildLogLine>` |
| `DeploymentSummaries` | `Vec<DeploymentSummary>` |
| `DaemonStatus` | `DaemonStatus` |
| `UpdateInfo` | `UpdateInfo` |
| `UpdateProgress` | `UpdateProgress` |
| `AppUpdated` | `from: String`, `to: String` |
| `DeployEngineStatus` | `DeployEngineSummary` |
| `Pong` | `uptime_secs: u64` |
| `WebhookUrl` | `Option<String>` |
| `SharedAccessList` | `Vec<SharedAccess>` |
| `Infra` | `Vec<crate::domain::InfraItem>` |
| `DependencyGraph` | `crate::domain::DependencyGraph` |
| `InfraAdoptPlan` | `crate::domain::InfraAdoptPlan` |
| `InfraDeliveredEnv` | `Vec<crate::domain::InfraDeliveredEnv>` |
| `Migration` | `Migration` |
| `Migrations` | `Vec<Migration>` |
| `ManagedDatabases` | `Vec<ManagedDatabase>` |
| `ConnectionInfo` | `host: String`, `internal_url: String` |
| `DaemonSettings` | `public_base_url: String`, `acme_email: Option<String>`, `registry_domain: Option<String>`, `mcp_https_url: Option<String>` |
| `SecretNames` | `Vec<String>` |
| `SecretGenerated` | `name: String`, `created: bool`, `length: u32`, `fingerprint: String` |
| `RemoteServers` | `Vec<RemoteServer>` |
| `RemoteServer` | `RemoteServer` |
| `SecretsPublicKey` | `public_key: String` |
| `SecretSealed` | `name: String`, `envelope: String`, `length: u32`, `fingerprint: String` |
| `RemoteSecretCopied` | `RemoteSecretCopyResult` |
| `RemoteServiceSecretsCopied` | `Vec<RemoteServiceSecretCopy>` |
| `RemoteEnvImportPlan` | `RemoteEnvImportPlan` |
| `RemoteEnvImported` | `Vec<RemoteEnvImportItem>` |
| `RemoteLinkPlan` | `RemoteLinkPlan` |
| `StateGit` | `StateGitStatus` |
| `InfraAudit` | `Vec<PlaintextFinding>` |
| `InfraFiles` | `Vec<InfraFile>` |
| `SecretValue` | `String` |
| `ServiceExportPlan` | `ServiceExportPlan` |
| `ServiceBundleYaml` | `yaml: String`, `filename: String` |
| `ServiceDataPlan` | `ServiceDataPlan` |
| `ServicePortSuggestions` | `Vec<PortSuggestion>` |
| `BackupDestination` | `BackupDestinationView` |
| `Notifications` | `Vec<Notification>` |
| `Reminders` | `Vec<ReminderView>` |
| `Reminder` | `ReminderView` |
| `ReminderPreview` | `ReminderPreview` |
| `ReminderCalendar` | `filename: String`, `content: String` |
| `NotificationTemplates` | `Vec<NotificationTemplate>` |
| `NotificationTemplate` | `NotificationTemplate` |
| `EmailSettings` | `EmailSettingsView` |
| `EmailRecipient` | `EmailRecipient` |
| `ServiceBackups` | `ServiceBackups` |
| `ServerRecover` | `ServerRecoverInfo` |
| `ServiceImportReport` | `ServiceImportReport` |
| `GitProviders` | `Vec<GitProvider>` |
| `GitProviderInfo` | `GitProvider` |
| `OAuthUrl` | `String` |
| `GitRepos` | `Vec<GitRepo>` |
| `GitBranches` | `Vec<GitBranch>` |
| `GitRepoRefs` | `Vec<GitRepoRef>` |
| `GitRepoPins` | `Vec<GitRepoPinResult>` |
| `PruneResult` | `count: u32`, `reclaimed_bytes: u64` |
| `RuntimeCleanupConfig` | `config: RuntimeCleanupConfig`, `last_run: Option<RuntimeCleanupLastRun>` |
| `EnvBackupSnapshots` | `Vec<String>` |
| `RuntimeImages` | `Vec<RuntimeImageInfo>` |
| `RuntimeVolumes` | `Vec<RuntimeVolumeInfo>` |
| `RuntimeNetworks` | `Vec<RuntimeNetworkInfo>` |
| `RuntimeContainers` | `Vec<RuntimeContainerInfo>` |
| `StopAllResult` | `count: u32` |
| `IngressRoutes` | `IngressSnapshot` |
| `WizardCatalog` | `dbs: String`, `brokers: String`, `storages: String`, `templates: String` |
| `Snapshot` | `String` |
| `Job` | `Job` |
| `Jobs` | `Vec<Job>` |
| `JobSummaries` | `Vec<JobSummary>` |
| `JobRun` | `JobRun` |
| `JobRuns` | `Vec<JobRun>` |
| `JobLogs` | `Vec<BuildLogLine>` |
| `JobWarmStatus` | `JobWarmStatus` |
| `JobWarmRequested` | `already_warm: bool` |
| `WarmAfterCleanupTargets` | `WarmAfterCleanupTargets` |
| `ServiceWarmStatuses` | `Vec<ServiceWarmStatus>` |
| `ServiceWarmRequested` | `already_warm: bool` |
| `RegistryStatus` | `RegistryStatusInfo` |
| `RegistryRepos` | `Vec<RegistryRepoInfo>` |
| `RegistryTags` | `Vec<RegistryTagInfo>` |
| `RegistryGcResult` | `blobs_removed: u64`, `bytes_freed: u64` |
| `RegistryTokenCreated` | `name: String`, `secret: String` |
| `RegistryTokens` | `Vec<RegistryTokenInfo>` |
| `RecoveryKey` | `configured: bool`, `public_key: Option<String>` |
| `RecoveryKeyGenerated` | `public_key: String`, `private_key: String`, `file_base64: String`, `suggested_filename: String`, `warning: Option<String>` |
| `Err` | `code: String`, `message: String` |
