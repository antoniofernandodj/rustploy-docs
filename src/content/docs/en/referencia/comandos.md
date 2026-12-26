---
title: Protocol commands
description: "Reference of the 217 Rustploy API commands (POST /api/rpc): name, fields, JSON example and whether the GUI or the web UI use them."
---

The whole Rustploy API goes through **one** endpoint, `POST /api/rpc`, which takes a JSON **command** and returns a **response**. This page lists the **217 commands**. The same list applies to the `rpc` tool of the [MCP](/en/agentes/ferramentas/).

## How to call

The encoding is *externally tagged*: a command **with fields** is a one-key object; a command **without fields** is the bare string. The same goes for responses.

```bash
# no fields
curl -s -H "Authorization: Bearer $TOKEN" https://SERVIDOR:9797/api/rpc -d '"ProjectList"'

# with fields
curl -s -H "Authorization: Bearer $TOKEN" https://SERVIDOR:9797/api/rpc \
  -d '{"DeployStart":{"service_id":"svc_01J…"}}'
```

A failure comes as `{"Err":{"code":"…","message":"…"}}`. The examples below use `…` and `{…}` as placeholders: replace them with real values. To learn the shape of a composite type (such as `ServiceSpec`), read an existing one with `ServiceGet` and use it as a template.

**Destructive commands do not ask for confirmation:** `ServiceDelete`, `Prune*`, `Remove*`, `StopAllManaged`, `RegistryRepoDelete`, `ManagedDatabaseDelete` and `MigrationDiscard`. And `ServiceUpdate` **replaces** the whole service; it is not a patch.

## Groups

