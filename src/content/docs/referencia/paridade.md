---
title: Qual cliente faz o quê
description: "Quais comandos do Rustploy existem só pela API e pelo MCP, quais só na GUI desktop e quais só na web UI - para saber quando usar cada interface."
---

A GUI desktop e a web UI falam com a mesma API, mas cobrem conjuntos um pouco diferentes. Esta lista é gerada do código a cada versão.

## Sem chamada direta de nenhuma tela (13)

Nenhuma tela dispara estes comandos diretamente. Alguns dados (as listas do Docker, os jobs) aparecem nas telas mesmo assim, porque chegam no *snapshot* do painel. Para agir sobre eles, use `curl`, a ferramenta `rpc` do [MCP](/agentes/ferramentas/) ou um agente de IA.

- [`DeployRollback`](/referencia/comandos/#deployrollback)
- [`RecentDeployments`](/referencia/comandos/#recentdeployments)
- [`LogsUnsubscribe`](/referencia/comandos/#logsunsubscribe)
- [`MetricsUnsubscribe`](/referencia/comandos/#metricsunsubscribe)
- [`SharedAccessList`](/referencia/comandos/#sharedaccesslist)
- [`InfraProjectEnv`](/referencia/comandos/#infraprojectenv)
- [`MigrationGet`](/referencia/comandos/#migrationget)
- [`SecretGenerate`](/referencia/comandos/#secretgenerate)
- [`IngressReconcile`](/referencia/comandos/#ingressreconcile)
- [`EnvBackupRestore`](/referencia/comandos/#envbackuprestore)
- [`GitRepoRefPin`](/referencia/comandos/#gitreporefpin)
- [`SecretSealedExport`](/referencia/comandos/#secretsealedexport)
- [`SecretSealedSet`](/referencia/comandos/#secretsealedset)

## Só na GUI desktop (20)

- [`InfraAudit`](/referencia/comandos/#infraaudit)
- [`StateGitStatus`](/referencia/comandos/#stategitstatus)
- [`JobList`](/referencia/comandos/#joblist)
- [`JobListAll`](/referencia/comandos/#joblistall)
- [`JobWarmStatus`](/referencia/comandos/#jobwarmstatus)
- [`ServiceWarmStatusList`](/referencia/comandos/#servicewarmstatuslist)
- [`PruneBuildCache`](/referencia/comandos/#prunebuildcache)
- [`RuntimeImages`](/referencia/comandos/#runtimeimages)
- [`RuntimeVolumes`](/referencia/comandos/#runtimevolumes)
- [`RuntimeNetworks`](/referencia/comandos/#runtimenetworks)
- [`RuntimeContainers`](/referencia/comandos/#runtimecontainers)
- [`IngressRoutes`](/referencia/comandos/#ingressroutes)
- [`EnvBackupList`](/referencia/comandos/#envbackuplist)
- [`Ping`](/referencia/comandos/#ping)
- [`DeployEngineStatus`](/referencia/comandos/#deployenginestatus)
- [`ApplyAppUpdate`](/referencia/comandos/#applyappupdate)
- [`GitRepoRefList`](/referencia/comandos/#gitreporeflist)
- [`RegistryStatus`](/referencia/comandos/#registrystatus)
- [`RegistryRepoList`](/referencia/comandos/#registryrepolist)
- [`SecretsPublicKey`](/referencia/comandos/#secretspublickey)

## Só na web UI (27)

- [`EnvironmentList`](/referencia/comandos/#environmentlist)
- [`EnvironmentDestroy`](/referencia/comandos/#environmentdestroy)
- [`ServiceCreate`](/referencia/comandos/#servicecreate)
- [`GetBuildLogs`](/referencia/comandos/#getbuildlogs)
- [`ServiceConnectionInfo`](/referencia/comandos/#serviceconnectioninfo)
- [`MigrationRollback`](/referencia/comandos/#migrationrollback)
- [`MigrationDiscard`](/referencia/comandos/#migrationdiscard)
- [`RegenerateWebhookToken`](/referencia/comandos/#regeneratewebhooktoken)
- [`SetDaemonSettings`](/referencia/comandos/#setdaemonsettings)
- [`StateGitConfigure`](/referencia/comandos/#stategitconfigure)
- [`StateGitResolve`](/referencia/comandos/#stategitresolve)
- [`StateGitDismissRemoval`](/referencia/comandos/#stategitdismissremoval)
- [`InfraAuditAllow`](/referencia/comandos/#infraauditallow)
- [`ServicePortSuggestions`](/referencia/comandos/#serviceportsuggestions)
- [`ServiceBackupNow`](/referencia/comandos/#servicebackupnow)
- [`ServiceBackupRestore`](/referencia/comandos/#servicebackuprestore)
- [`ServiceBackupDelete`](/referencia/comandos/#servicebackupdelete)
- [`ServiceBackupPolicySet`](/referencia/comandos/#servicebackuppolicyset)
- [`ServerRecoverStart`](/referencia/comandos/#serverrecoverstart)
- [`RecoveryKeyGenerate`](/referencia/comandos/#recoverykeygenerate)
- [`ServiceWarm`](/referencia/comandos/#servicewarm)
- [`ComposeInsertExternalVolume`](/referencia/comandos/#composeinsertexternalvolume)
- [`ApplyUpdate`](/referencia/comandos/#applyupdate)
- [`GitProviderDelete`](/referencia/comandos/#gitproviderdelete)
- [`GitRepoList`](/referencia/comandos/#gitrepolist)
- [`GitBranchList`](/referencia/comandos/#gitbranchlist)
- [`RemoteEnvImport`](/referencia/comandos/#remoteenvimport)

Todo o resto existe nas duas interfaces. Os comandos de assinatura de logs e métricas (`LogsSubscribe`, `MetricsSubscribe`) foram trocados pelos streams SSE e não aparecem aqui.
