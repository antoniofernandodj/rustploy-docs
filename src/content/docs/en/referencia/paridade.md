---
title: Which client does what
description: "Which Rustploy commands exist only through the API and the MCP, which only in the desktop GUI and which only in the web UI - to know when to use each interface."
---

The desktop GUI and the web UI talk to the same API, but cover slightly different sets. This list is generated from the code on every release.

## Not called directly by any screen (13)

No screen fires these commands directly. Some data (the Docker lists, the jobs) shows up on the screens anyway, because it arrives in the dashboard *snapshot*. To act on them, use `curl`, the `rpc` tool of the [MCP](/en/agentes/ferramentas/) or an AI agent.

- [`DeployRollback`](/en/referencia/comandos/#deployrollback)
- [`RecentDeployments`](/en/referencia/comandos/#recentdeployments)
- [`LogsUnsubscribe`](/en/referencia/comandos/#logsunsubscribe)
- [`MetricsUnsubscribe`](/en/referencia/comandos/#metricsunsubscribe)
- [`SharedAccessList`](/en/referencia/comandos/#sharedaccesslist)
- [`InfraProjectEnv`](/en/referencia/comandos/#infraprojectenv)
- [`MigrationGet`](/en/referencia/comandos/#migrationget)
- [`SecretGenerate`](/en/referencia/comandos/#secretgenerate)
- [`IngressReconcile`](/en/referencia/comandos/#ingressreconcile)
- [`EnvBackupRestore`](/en/referencia/comandos/#envbackuprestore)
- [`GitRepoRefPin`](/en/referencia/comandos/#gitreporefpin)
- [`SecretSealedExport`](/en/referencia/comandos/#secretsealedexport)
- [`SecretSealedSet`](/en/referencia/comandos/#secretsealedset)

## Desktop GUI only (20)

- [`InfraAudit`](/en/referencia/comandos/#infraaudit)
- [`StateGitStatus`](/en/referencia/comandos/#stategitstatus)
- [`JobList`](/en/referencia/comandos/#joblist)
- [`JobListAll`](/en/referencia/comandos/#joblistall)
- [`JobWarmStatus`](/en/referencia/comandos/#jobwarmstatus)
- [`ServiceWarmStatusList`](/en/referencia/comandos/#servicewarmstatuslist)
- [`PruneBuildCache`](/en/referencia/comandos/#prunebuildcache)
- [`RuntimeImages`](/en/referencia/comandos/#runtimeimages)
- [`RuntimeVolumes`](/en/referencia/comandos/#runtimevolumes)
- [`RuntimeNetworks`](/en/referencia/comandos/#runtimenetworks)
- [`RuntimeContainers`](/en/referencia/comandos/#runtimecontainers)
- [`IngressRoutes`](/en/referencia/comandos/#ingressroutes)
- [`EnvBackupList`](/en/referencia/comandos/#envbackuplist)
- [`Ping`](/en/referencia/comandos/#ping)
- [`DeployEngineStatus`](/en/referencia/comandos/#deployenginestatus)
- [`ApplyAppUpdate`](/en/referencia/comandos/#applyappupdate)
- [`GitRepoRefList`](/en/referencia/comandos/#gitreporeflist)
- [`RegistryStatus`](/en/referencia/comandos/#registrystatus)
- [`RegistryRepoList`](/en/referencia/comandos/#registryrepolist)
- [`SecretsPublicKey`](/en/referencia/comandos/#secretspublickey)

## Web UI only (27)

- [`EnvironmentList`](/en/referencia/comandos/#environmentlist)
- [`EnvironmentDestroy`](/en/referencia/comandos/#environmentdestroy)
- [`ServiceCreate`](/en/referencia/comandos/#servicecreate)
- [`GetBuildLogs`](/en/referencia/comandos/#getbuildlogs)
- [`ServiceConnectionInfo`](/en/referencia/comandos/#serviceconnectioninfo)
- [`MigrationRollback`](/en/referencia/comandos/#migrationrollback)
- [`MigrationDiscard`](/en/referencia/comandos/#migrationdiscard)
- [`RegenerateWebhookToken`](/en/referencia/comandos/#regeneratewebhooktoken)
- [`SetDaemonSettings`](/en/referencia/comandos/#setdaemonsettings)
- [`StateGitConfigure`](/en/referencia/comandos/#stategitconfigure)
- [`StateGitResolve`](/en/referencia/comandos/#stategitresolve)
- [`StateGitDismissRemoval`](/en/referencia/comandos/#stategitdismissremoval)
- [`InfraAuditAllow`](/en/referencia/comandos/#infraauditallow)
- [`ServicePortSuggestions`](/en/referencia/comandos/#serviceportsuggestions)
- [`ServiceBackupNow`](/en/referencia/comandos/#servicebackupnow)
- [`ServiceBackupRestore`](/en/referencia/comandos/#servicebackuprestore)
- [`ServiceBackupDelete`](/en/referencia/comandos/#servicebackupdelete)
- [`ServiceBackupPolicySet`](/en/referencia/comandos/#servicebackuppolicyset)
- [`ServerRecoverStart`](/en/referencia/comandos/#serverrecoverstart)
- [`RecoveryKeyGenerate`](/en/referencia/comandos/#recoverykeygenerate)
- [`ServiceWarm`](/en/referencia/comandos/#servicewarm)
- [`ComposeInsertExternalVolume`](/en/referencia/comandos/#composeinsertexternalvolume)
- [`ApplyUpdate`](/en/referencia/comandos/#applyupdate)
- [`GitProviderDelete`](/en/referencia/comandos/#gitproviderdelete)
- [`GitRepoList`](/en/referencia/comandos/#gitrepolist)
- [`GitBranchList`](/en/referencia/comandos/#gitbranchlist)
- [`RemoteEnvImport`](/en/referencia/comandos/#remoteenvimport)

Everything else exists in both interfaces. The log and metrics subscription commands (`LogsSubscribe`, `MetricsSubscribe`) were replaced by the SSE streams and do not appear here.