- [Projects](#projects)
- [Services](#services)
- [Deploys](#deploys)
- [Logs and metrics](#logs-and-metrics)
- [Shared database](#shared-database)
- [Observability](#observability)
- [Database migration](#database-migration)
- [Webhooks](#webhooks)
- [Daemon](#daemon)
- [Secrets](#secrets)
- [Infra (download)](#infra-download)
- [Copy a service between servers](#copy-a-service-between-servers)
- [Pacote de serviço (copiar um serviço entre servidores)](#pacote-de-servico-copiar-um-servico-entre-servidores)
- [Jobs](#jobs)
- [Jobs (tarefas one-shot via docker-compose, agendadas ou manuais)](#jobs-tarefas-one-shot-via-docker-compose-agendadas-ou-manuais)
- [Docker](#docker)
- [Limpeza automática (agendada) dos recursos acima](#limpeza-automatica-agendada-dos-recursos-acima)
- [Docker inventory (every image/volume/network on the host, not just](#docker-inventory-every-image-volume-network-on-the-host-not-just)
- [Remoção INDIVIDUAL de um recurso Docker (o par por-item dos `Prune*`)](#remocao-individual-de-um-recurso-docker-o-par-por-item-dos-prune)
- [Ingress](#ingress)
- [Ingress proxy](#ingress-proxy)
- [Variables backup](#variables-backup)
- [Deploy queue](#deploy-queue)
- [Infrastructure](#infrastructure)
- [Git providers](#git-providers)
- [Wizard and templates](#wizard-and-templates)
- [Built-in registry](#built-in-registry)
- [── Rede de servidores (docs/plano-rede-entre-servidores.md) ──](#rede-de-servidores-docs-plano-rede-entre-servidores-md)

## Projects

### ProjectCreate

```json
{"ProjectCreate":{"name":"…","description":null}}
```

| Field | Type |
|---|---|
| `name` | `String` |
| `description` | `Option<String>` |

**Used by:** GUI and web UI.

### ProjectDelete

```json
{"ProjectDelete":{"id":"prj_…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### ProjectUpdate

```json
{"ProjectUpdate":{"id":"prj_…","name":"…","description":null}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `name` | `String` |
| `description` | `Option<String>` |

**Used by:** GUI and web UI.

### ProjectList

```json
"ProjectList"
```

**Used by:** GUI and web UI.

### ProjectServicesReorder

Sets the display order of a project's services: `service_ids` in the desired order, saved in the project's own `project.yml` (`service_order`) and therefore in git. Ids left out stay at the end in the order they already had; an id that is not from the project, or is repeated, is an error. Response: `Ok`.

```json
{"ProjectServicesReorder":{"project_id":"prj_…","service_ids":[]}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_ids` | `Vec<String>` |

**Used by:** GUI and web UI.

### EnvironmentCreate

Creates an **environment** (staging, preview…) from project `project_id`: a new project, `<project> (<name>)`, with copies of the services, jobs, variables and secrets, without domains, host ports, push-to-deploy, backups or access to the origin's databases. Scheduled jobs start disabled. Nothing is deployed. Response: `Project`.

```json
{"EnvironmentCreate":{"project_id":"prj_…","name":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `name` | `String` |

**Used by:** GUI and web UI.

### EnvironmentList

The environments of origin project `project_id`. Response: `Environments`.

```json
{"EnvironmentList":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** web UI.

### EnvironmentCompare

Compares environment `project_id` with its origin: service by service, the release live on each side and what differs in the configuration (without domains or ports). Response: `EnvironmentComparison`.

```json
{"EnvironmentCompare":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** GUI and web UI.

### EnvironmentPromote

**Promotes** the live release of `from_service_id` to its sibling `to_service_id` (in an environment and in the origin, both ways): deploys the same image, without a build. The target's configuration **does not change**. Response: `Deployment`.

```json
{"EnvironmentPromote":{"from_service_id":"…","to_service_id":"…"}}
```

| Field | Type |
|---|---|
| `from_service_id` | `String` |
| `to_service_id` | `String` |

**Used by:** GUI and web UI.

### EnvironmentDestroy

**Destrói** o ambiente `project_id` (só um projeto que é ambiente; a origem é recusada): para e apaga todos os serviços, os jobs e as rotas dele, e o projeto. `confirm_name` tem de ser o nome do ambiente (`staging`). `delete_volumes` (padrão `false`) apaga também os volumes próprios dos serviços; sem ele os dados ficam no servidor como órfãos. Volumes emprestados (`external`) nunca saem por aqui. Não toca na origem. Resposta: `Ok`.

```json
{"EnvironmentDestroy":{"project_id":"prj_…","confirm_name":"…","delete_volumes":false}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `confirm_name` | `String` |
| `delete_volumes` | `bool` |

**Used by:** web UI.

### ProjectEnvSet

```json
{"ProjectEnvSet":{"project_id":"prj_…","env_vars":[],"env_comments":[]}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `env_vars` | `Vec<EnvVar>` |
| `env_comments` | `Vec<EnvComment>` |

**Used by:** GUI and web UI.

### ProjectDeploy

Deploys **every service of the project** and its dependencies, queued in the order that makes everything work (dependency waves). `skip_running: true` leaves out services that are already running. Response: `DeployBatch`.

```json
{"ProjectDeploy":{"project_id":"prj_…","skip_running":false,"skip":[]}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Used by:** GUI and web UI.

### ProjectDeployPlan

Dry run of `ProjectDeploy`: returns the order in which each service would be queued, without queueing anything. Response: `DeployBatch`.

```json
{"ProjectDeployPlan":{"project_id":"prj_…","skip_running":false,"skip":[]}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Used by:** GUI and web UI.

## Services

### ServiceCreate

```json
{"ServiceCreate":{…}}
```

The value is a `ServiceSpec`.

**Used by:** web UI.

### ServiceUpdate

```json
{"ServiceUpdate":{"id":"svc_…","spec":"{…}"}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `spec` | `ServiceSpec` |

**Used by:** GUI and web UI.

### ServiceDescriptionSet

Grava só a **descrição** do serviço (texto livre: para que serve, o que faz, do que depende), sem reenviar o spec. `description` vazio apaga. Até 4000 caracteres. Não muda o que roda (nada de redeploy). Os agentes leem a descrição no `list_services`. Resposta: `Service`.

```json
{"ServiceDescriptionSet":{"service_id":"svc_…","description":"…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `description` | `String` |

**Used by:** GUI and web UI.

### ServiceDelete

Deletes the service. `delete_volumes`: also deletes its named volumes (the **data**); without it they stay on the server and show up as **orphans** in the volume list (`DockerVolumes`), with the name of the service they came from.

```json
{"ServiceDelete":{"id":"svc_…","delete_volumes":false,"delete_external_volumes":false}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `delete_volumes` | `bool` |
| `delete_external_volumes` | `bool`<br />Apaga também os volumes **emprestados** (os `external: true` do Compose, que já existiam antes da stack). Sem isso eles ficam, mesmo com `delete_volumes`. |

**Used by:** GUI and web UI.

### ServiceVolumeAttach

Mounts a volume in an Application service: `host_path` is a volume name (an orphan, to adopt the data of a deleted service, or a new name) or an absolute server folder. Refuses a volume that belongs to another service. Applies on the next deploy. Response: `Service`.

```json
{"ServiceVolumeAttach":{"service_id":"svc_…","volume":"{…}"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `volume` | `VolumeMount` |

**Used by:** GUI and web UI.

### ServiceVolumeDetach

Removes the mount at `container_path` (the data stays on the server). Applies on the next deploy. Response: `Service`.

```json
{"ServiceVolumeDetach":{"service_id":"svc_…","container_path":"…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `container_path` | `String` |

**Used by:** GUI and web UI.

### ServiceList

```json
{"ServiceList":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** GUI and web UI.

### ServiceGet

```json
{"ServiceGet":{"id":"svc_…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### ServiceStop

```json
{"ServiceStop":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ServiceReload

```json
{"ServiceReload":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ServiceConnectionInfo

Host and connection URL **inside** the project Docker network (assembled in the daemon by `shared::connection`, so the GUI and the web UI never diverge).

```json
{"ServiceConnectionInfo":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** web UI.

## Deploys

### DeployStart

```json
{"DeployStart":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### DeployWithDependencies

Deploys the service **and its whole dependency tree** (`depends_on` plus the implicit edges from shared-database access): queues everything in dependency order and, if a dependency fails, the services that wait for it are skipped. `skip_running: true` leaves out services that are already running. Response: `DeployBatch`.

```json
{"DeployWithDependencies":{"service_id":"svc_…","skip_running":false,"skip":[]}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Used by:** GUI and web UI.

### DeployWithDependenciesPlan

Dry run of `DeployWithDependencies`: returns the order in which each service would be queued, without queueing anything. Response: `DeployBatch`.

```json
{"DeployWithDependenciesPlan":{"service_id":"svc_…","skip_running":false,"skip":[]}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Used by:** GUI and web UI.

### DeployAbort

```json
{"DeployAbort":{"deployment_id":"dep_…"}}
```

| Field | Type |
|---|---|
| `deployment_id` | `String` |

**Used by:** GUI and web UI.

### DeployRollback

Legacy: only **looks up** the previous Live deploy (does not redeploy). The real rollback is `ReleaseRollback`.

```json
{"DeployRollback":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

### ReleaseList

The service's releases (what ran in each deploy that went Live), newest first, with `is_current` and `image_status`. Response: `Releases`.

```json
{"ReleaseList":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ReleaseDiff

What changes going from `against_release_id` to `release_id`; without `against_release_id`, going from what is **declared now** to the release (what a `ReleaseRollback` would change). Secrets show as `secret:NAME`, never the value. Response: `ReleaseDiff`.

```json
{"ReleaseDiff":{"release_id":"…","against_release_id":null}}
```

| Field | Type |
|---|---|
| `release_id` | `String` |
| `against_release_id` | `Option<String>` |

**Used by:** GUI and web UI.

### ReleaseRollback

**Rolls back to a release**: writes its spec as the service's current spec (overwrites it; the previous one stays in the infra git history) and starts a deploy that uses its image, without a build. Project variables are **not** rolled back; secrets use their current value. Compose: reruns `compose up` with the release's content. Response: `Deployment`.

```json
{"ReleaseRollback":{"release_id":"…"}}
```

| Field | Type |
|---|---|
| `release_id` | `String` |

**Used by:** GUI and web UI.

### DeployHistory

```json
{"DeployHistory":{"service_id":"svc_…","limit":20}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `limit` | `usize` |

**Used by:** GUI and web UI.

### DeployDelete

```json
{"DeployDelete":{"deployment_id":"dep_…"}}
```

| Field | Type |
|---|---|
| `deployment_id` | `String` |

**Used by:** GUI and web UI.

### RecentDeployments

```json
{"RecentDeployments":{"limit":20}}
```

| Field | Type |
|---|---|
| `limit` | `usize` |

**Used by:** only by the API and the MCP (no screen).

### GetBuildLogs

```json
{"GetBuildLogs":{"deployment_id":"dep_…"}}
```

| Field | Type |
|---|---|
| `deployment_id` | `String` |

**Used by:** web UI.

## Logs and metrics

### LogsGet

```json
{"LogsGet":{"service_id":"svc_…","tail":20}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `tail` | `usize` |

**Used by:** GUI and web UI.

### LogsHistory

Persisted runtime log of the service (survives the container swap on deploy and rollbacks). Returns up to `limit` lines in chronological order, older than `before` (or the most recent ones); to page backwards, repeat with the response `next_before`. `container_id` filters by one container (short id); `container_ids` by several at once (one execution with replicas). Does not cover Compose services (live only, via `LogsGet`).

```json
{"LogsHistory":{"service_id":"svc_…","before":null,"limit":20,"container_id":null,"container_ids":[]}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `before` | `Option<chrono::DateTime<chrono::Utc>>` |
| `limit` | `usize` |
| `container_id` | `Option<String>` |
| `container_ids` | `Vec<String>`<br />Vários containers de uma vez (uma execução com réplicas); soma-se a `container_id`. Vazio (e sem `container_id`) = o serviço inteiro. |

**Used by:** GUI and web UI.

### LogsExecutions

The executions (one container = one execution) with a stored log, newest first: start/end, deploy, image, lines, bytes, whether it is the current one and the deploy outcome. Response: `LogsExecutions`. Does not cover Compose services.

```json
{"LogsExecutions":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### LogsExecutionDelete

Deletes the stored log of executions (irreversible; several at once). The current execution is refused (`ExecutionRunning`); an unknown id is ignored. Response: `LogsExecutionsDeleted`.

```json
{"LogsExecutionDelete":{"service_id":"svc_…","container_ids":[]}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `container_ids` | `Vec<String>` |

**Used by:** GUI and web UI.

### LogsSubscribe

```json
{"LogsSubscribe":{"service_id":"svc_…","tail":20}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `tail` | `usize` |

**Used by:** only by the API and the MCP (no screen).

### LogsUnsubscribe

```json
{"LogsUnsubscribe":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

### MetricsSubscribe

```json
{"MetricsSubscribe":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

### MetricsUnsubscribe

```json
{"MetricsUnsubscribe":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

## Shared database

### SharedAccessList

Projects authorized to reach a shared database server.

```json
{"SharedAccessList":{"server_service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `server_service_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

### SharedAccessGrant

Authorizes a project: connects the server to its network under the global alias.

```json
{"SharedAccessGrant":{"server_service_id":"svc_…","project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `server_service_id` | `String` |
| `project_id` | `String` |

**Used by:** GUI and web UI.

### SharedAccessRevoke

```json
{"SharedAccessRevoke":{"server_service_id":"svc_…","project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `server_service_id` | `String` |
| `project_id` | `String` |

**Used by:** GUI and web UI.

### ManagedDatabaseList

Managed databases of a shared server.

```json
{"ManagedDatabaseList":{"server_service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `server_service_id` | `String` |

**Used by:** GUI and web UI.

### ManagedDatabaseCreate

Creates a database + user, authorizes the project and writes the env var into it.

```json
{"ManagedDatabaseCreate":{…}}
```

The value is a `crate::domain::ManagedDatabaseCreateReq`.

**Used by:** GUI and web UI.

### ManagedDatabaseDelete

Removes the database + user from the server (**deletes the data**).

```json
{"ManagedDatabaseDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### ManagedDatabaseUpdate

Edits a managed database without deleting data: renames the env var (removing the old one only where it still holds this connection string) and applies the connection limit / query timeout on the server.

```json
{"ManagedDatabaseUpdate":{…}}
```

The value is a `crate::domain::ManagedDatabaseUpdateReq`.

**Used by:** GUI and web UI.

### ManagedDatabaseListAll

All managed databases (from all servers).

```json
"ManagedDatabaseListAll"
```

**Used by:** GUI and web UI.

## Observability

### InfraList

Seção Infra: itens com seus recursos e projetos autorizados.

```json
"InfraList"
```

**Used by:** GUI and web UI.

### DependencyGraph

Quem depende de quem, para desenhar o mapa: os projetos com seus serviços e as ligações entre eles (vínculos, `depends_on`, uso e acesso a um servidor compartilhado). Só leitura e sem valor de variável nenhum. Resposta: `DependencyGraph`.

```json
"DependencyGraph"
```

**Used by:** GUI and web UI.

### InfraCreate

Cria um item de infra (o wizard de banco/broker/storage; `project_id` é ignorado).

```json
{"InfraCreate":{…}}
```

The value is a `crate::domain::WizardCreateReq`.

**Used by:** GUI and web UI.

### InfraAdoptPlan

Prévia de adotar um serviço na Infra. Não grava nada.

```json
{"InfraAdoptPlan":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### InfraAdopt

Adota o serviço: só marca; container, dados e variáveis não mudam.

```json
{"InfraAdopt":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### InfraRelease

Desfaz a adoção.

```json
{"InfraRelease":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### InfraProjectEnv

Nomes das variáveis que a Infra entrega a um projeto.

```json
{"InfraProjectEnv":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** only by the API and the MCP (no screen).

## Database migration

### MigrationStart

Starts the migration (runs in the background; follow it with `MigrationGet`).

```json
{"MigrationStart":{…}}
```

The value is a `crate::domain::MigrationStartReq`.

**Used by:** GUI and web UI.

### MigrationGet

```json
{"MigrationGet":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** only by the API and the MCP (no screen).

### MigrationList

```json
{"MigrationList":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** GUI and web UI.

### MigrationRollback

Points the app back to the old database (env var + services).

```json
{"MigrationRollback":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### MigrationDiscard

Removes the old database (**deletes its data**) after the observation period.

```json
{"MigrationDiscard":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

## Webhooks

### GetWebhookUrl

```json
{"GetWebhookUrl":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### RegenerateWebhookToken

```json
{"RegenerateWebhookToken":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** web UI.

## Daemon

### GetDaemonSettings

```json
"GetDaemonSettings"
```

**Used by:** GUI and web UI.

### SetDaemonSettings

```json
{"SetDaemonSettings":{"acme_email":null,"registry_domain":null}}
```

| Field | Type |
|---|---|
| `acme_email` | `Option<String>` |
| `registry_domain` | `Option<String>` |

**Used by:** web UI.

### Ping

```json
"Ping"
```

**Used by:** GUI.

### DaemonStatus

```json
"DaemonStatus"
```

**Used by:** GUI and web UI.

### Snapshot

Full dashboard snapshot as JSON (the same one the SSE `/api/events` pushes every 2s). The client uses it after a mutation to reflect the change right away, without waiting for the next tick. Response: `Snapshot(String)`.

```json
"Snapshot"
```

**Used by:** GUI and web UI.

## Secrets

### SecretSet

```json
{"SecretSet":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","value":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |
| `value` | `String` |

**Used by:** GUI and web UI.

### SecretGenerate

Sorteia um valor **dentro do daemon** e o grava como secret cifrado (do projeto, de um serviço ou de um job). O valor nunca sai na resposta, só `SecretGenerated` com o tamanho e uma impressão digital; uma pessoa o lê pelo "ver valor" (auditado). É o jeito de o agente criar senhas sem vê-las. Grava uma linha `generate` na auditoria de secrets.

```json
{"SecretGenerate":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","kind":"{…}","length":null,"on_exists":"{…}"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>` |
| `name` | `String` |
| `kind` | `SecretKind` |
| `length` | `Option<u32>`<br />Em caracteres; vazio = o padrão do `kind`. Mínimo 16, máximo 512. |
| `on_exists` | `SecretOnExists` |

**Used by:** only by the API and the MCP (no screen).

### SecretDelete

```json
{"SecretDelete":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |

**Used by:** GUI and web UI.

### SecretList

```json
{"SecretList":{"project_id":"prj_…","service_id":null,"job_id":null}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |

**Used by:** GUI and web UI.

### SecretReveal

Devolve o **valor** de um secret (botão "ver valor"). Fica fora do MCP/`rpc` do agente e grava uma linha de auditoria (quem, qual secret, quando — nunca o valor).

```json
{"SecretReveal":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |

**Used by:** GUI and web UI.

### InfraAudit

Lista o que está em claro (ou parece estar) no estado de infra — a trava para ligar a sincronização com git, e o guia de "o que ainda falta mover para secret". Nunca devolve valores.

```json
"InfraAudit"
```

**Used by:** GUI.

### StateGitStatus

Situação da sincronização do estado de infra com o git.

```json
"StateGitStatus"
```

**Used by:** GUI.

### StateGitConfigure

Liga/desliga/configura a sincronização. `mode`: `off` | `commit` | `sync`. Ligar (`commit`/`sync`) é **recusado** enquanto houver valor em claro no estado (ver `InfraAudit`). `remote` só em `https://` (a credencial vem do `provider_id`) ou `file://` (testes/cópia local).

```json
{"StateGitConfigure":{"mode":"…","remote":null,"branch":null,"provider_id":null}}
```

| Field | Type |
|---|---|
| `mode` | `String` |
| `remote` | `Option<String>` |
| `branch` | `Option<String>` |
| `provider_id` | `Option<String>` |

**Used by:** web UI.

### StateGitSyncNow

"Sincronizar agora": faz o commit pendente e, em `sync`, o `fetch`, a aplicação do que veio de fora e o `push`.

```json
"StateGitSyncNow"
```

**Used by:** GUI and web UI.

### StateGitResume

Retoma a sincronização pausada por histórico divergido (depois de resolver no repositório).

```json
"StateGitResume"
```

**Used by:** GUI and web UI.

### StateGitResolve

Resolve a divergência **sem usar o terminal**: descarta um dos lados, com cópia de segurança do que for descartado (ver `StateGitResolveChoice`). Só vale com a sincronização pausada.

```json
{"StateGitResolve":{"choice":"{…}"}}
```

| Field | Type |
|---|---|
| `choice` | `StateGitResolveChoice` |

**Used by:** web UI.

### StateGitDismissRemoval

Esquece uma marca de "removido no git" (`id` vem em `StateGitStatus.removed_in_git`).

```json
{"StateGitDismissRemoval":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### InfraAuditAllow

Marca (ou desmarca) uma **suspeita** da auditoria como "não é segredo", para não travar o git. Certezas (senha de banco, webhook…) não podem ser liberadas.

```json
{"InfraAuditAllow":{"project":"…","scope":"…","what":"…","allowed":false}}
```

| Field | Type |
|---|---|
| `project` | `String` |
| `scope` | `String` |
| `what` | `String` |
| `allowed` | `bool` |

**Used by:** web UI.

### StopContainer

Para um container (`id` completo, vindo de `RuntimeContainers`). **Recusa** container que ainda pertence a um serviço do estado: esses se param pelo serviço. Serve ao container órfão ("removido no git"): parar aqui e depois `RemoveContainer`.

```json
{"StopContainer":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### SecretMove

Moves an item between env and secret, or between scopes. Always atomic: either everything changes or nothing does. Fails if the destination already has an item with the same name. The agent (MCP) cannot use `SecretToEnv`, which would expose the value.

```json
{"SecretMove":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","op":"{…}"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>`<br />Depende da operação (ver `SecretMoveOp`). |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String`<br />Nome do secret — ou a chave da env, em `SecretMoveOp::EnvToSecret`. |
| `op` | `SecretMoveOp` |

**Used by:** GUI and web UI.

### EnvKeyRename

Renames the **key** of an env var (project-wide, or a service's if `service_id` is given) keeping its value — `Plain` or `Secret` — without the value passing through the caller, and carrying along the `.env` editor comments anchored to it. Fails if `from` does not exist or `to` already exists in the scope. Response: `Ok`.

```json
{"EnvKeyRename":{"project_id":"prj_…","service_id":null,"job_id":null,"from":"…","to":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `from` | `String` |
| `to` | `String` |

**Used by:** GUI and web UI.

### EnvValueSet

Changes only the **value** of an existing env var (project-wide, or a service's if `service_id` is given), at the same position in the list — an "in place" edit, without resending the whole list like `ProjectEnvSet`/`ServiceUpdate` (which replace everything and lose what the client does not know). `value` is `{"Plain":"…"}` or `{"Secret":"NAME"}`; a `Secret` must exist in the scope (the service's or, falling back, the project's). Fails if the key does not exist, if the value is the `***` mask (a copy from a screen that hid the secret) or if the secret does not exist. Response: `Ok`.

```json
{"EnvValueSet":{"project_id":"prj_…","service_id":null,"job_id":null,"key":"…","value":"{…}"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `key` | `String` |
| `value` | `EnvVarValue` |

**Used by:** GUI and web UI.

### SecretRename

Renames a **secret** (project-wide, or a service's if `service_id` is given) and, in the same transaction, repoints every `Secret(from)` env var that resolved to it. The encrypted value is not read. Fails if `from` does not exist or `to` already exists in the scope. Response: `Ok`.

```json
{"SecretRename":{"project_id":"prj_…","service_id":null,"job_id":null,"from":"…","to":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `from` | `String` |
| `to` | `String` |

**Used by:** GUI and web UI.

### SecretsPublicKey

A chave pública `age` deste daemon (`age1…`), para onde outro daemon sela um secret. Resposta: `SecretsPublicKey`.

```json
"SecretsPublicKey"
```

**Used by:** GUI.

### SecretSealedExport

Decifra um secret aqui e o sela **só** para `recipient_public_key`. Interno da rede de servidores (o `RemoteSecretCopy` de outro daemon chama): exige a chave mestra (ou a única) e fica fora do agente e do `RemoteRpc`. Resposta: `SecretSealed`.

```json
{"SecretSealedExport":{"project_id":"prj_…","service_id":null,"name":"…","recipient_public_key":"…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `name` | `String` |
| `recipient_public_key` | `String` |

**Used by:** only by the API and the MCP (no screen).

### SecretSealedSet

Recebe um envelope selado para a identidade deste daemon e o grava como secret. Interno da rede de servidores. Resposta: `SecretGenerated` (nome, gravou?, tamanho, impressão digital).

```json
{"SecretSealedSet":{"project_id":"prj_…","service_id":null,"name":"…","envelope":"…","on_exists":"{…}"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `name` | `String` |
| `envelope` | `String` |
| `on_exists` | `SecretOnExists` |

**Used by:** only by the API and the MCP (no screen).

## Infra (download)

### InfraDownload

Downloads the infra: the same files git sync writes to the repository (`settings.yml`, `providers.yml`, `projects/<id>/project.yml`), with secrets as `ENC[age:…]`. Refused while there is a plaintext value that would block the git commit (see `InfraAudit`). Response: `InfraFiles`.

```json
"InfraDownload"
```

**Used by:** GUI and web UI.

## Copy a service between servers

### ServiceExportPlan

What can be taken from the service: its variables and the project ones (with the suggested pre-selection). Never returns values. Response: `ServiceExportPlan`.

```json
{"ServiceExportPlan":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ServiceExport

Generates the service package (YAML). `project_env_keys` are the project variables the user ticked (the others stay out of the file); `include_values: false` carries only the names (`${KEY}`). Response: `ServiceBundleYaml`.

```json
{"ServiceExport":{"service_id":"svc_…","include_values":false,"project_env_keys":[]}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `include_values` | `bool` |
| `project_env_keys` | `Vec<String>` |

**Used by:** GUI and web UI.

### ServiceImport

Creates ONE new service from a package, overwriting nothing. `dry_run` only returns the report. Response: `ServiceImportReport`.

```json
{"ServiceImport":{…}}
```

The value is a `ServiceImportReq`.

**Used by:** GUI and web UI.

## Pacote de serviço (copiar um serviço entre servidores)

### ServiceDataPlan

Dados do serviço (volumes): o que um export levaria. Só olha, não muda nada. Os bytes vão por `GET /api/services/<id>/data/export` e `POST /api/services/<id>/data/import`. Resposta: `ServiceDataPlan`.

```json
{"ServiceDataPlan":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ServicePortSuggestions

Portas do container que o serviço provavelmente tem (o que o container escuta, o que a imagem e o compose declaram, e uma tabela por produto), para sugerir ao configurar as portas TCP. Só olha. Resposta: `ServicePortSuggestions`.

```json
{"ServicePortSuggestions":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** web UI.

### BackupDestinationGet

O destino S3 dos backups de dados (sem a chave secreta). Resposta: `BackupDestination`.

```json
"BackupDestinationGet"
```

**Used by:** GUI and web UI.

### BackupDestinationSet

Grava o destino S3. `secret_key: None` mantém a chave já gravada. Confere os campos, mas não conecta (use `BackupDestinationTest`). Resposta: `BackupDestination`.

```json
{"BackupDestinationSet":{"destination":"{…}"}}
```

| Field | Type |
|---|---|
| `destination` | `BackupDestination` |

**Used by:** GUI and web UI.

### BackupDestinationClear

Apaga o destino gravado (os backups já enviados ficam no S3). Resposta: `Ok`.

```json
"BackupDestinationClear"
```

**Used by:** GUI and web UI.

### BackupDestinationTest

Testa a conexão: grava, lê e apaga um objeto pequeno. `destination: None` testa o gravado; com valor, testa o rascunho da tela (e `secret_key: None` usa a chave gravada). Resposta: `Ok`.

```json
{"BackupDestinationTest":{"destination":null}}
```

| Field | Type |
|---|---|
| `destination` | `Option<BackupDestination>` |

**Used by:** GUI and web UI.

### NotificationList

As notificações, da mais nova para a mais antiga, com a situação de cada e-mail. `before`: o id da última já recebida (página seguinte). Resposta: `Notifications`.

```json
{"NotificationList":{"unread_only":false,"before":null,"limit":20}}
```

| Field | Type |
|---|---|
| `unread_only` | `bool` |
| `before` | `Option<String>` |
| `limit` | `u32` |

**Used by:** GUI and web UI.

### NotificationMarkRead

"Entendi": marca como lidas, para todos os clientes. Resposta: `Ok`.

```json
{"NotificationMarkRead":{"ids":[]}}
```

| Field | Type |
|---|---|
| `ids` | `Vec<String>` |

**Used by:** GUI and web UI.

### NotificationMarkAllRead

Marca todas como lidas. Resposta: `Ok`.

```json
"NotificationMarkAllRead"
```

**Used by:** GUI and web UI.

### NotificationEmailRetry

"Reenviar": devolve à fila os e-mails da notificação que falharam. Resposta: `Ok`.

```json
{"NotificationEmailRetry":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### ReminderList

Os lembretes com o próximo vencimento e os próximos avisos já calculados. Resposta: `Reminders`.

```json
"ReminderList"
```

**Used by:** GUI and web UI.

### ReminderPreview

As datas dos avisos e o e-mail montado, sem gravar. `template`: um modelo ainda em edição. Resposta: `ReminderPreview`.

```json
{"ReminderPreview":{"reminder":"{…}","template":null}}
```

| Field | Type |
|---|---|
| `reminder` | `ReminderInput` |
| `template` | `Option<NotificationTemplate>` |

**Used by:** GUI and web UI.

### ReminderCalendar

O lembrete como arquivo de calendário (`.ics`). Resposta: `ReminderCalendar`.

```json
{"ReminderCalendar":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### ReminderCreate

Cria um lembrete. Resposta: `Reminder`.

```json
{"ReminderCreate":{"reminder":"{…}"}}
```

| Field | Type |
|---|---|
| `reminder` | `ReminderInput` |

**Used by:** web UI.

### ReminderUpdate

Troca o cadastro inteiro do lembrete. Mudar a data recomeça os avisos. Resposta: `Reminder`.

```json
{"ReminderUpdate":{"id":"…","reminder":"{…}"}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `reminder` | `ReminderInput` |

**Used by:** web UI.

### ReminderDelete

Apaga o lembrete e cancela os avisos dele. Resposta: `Ok`.

```json
{"ReminderDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### ReminderMarkHandled

"Resolvido": encerra o vencimento `due_at` e cancela os avisos que faltavam dele; se repete, passa a valer o próximo. Resposta: `Reminder`.

```json
{"ReminderMarkHandled":{"id":"…","due_at":"{…}"}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `due_at` | `chrono::DateTime<chrono::FixedOffset>` |

**Used by:** GUI and web UI.

### NotificationTemplateList

Os modelos de e-mail; o primeiro é o padrão, com id vazio. Resposta: `NotificationTemplates`.

```json
"NotificationTemplateList"
```

**Used by:** GUI and web UI.

### NotificationTemplateSave

Cria (id vazio) ou altera um modelo. Resposta: `NotificationTemplate`.

```json
{"NotificationTemplateSave":{"template":"{…}"}}
```

| Field | Type |
|---|---|
| `template` | `NotificationTemplate` |

**Used by:** web UI.

### NotificationTemplateDelete

Recusa um modelo em uso. Resposta: `Ok`.

```json
{"NotificationTemplateDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### EmailSettingsGet

O servidor de e-mail (**sem** a senha), os destinatários e o último teste. Resposta: `EmailSettings`.

```json
"EmailSettingsGet"
```

**Used by:** GUI and web UI.

### EmailSettingsSet

Grava o servidor de e-mail. `password: None` mantém a senha gravada. Resposta: `EmailSettings`.

```json
{"EmailSettingsSet":{"settings":"{…}"}}
```

| Field | Type |
|---|---|
| `settings` | `EmailSettings` |

**Used by:** web UI.

### EmailSettingsTest

Conecta e faz login; com `recipient_id`, manda um e-mail de teste. `settings: None` testa o gravado; com valor, o rascunho da tela. Resposta: `Ok`.

```json
{"EmailSettingsTest":{"settings":null,"recipient_id":null}}
```

| Field | Type |
|---|---|
| `settings` | `Option<EmailSettings>` |
| `recipient_id` | `Option<String>` |

**Used by:** web UI.

### EmailSettingsClear

Apaga o servidor de e-mail (destinatários e lembretes ficam). Resposta: `EmailSettings`.

```json
"EmailSettingsClear"
```

**Used by:** GUI and web UI.

### EmailRecipientSave

Cria (id vazio) ou altera um destinatário. Resposta: `EmailRecipient`.

```json
{"EmailRecipientSave":{"recipient":"{…}"}}
```

| Field | Type |
|---|---|
| `recipient` | `EmailRecipient` |

**Used by:** web UI.

### EmailRecipientDelete

Recusa um destinatário em uso por um lembrete. Resposta: `Ok`.

```json
{"EmailRecipientDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** web UI.

### ServiceBackupList

Os backups de dados de um serviço no S3 e a última operação. Resposta: `ServiceBackups`.

```json
{"ServiceBackupList":{"service_id":"svc_…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |

**Used by:** GUI and web UI.

### ServiceBackupNow

Faz o backup dos dados do serviço para o S3 **em segundo plano** (volumes e bancos, cifrado com a chave de recuperação). Responde `Ok` assim que começa; o andamento e o resultado vêm em `ServiceBackupList(.last_run)`. `stop`: parar o serviço durante a cópia de volume (padrão `true`; banco não para). `keep`: depois de enviar, manter só os `keep` mais novos.

```json
{"ServiceBackupNow":{"service_id":"svc_…","stop":false,"keep":null}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `stop` | `bool` |
| `keep` | `Option<u32>` |

**Used by:** web UI.

### ServiceBackupRestore

Restaura um backup do S3 **substituindo** os dados atuais do serviço, em segundo plano (o mesmo caminho e a mesma rede de segurança da importação). Exige `confirm: true`. Resposta: `Ok`.

```json
{"ServiceBackupRestore":{"service_id":"svc_…","key":"…","confirm":false}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `key` | `String` |
| `confirm` | `bool` |

**Used by:** web UI.

### ServiceBackupDelete

Apaga um backup do S3. Resposta: `Ok`.

```json
{"ServiceBackupDelete":{"service_id":"svc_…","key":"…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `key` | `String` |

**Used by:** web UI.

### ServiceBackupPolicySet

Grava (ou, com `None`, apaga) a política de backup automático do serviço. Ligar exige o destino S3 configurado e a chave de recuperação. Resposta: `ServiceBackups` (já com a política e o próximo disparo).

```json
{"ServiceBackupPolicySet":{"service_id":"svc_…","policy":null}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `policy` | `Option<BackupPolicy>` |

**Used by:** web UI.

### ServerRecoverStart

**Recuperar este servidor** (passo 1): num servidor **limpo**, traz a infra do repositório git e recifra os segredos para este servidor, **sem** mexer nos dados nem subir nada. A chave privada de recuperação fica só na memória (até `ServerRecoverRun`, `ServerRecoverCancel` ou 1 hora). Resposta: `ServerRecover` (`phase: "ready"`, com o que foi achado e os backups por serviço).

```json
{"ServerRecoverStart":{"remote":"…","token":"…","branch":null,"recovery_key":"…"}}
```

| Field | Type |
|---|---|
| `remote` | `String`<br />Endereço do repositório da infra: `https://…`, `file://…` ou um caminho absoluto. |
| `token` | `String`<br />Token de acesso ao repositório (vira um provider git deste servidor). Dispensável num remoto local (`file://…` ou caminho absoluto). |
| `branch` | `Option<String>` |
| `recovery_key` | `String`<br />A chave privada de recuperação (`AGE-SECRET-KEY-1…`). |

**Used by:** web UI.

### ServerRecoverStatus

Em que ponto a recuperação está. Resposta: `ServerRecover`.

```json
"ServerRecoverStatus"
```

**Used by:** GUI and web UI.

### ServerRecoverRun

Recuperação (passo 2): restaura os dados e sobe cada serviço na ordem das dependências (volumes antes de subir, bancos depois). Em segundo plano; acompanhe por `ServerRecoverStatus`. Resposta: `Ok`.

```json
"ServerRecoverRun"
```

**Used by:** GUI and web UI.

### ServerRecoverCancel

Desiste: esquece a chave de recuperação da memória. A infra restaurada continua no servidor. Resposta: `ServerRecover`.

```json
"ServerRecoverCancel"
```

**Used by:** GUI and web UI.

### RecoveryKeyStatus

A chave **pública** de recuperação deste servidor (`[secrets] recovery_recipient`), se houver. Nunca devolve a privada. Resposta: `RecoveryKey`. Plano: `docs/arquivo/plano-chave-de-recuperacao.md`.

```json
"RecoveryKeyStatus"
```

**Used by:** GUI and web UI.

### RecoveryKeyGenerate

**Gera** a chave de recuperação: grava só a pública no `config.toml` e devolve a privada **uma única vez** (o servidor não a guarda; quem chama deve baixá-la na hora). Já havendo chave, recusa — a não ser com `replace: true` (a antiga deixa de cifrar o que for exportado daí em diante). Resposta: `RecoveryKeyGenerated`. A privada sai num **arquivo de recuperação** (`.rpkit`, `features::data_backup::recovery_kit`) junto com o que a tela Recuperar pede: `infra_remote` (obrigatório), `infra_branch` (opcional) e o token da conta Git `provider_id` (obrigatório para `https://`; o token só entra se a URL for do host da conta). Tudo é conferido **antes** de gerar: um erro aqui não troca a chave. Plano: `docs/arquivo/plano-arquivo-de-recuperacao.md`.

```json
{"RecoveryKeyGenerate":{"replace":false,"infra_remote":"…","infra_branch":null,"provider_id":null}}
```

| Field | Type |
|---|---|
| `replace` | `bool` |
| `infra_remote` | `String` |
| `infra_branch` | `Option<String>` |
| `provider_id` | `Option<String>` |

**Used by:** web UI.

## Jobs

### JobCreate

```json
{"JobCreate":{"project_id":"prj_…","trigger_service_id":"svc_…","name":"…","description":null,"compose":"…","git_source":null,"main_service":"…","env_vars":[],"env_comments":[],"recurrence":null}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |
| `trigger_service_id` | `String`<br />`""` = sem serviço gatilho. `null` e chave ausente valem o mesmo (o job guarda `None` de qualquer jeito, e o `JobList` devolve `null`: o agente reenviava o que leu). |
| `name` | `String` |
| `description` | `Option<String>`<br />Para que o job serve (até 4000 caracteres; a primeira linha é o resumo). |
| `compose` | `String` |
| `git_source` | `Option<JobGitSource>`<br />`Some` = clones this repo on every run instead of using `compose` (the client sends `compose: ""` in that case). `#[serde(default)]`: clients only include this key in Git mode (a Luau/JS table constructor with a Lua/JS `nil`/`undefined` value does not produce the key). |
| `main_service` | `String` |
| `env_vars` | `Vec<EnvVar>` |
| `env_comments` | `Vec<EnvComment>` |
| `recurrence` | `Option<Recurrence>` |

**Used by:** GUI and web UI.

### JobUpdate

```json
{"JobUpdate":{"id":"…","name":"…","description":null,"compose":"…","git_source":null,"main_service":"…","env_vars":[],"env_comments":[],"enabled":false,"recurrence":null}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `name` | `String` |
| `description` | `Option<String>`<br />Ausente (ou `null`) mantém a gravada; `""` apaga. |
| `compose` | `String` |
| `git_source` | `Option<JobGitSource>` |
| `main_service` | `String` |
| `env_vars` | `Vec<EnvVar>` |
| `env_comments` | `Vec<EnvComment>` |
| `enabled` | `bool` |
| `recurrence` | `Option<Recurrence>` |

**Used by:** GUI and web UI.

### JobDelete

```json
{"JobDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### JobDescriptionSet

Troca só a descrição do job (`""` apaga), sem reenviar o resto. Resposta: `Job`.

```json
{"JobDescriptionSet":{"job_id":"…","description":"…"}}
```

| Field | Type |
|---|---|
| `job_id` | `String` |
| `description` | `String` |

**Used by:** GUI and web UI.

### JobRename

Troca só o nome do job, sem reenviar o resto nem mexer no agendamento. Resposta: `Job`.

```json
{"JobRename":{"job_id":"…","name":"…"}}
```

| Field | Type |
|---|---|
| `job_id` | `String` |
| `name` | `String` |

**Used by:** GUI and web UI.

### JobList

Jobs of a single project (the project "Jobs" tab).

```json
{"JobList":{"project_id":"prj_…"}}
```

| Field | Type |
|---|---|
| `project_id` | `String` |

**Used by:** GUI.

### JobListAll

All jobs, from all projects (the global "Schedules" screen in the sidebar).

```json
"JobListAll"
```

**Used by:** GUI.

### JobRunNow

Runs the job immediately, outside its schedule.

```json
{"JobRunNow":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### JobRunCancel

Cancels a running `job_run`: really kills the `docker compose up` process (not just the task) — see `AppState::active_jobs`. `NotFound` error if the run is no longer registered as running (it finished, or the id never existed).

```json
{"JobRunCancel":{"job_run_id":"…"}}
```

| Field | Type |
|---|---|
| `job_run_id` | `String` |

**Used by:** GUI and web UI.

### JobRunHistory

```json
{"JobRunHistory":{"job_id":"…","limit":20}}
```

| Field | Type |
|---|---|
| `job_id` | `String` |
| `limit` | `usize` |

**Used by:** GUI and web UI.

### GetJobLogs

```json
{"GetJobLogs":{"job_run_id":"…"}}
```

| Field | Type |
|---|---|
| `job_run_id` | `String` |

**Used by:** GUI and web UI.

### JobWarmStatus

Single source of truth for "is this job warm?": checks whether its images and build cache are still on the host. Response: `JobWarmStatus`.

```json
{"JobWarmStatus":{"job_id":"…"}}
```

| Field | Type |
|---|---|
| `job_id` | `String` |

**Used by:** GUI.

### JobWarm

Warms the job (pulls the missing images and fills the build cache) without running it. If already warm: does nothing and says so. Otherwise the single queue slot is contended in the background and the end arrives in `Event::JobWarmChanged`. Response: `JobWarmRequested`.

```json
{"JobWarm":{"job_id":"…","force":false}}
```

| Field | Type |
|---|---|
| `job_id` | `String` |
| `force` | `bool` |

**Used by:** GUI and web UI.

## Jobs (tarefas one-shot via docker-compose, agendadas ou manuais)

### ServiceWarmStatusList

The warm-up status (`ServiceWarmStatus`) of every service with a Git or zip source. Response: `ServiceWarmStatuses`.

```json
"ServiceWarmStatusList"
```

**Used by:** GUI.

### ServiceWarm

Warms the service: builds its image in the single queue slot so the next deploy finds a warm cache. If already warm: does nothing and says so (unless `force`, which rebuilds without cache). The end arrives in `Event::ServiceWarmChanged`. Response: `ServiceWarmRequested`.

```json
{"ServiceWarm":{"service_id":"svc_…","force":false}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `force` | `bool` |

**Used by:** web UI.

## Docker

### PruneContainers

```json
"PruneContainers"
```

**Used by:** GUI and web UI.

### PruneVolumes

`all=true` removes volumes even if they are not anonymous (equivalent to `docker volume prune --all`); `false` is the Docker default.

```json
{"PruneVolumes":{"all":false}}
```

| Field | Type |
|---|---|
| `all` | `bool` |

**Used by:** GUI and web UI.

### PruneImages

`all=true` removes every unused image, not just dangling/untagged ones (equivalent to `docker image prune -a`); `false` is the Docker default.

```json
{"PruneImages":{"all":false}}
```

| Field | Type |
|---|---|
| `all` | `bool` |

**Used by:** GUI and web UI.

### PruneBuildCache

```json
"PruneBuildCache"
```

**Used by:** GUI and web UI.

### PruneNetworks

```json
"PruneNetworks"
```

**Used by:** GUI and web UI.

### RemoveContainer

```json
{"RemoveContainer":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### RemoveImage

```json
{"RemoveImage":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### RemoveVolume

```json
{"RemoveVolume":{"name":"…"}}
```

| Field | Type |
|---|---|
| `name` | `String` |

**Used by:** GUI and web UI.

### RemoveNetwork

```json
{"RemoveNetwork":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### StopAllManaged

Stops every container labeled `rustploy.managed=true`, regardless of what the DB's service status currently says (more robust than looping over `Service` rows one `ServiceStop` at a time — see `Command::ServiceStop`). Scoped to rustploy's own containers; never touches unrelated containers on the same Docker host.

```json
"StopAllManaged"
```

**Used by:** GUI and web UI.

## Limpeza automática (agendada) dos recursos acima

### RuntimeCleanupConfigGet

```json
"RuntimeCleanupConfigGet"
```

**Used by:** GUI and web UI.

### RuntimeCleanupConfigSet

```json
{"RuntimeCleanupConfigSet":{"config":"{…}"}}
```

| Field | Type |
|---|---|
| `config` | `RuntimeCleanupConfig` |

**Used by:** GUI and web UI.

### RuntimeCleanupRunNow

```json
"RuntimeCleanupRunNow"
```

**Used by:** GUI and web UI.

### WarmAfterCleanupTargets

Os serviços (com build) e jobs que a limpeza pode aquecer em seguida, com a escolha de cada um. Resposta: `WarmAfterCleanupTargets`.

```json
"WarmAfterCleanupTargets"
```

**Used by:** GUI and web UI.

### WarmAfterCleanupChoiceSet

Escolhe se `id` (serviço ou job) é aquecido depois da limpeza. Escolher o padrão apaga a escolha. Resposta: `WarmAfterCleanupTargets`, já atualizada.

```json
{"WarmAfterCleanupChoiceSet":{"id":"…","warm":false}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `warm` | `bool` |

**Used by:** GUI and web UI.

## Docker inventory (every image/volume/network on the host, not just

### RuntimeImages

```json
"RuntimeImages"
```

**Used by:** GUI.

### RuntimeVolumes

```json
"RuntimeVolumes"
```

**Used by:** GUI.

### RuntimeNetworks

```json
"RuntimeNetworks"
```

**Used by:** GUI.

### RuntimeContainers

Todo container do host (rodando + parado), para a sub-aba Containers.

```json
"RuntimeContainers"
```

**Used by:** GUI.

## Remoção INDIVIDUAL de um recurso Docker (o par por-item dos `Prune*`)

### VolumeList

A tela **Volumes**: cada volume com o dono, o órfão, o backup e **quem monta** (serviço e caminho; `borrowed` = externo num Compose). Resposta: `Volumes`.

```json
"VolumeList"
```

**Used by:** GUI and web UI.

### ComposeInsertExternalVolume

Insere no texto de um Compose a declaração `external: true` de um volume que já existe, sem reformatar o resto, e devolve a chave a usar na montagem (`- chave:/caminho`). Não grava nada: quem chama põe o texto no editor. Resposta: `ComposeWithVolume`.

```json
{"ComposeInsertExternalVolume":{"content":"…","volume_name":"…"}}
```

| Field | Type |
|---|---|
| `content` | `String` |
| `volume_name` | `String` |

**Used by:** web UI.

## Ingress

### IngressRoutes

Reads the ingress route table (domains + ports). 502 diagnosis: does the route exist? Which `ip:port` does it point to?

```json
"IngressRoutes"
```

**Used by:** GUI.

### IngressReconcile

Recomputes the routes from the containers that actually exist in Docker, without redeploying. `service_id = None` sweeps all services. It is the same path as the boot reconcile, exposed on demand.

```json
{"IngressReconcile":{"service_id":null}}
```

| Field | Type |
|---|---|
| `service_id` | `Option<String>` |

**Used by:** only by the API and the MCP (no screen).

## Ingress proxy

### RouteList

The custom routes (domain → service paths, redirect, password), of every project. The password never comes back (`basic_auth.password` is `None`). Response: `Routes`.

```json
"RouteList"
```

**Used by:** GUI and web UI.

### RouteSave

Creates (empty `id`) or updates a route. `basic_auth.password`: the plain password, or `None` to keep the stored one. A domain cannot be in a route and in a service at the same time. Response: `Route`.

```json
{"RouteSave":{"route":"{…}"}}
```

| Field | Type |
|---|---|
| `route` | `Route` |

**Used by:** GUI and web UI.

### RouteDelete

Deletes a route (the domain answers 404). Response: `Ok`.

```json
{"RouteDelete":{"route_id":"…"}}
```

| Field | Type |
|---|---|
| `route_id` | `String` |

**Used by:** GUI and web UI.

## Variables backup

### EnvBackupList

Lists the available snapshots (returns Vec&lt;String&gt; with file names).

```json
"EnvBackupList"
```

**Used by:** GUI.

### EnvBackupRestore

Restores the snapshot with the given name (path relative to backup_dir).

```json
{"EnvBackupRestore":{"snapshot":"…"}}
```

| Field | Type |
|---|---|
| `snapshot` | `String` |

**Used by:** only by the API and the MCP (no screen).

## Deploy queue

### DeployEngineStatus

```json
"DeployEngineStatus"
```

**Used by:** GUI.

### DeployQueuePromote

Moves a queued deploy to the front of the queue ("jump the queue"). No effect if the id is not in the queue (e.g. already running/finished). Response: `Ok`.

```json
{"DeployQueuePromote":{"deployment_id":"dep_…"}}
```

| Field | Type |
|---|---|
| `deployment_id` | `String` |

**Used by:** GUI and web UI.

### DeployQueueReorder

Reorders the queue to exactly the given order (deployment ids). Missing/unknown ids are ignored; omitted queued items go to the end keeping their relative order. Used by the GUI drag-and-drop. Response: `Ok`.

```json
{"DeployQueueReorder":{"order":[]}}
```

| Field | Type |
|---|---|
| `order` | `Vec<String>` |

**Used by:** GUI and web UI.

### DeployQueuePause

Pauses (`true`) or resumes (`false`) the global queue. While paused, the worker does not pull the next deploy; whatever is already running goes on to the end. Response: `Ok`.

```json
{"DeployQueuePause":{"paused":false}}
```

| Field | Type |
|---|---|
| `paused` | `bool` |

**Used by:** GUI and web UI.

## Infrastructure

### CheckUpdate

Pergunta ao GitHub se há release mais nova que o daemon. Só leitura: não instala nada. O resultado fica em cache no daemon (o GitHub limita a API anônima a 60 req/h por IP); `force` ignora o cache, mas o daemon ainda espaça consultas forçadas em ~1 min. Resposta: `UpdateInfo` (ou `Err` com `UpdateCheckFailed` se o GitHub não responder).

```json
{"CheckUpdate":{"force":false}}
```

| Field | Type |
|---|---|
| `force` | `bool` |

**Used by:** GUI and web UI.

### ApplyUpdate

Atualiza o daemon para a última release **estável** (a que o `CheckUpdate` vê): baixa o pacote e a assinatura, tira um snapshot do banco e pede a instalação ao helper root, que só instala o que estiver assinado. O daemon reinicia no meio; acompanhe com `UpdateStatus`. Recusa se há deploy em andamento ou na fila, a menos que `allow_active_deploys`. O agente MCP só pode usar se `[update] allow_agent_apply = true`. Resposta: `Ok`.

```json
{"ApplyUpdate":{"allow_active_deploys":false}}
```

| Field | Type |
|---|---|
| `allow_active_deploys` | `bool` |

**Used by:** web UI.

### UpdateStatus

Estado da atualização em curso, ou o resultado da última. Resposta: `UpdateProgress`.

```json
"UpdateStatus"
```

**Used by:** GUI and web UI.

### UpdateRollback

Volta os binários para os do backup da última atualização (o único caminho que aceita uma versão menor). Mesma trava do agente MCP que `ApplyUpdate`. Resposta: `Ok`.

```json
"UpdateRollback"
```

**Used by:** GUI and web UI.

### ApplyAppUpdate

Atualiza o **app desktop** (`rustploy-gui`) desta máquina para o da última release, pelo helper root do daemon (sem a senha do `pkexec`). Recusa se o app não está instalado aqui ou já está na versão mais nova. Espera a instalação terminar. Mesma trava do agente MCP que `ApplyUpdate`. O app aberto segue na versão antiga até ser reaberto. Resposta: `AppUpdated`.

```json
"ApplyAppUpdate"
```

**Used by:** GUI.

## Git providers

### GitProviderList

```json
"GitProviderList"
```

**Used by:** GUI and web UI.

### GitProviderCreate

```json
{"GitProviderCreate":{"kind":"{…}","name":"…","base_url":"…","auth_mode":"{…}","oauth_client_id":null,"oauth_client_secret":null,"pat":null}}
```

| Field | Type |
|---|---|
| `kind` | `GitProviderKind` |
| `name` | `String` |
| `base_url` | `String` |
| `auth_mode` | `GitAuthMode` |
| `oauth_client_id` | `Option<String>` |
| `oauth_client_secret` | `Option<String>` |
| `pat` | `Option<String>`<br />Personal Access Token, when `auth_mode == Pat`. |

**Used by:** GUI and web UI.

### GitProviderDelete

Remove uma conta git. **Recusa** (`InUse`, com a lista) enquanto algum serviço ou job ainda aponta para ela — sem a conta eles não conseguem mais clonar —, a menos que `force` seja `true`. Os clientes avisam o usuário antes e só então mandam `force`. Resposta: `Ok`.

```json
{"GitProviderDelete":{"id":"…","force":false}}
```

| Field | Type |
|---|---|
| `id` | `String` |
| `force` | `bool` |

**Used by:** web UI.

### GitOAuthStart

Returns the Gitea authorization URL for the client to open in a browser.

```json
{"GitOAuthStart":{"provider_id":"…"}}
```

| Field | Type |
|---|---|
| `provider_id` | `String` |

**Used by:** GUI and web UI.

### GitRepoList

```json
{"GitRepoList":{"provider_id":"…"}}
```

| Field | Type |
|---|---|
| `provider_id` | `String` |

**Used by:** web UI.

### GitBranchList

```json
{"GitBranchList":{"provider_id":"…","repo_full_name":"…"}}
```

| Field | Type |
|---|---|
| `provider_id` | `String` |
| `repo_full_name` | `String` |

**Used by:** web UI.

### GitRepoRefList

Os repositórios em uso por serviços e jobs e se cada um está referenciado por ID. Só consulta.

```json
"GitRepoRefList"
```

**Used by:** GUI.

### GitRepoRefPin

Grava os IDs conferidos. Não redeploya nem reinicia nada.

```json
{"GitRepoRefPin":{"pins":[]}}
```

| Field | Type |
|---|---|
| `pins` | `Vec<GitRepoPin>` |

**Used by:** only by the API and the MCP (no screen).

## Wizard and templates

### WizardCatalog

```json
{"WizardCatalog":{"search":"…"}}
```

| Field | Type |
|---|---|
| `search` | `String` |

**Used by:** GUI and web UI.

### WizardCreate

```json
{"WizardCreate":{…}}
```

The value is a `WizardCreateReq`.

**Used by:** GUI and web UI.

## Built-in registry

### RegistryStatus

```json
"RegistryStatus"
```

**Used by:** GUI.

### RegistryRepoList

```json
"RegistryRepoList"
```

**Used by:** GUI.

### RegistryTagList

```json
{"RegistryTagList":{"repo":"…"}}
```

| Field | Type |
|---|---|
| `repo` | `String` |

**Used by:** GUI and web UI.

### RegistryTagDelete

Removes the tag; if another tag points to the same digest (same manifest), it is removed too — same semantics as the OCI spec DELETE (by digest, not by tag).

```json
{"RegistryTagDelete":{"repo":"…","tag":"…"}}
```

| Field | Type |
|---|---|
| `repo` | `String` |
| `tag` | `String` |

**Used by:** GUI and web UI.

### RegistryRepoDelete

```json
{"RegistryRepoDelete":{"repo":"…"}}
```

| Field | Type |
|---|---|
| `repo` | `String` |

**Used by:** GUI and web UI.

### RegistryGc

Registry garbage collection: removes dangling manifests (no tag and not referenced by any index), orphan blobs (metadata + CAS files) and uploads abandoned for more than 24 h. Response: `RegistryGcResult`.

```json
"RegistryGc"
```

**Used by:** GUI and web UI.

### RegistryRetentionSet

Grava a política de retenção de tags (ligar/desligar e quantas manter). A leitura vem em `RegistryStatus(.retention)`. Resposta: `Ok`.

```json
{"RegistryRetentionSet":{"config":"{…}"}}
```

| Field | Type |
|---|---|
| `config` | `crate::domain::RegistryRetentionConfig` |

**Used by:** GUI and web UI.

### RegistryTokenCreate

Creates an access token (Basic auth) — `scope` is `"pull"` or `"push"`. The response carries the secret in plain text ONLY ONCE.

```json
{"RegistryTokenCreate":{"name":"…","scope":"…"}}
```

| Field | Type |
|---|---|
| `name` | `String` |
| `scope` | `String` |

**Used by:** GUI and web UI.

### RegistryTokenList

```json
"RegistryTokenList"
```

**Used by:** GUI and web UI.

### RegistryTokenRevoke

```json
{"RegistryTokenRevoke":{"name":"…"}}
```

| Field | Type |
|---|---|
| `name` | `String` |

**Used by:** GUI and web UI.

## ── Rede de servidores (docs/plano-rede-entre-servidores.md) ──

### RemoteServerList

Os servidores rustploy remotos cadastrados **neste daemon**, sem credencial. Resposta: `RemoteServers`.

```json
"RemoteServerList"
```

**Used by:** GUI and web UI.

### RemoteServerSave

Cadastra (sem `id`) ou atualiza (com `id`) um servidor remoto. `access_key` é o token de conexão do remoto (`base64(host:porta::token)`); só o token da API é guardado, cifrado. Atualizar sem `access_key` mantém o token e o endereço (só renomeia). `scheme` vazio = tenta `https` e, se não houver resposta, `http` — e grava o que respondeu. Cadastrar testa a conexão antes de gravar: token recusado não é gravado. Resposta: `RemoteServer`.

```json
{"RemoteServerSave":{"id":null,"name":null,"access_key":null,"scheme":null}}
```

| Field | Type |
|---|---|
| `id` | `Option<String>` |
| `name` | `Option<String>` |
| `access_key` | `Option<String>` |
| `scheme` | `Option<RemoteServerScheme>` |

**Used by:** GUI and web UI.

### RemoteServerDelete

Remove o cadastro. Não altera nada no servidor remoto; os remote links que apontavam para ele continuam entregando o que gravaram. Resposta: `Ok`.

```json
{"RemoteServerDelete":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### RemoteServerTest

Conecta, confere o token, lê a versão e a chave pública de secrets do remoto e grava o resultado. Resposta: `RemoteServer` (com `last_status`).

```json
{"RemoteServerTest":{"id":"…"}}
```

| Field | Type |
|---|---|
| `id` | `String` |

**Used by:** GUI and web UI.

### RemoteRpc

Executa um `Command` **no servidor remoto**, com o token cadastrado. Só passa o que está na lista permitida (leitura, criar/alterar/importar serviço, gerar secret, deploy); revelar secret, apagar e restaurar ficam sempre fora. A resposta é a do remoto, como ele a deu.

```json
{"RemoteRpc":{"remote_server_id":"…","command":"{…}"}}
```

| Field | Type |
|---|---|
| `remote_server_id` | `String` |
| `command` | `Box<Command>` |

**Used by:** GUI and web UI.

### RemoteSecretCopy

Copia um secret de um servidor para outro **sem o valor passar por cliente nenhum**: a origem sela para a chave pública do destino, o destino abre e grava, e as duas impressões digitais são conferidas. Cada ponta é este daemon (`remote_server_id` vazio) ou um remoto cadastrado. `generate_if_missing` sorteia o secret na origem antes (com `kind`). Resposta: `RemoteSecretCopied`.

```json
{"RemoteSecretCopy":{"source":"{…}","destination":"{…}","name":"…","destination_name":null,"generate_if_missing":false,"kind":"{…}","on_exists":"{…}"}}
```

| Field | Type |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |
| `name` | `String` |
| `destination_name` | `Option<String>`<br />Nome no destino; vazio = o mesmo da origem. |
| `generate_if_missing` | `bool` |
| `kind` | `SecretKind` |
| `on_exists` | `SecretOnExists` |

**Used by:** GUI and web UI.

### RemoteServiceSecretsCopy

Copia para o projeto `project_id` **daqui** todos os secrets que o serviço remoto usa (env `secret:NOME` e a chave dos remote links dele), selados como no `RemoteSecretCopy`. Vale o secret do serviço remoto, senão o do projeto remoto; aqui grava no escopo do projeto, que o serviço importado depois enxerga. `on_exists` padrão `Keep`: um que já exista aqui com outro valor fica como está e volta com erro. É o "Exportar para cá". Resposta: `RemoteServiceSecretsCopied`.

```json
{"RemoteServiceSecretsCopy":{"remote_server_id":"…","remote_service_id":"…","project_id":"prj_…","on_exists":null}}
```

| Field | Type |
|---|---|
| `remote_server_id` | `String` |
| `remote_service_id` | `String` |
| `project_id` | `String` |
| `on_exists` | `Option<SecretOnExists>`<br />`None` = `Keep`. |

**Used by:** GUI and web UI.

### RemoteEnvImportPlan

Prévia do "Importar de outro servidor": as variáveis (com valor) e os nomes dos secrets de `source` (um projeto ou um serviço de um servidor da Rede), cada um marcado com como está em `destination` (projeto ou serviço **daqui**). Não grava nada. Resposta: `RemoteEnvImportPlan`.

```json
{"RemoteEnvImportPlan":{"source":"{…}","destination":"{…}"}}
```

| Field | Type |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |

**Used by:** GUI and web UI.

### RemoteEnvImport

Traz de `source` para `destination` as variáveis `variables` e os secrets `secrets` (por nome). Os secrets vão selados como no `RemoteSecretCopy` (o valor não passa por cliente); as variáveis vão com o valor da origem. `on_exists`: `Keep` (padrão) deixa o que já existe aqui; `Replace` troca. Uma variável que aponta para um secret que não existe aqui falha sozinha (traga o secret junto). Resposta: `RemoteEnvImported`.

```json
{"RemoteEnvImport":{"source":"{…}","destination":"{…}","variables":[],"secrets":[],"on_exists":null}}
```

| Field | Type |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |
| `variables` | `Vec<String>` |
| `secrets` | `Vec<String>` |
| `on_exists` | `Option<SecretOnExists>`<br />`None` = `Keep`. |

**Used by:** web UI.

### RemoteLinkPlan

O que `RemoteLinkSet` gravaria no serviço local `service_id`: endereços oferecidos pelo serviço remoto, variáveis entregues e se o secret local já existe. Não grava nada. Resposta: `RemoteLinkPlan`.

```json
{"RemoteLinkPlan":{"service_id":"svc_…","remote_server_id":"…","remote_project_id":"…","remote_service_id":"…","endpoint":null,"env_prefix":null,"env_names":"{…}","secret_name":null}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `remote_server_id` | `String` |
| `remote_project_id` | `String` |
| `remote_service_id` | `String` |
| `endpoint` | `Option<RemoteEndpoint>`<br />Vazio = o primeiro endereço oferecido (domínio HTTPS antes de porta). |
| `env_prefix` | `Option<String>` |
| `env_names` | `std::collections::BTreeMap<String, String>` |
| `secret_name` | `Option<String>`<br />Vazio = `<PREFIXO>_API_KEY`. |

**Used by:** GUI and web UI.

### RemoteLinkSet

Grava (ou troca, pelo mesmo serviço remoto) um remote link no serviço local. Endereço `PlainHostPort` exige `allow_plain`. Não faz deploy. Resposta: `Service`.

```json
{"RemoteLinkSet":{"service_id":"svc_…","link":"{…}","allow_plain":false}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `link` | `RemoteLink` |
| `allow_plain` | `bool` |

**Used by:** GUI and web UI.

### RemoteLinkDelete

Tira o remote link para `remote_service_id` do serviço local. Resposta: `Service`.

```json
{"RemoteLinkDelete":{"service_id":"svc_…","remote_server_id":"…","remote_service_id":"…"}}
```

| Field | Type |
|---|---|
| `service_id` | `String` |
| `remote_server_id` | `String` |
| `remote_service_id` | `String` |

**Used by:** GUI and web UI.
