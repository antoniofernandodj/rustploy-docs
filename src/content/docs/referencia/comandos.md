---
title: Comandos do protocolo
description: "Referência dos 217 comandos da API do Rustploy (POST /api/rpc): nome, campos, exemplo JSON e se a GUI ou a web UI os usam."
---

Toda a API do Rustploy passa por **um** endpoint, `POST /api/rpc`, que recebe um **comando** em JSON e devolve uma **resposta**. Esta página lista os **217 comandos**. A mesma lista vale para a ferramenta `rpc` do [MCP](/agentes/ferramentas/).

## Como chamar

A codificação é *externally tagged*: um comando **com campos** é um objeto de uma chave; um comando **sem campos** é a string nua. O mesmo vale para as respostas.

```bash
# sem campos
curl -s -H "Authorization: Bearer $TOKEN" https://SERVIDOR:9797/api/rpc -d '"ProjectList"'

# com campos
curl -s -H "Authorization: Bearer $TOKEN" https://SERVIDOR:9797/api/rpc \
  -d '{"DeployStart":{"service_id":"svc_01J…"}}'
```

Uma falha vem como `{"Err":{"code":"…","message":"…"}}`. Os exemplos abaixo usam `…` e `{…}` como marcadores: troque pelos valores reais. Para saber a forma de um tipo composto (como `ServiceSpec`), leia um existente com `ServiceGet` e use-o de molde.

**Comandos destrutivos não pedem confirmação:** `ServiceDelete`, `Prune*`, `Remove*`, `StopAllManaged`, `RegistryRepoDelete`, `ManagedDatabaseDelete` e `MigrationDiscard`. E `ServiceUpdate` **substitui** o serviço inteiro, não é um patch.

## Grupos

- [Projetos](#projetos)
- [Serviços](#servicos)
- [Deploys](#deploys)
- [Logs e métricas](#logs-e-metricas)
- [Banco compartilhado](#banco-compartilhado)
- [Observabilidade](#observabilidade)
- [Migração de banco](#migracao-de-banco)
- [Webhooks](#webhooks)
- [Daemon](#daemon)
- [Secrets](#secrets)
- [Infra (baixar)](#infra-baixar)
- [Copiar serviço entre servidores](#copiar-servico-entre-servidores)
- [Pacote de serviço (copiar um serviço entre servidores)](#pacote-de-servico-copiar-um-servico-entre-servidores)
- [Jobs](#jobs)
- [Jobs (tarefas one-shot via docker-compose, agendadas ou manuais)](#jobs-tarefas-one-shot-via-docker-compose-agendadas-ou-manuais)
- [Docker](#docker)
- [Limpeza automática (agendada) dos recursos acima](#limpeza-automatica-agendada-dos-recursos-acima)
- [Docker inventory (every image/volume/network on the host, not just](#docker-inventory-every-image-volume-network-on-the-host-not-just)
- [Remoção INDIVIDUAL de um recurso Docker (o par por-item dos `Prune*`)](#remocao-individual-de-um-recurso-docker-o-par-por-item-dos-prune)
- [Ingress](#ingress)
- [Ingress proxy](#ingress-proxy)
- [Backup de variáveis](#backup-de-variaveis)
- [Fila de deploys](#fila-de-deploys)
- [Infraestrutura](#infraestrutura)
- [Provedores Git](#provedores-git)
- [Assistente e templates](#assistente-e-templates)
- [Registry embutido](#registry-embutido)
- [── Rede de servidores (docs/plano-rede-entre-servidores.md) ──](#rede-de-servidores-docs-plano-rede-entre-servidores-md)

## Projetos

### ProjectCreate

```json
{"ProjectCreate":{"name":"…","description":null}}
```

| Campo | Tipo |
|---|---|
| `name` | `String` |
| `description` | `Option<String>` |

**Usado por:** GUI e web UI.

### ProjectDelete

```json
{"ProjectDelete":{"id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### ProjectUpdate

```json
{"ProjectUpdate":{"id":"prj_…","name":"…","description":null}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `name` | `String` |
| `description` | `Option<String>` |

**Usado por:** GUI e web UI.

### ProjectList

```json
"ProjectList"
```

**Usado por:** GUI e web UI.

### ProjectServicesReorder

Define a ordem de exibição dos serviços do projeto: `service_ids` na ordem desejada. Guardada no próprio `project.yml` (a posição de cada serviço na lista `services`), logo vai para o git. Ids que sobrarem (serviço criado enquanto a tela estava aberta) ficam no fim, na ordem em que já estavam; id que não é do projeto ou repetido é erro. Response: `Ok`.

```json
{"ProjectServicesReorder":{"project_id":"prj_…","service_ids":[]}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_ids` | `Vec<String>` |

**Usado por:** GUI e web UI.

### EnvironmentCreate

Cria um **ambiente** (homologação, preview…) a partir do projeto `project_id`: um projeto novo, `<projeto> (<name>)`, com cópias dos serviços, jobs, variáveis e secrets, sem domínios, portas do host, push-to-deploy, backup nem acesso aos bancos da origem. Jobs agendados nascem desligados. Nada é implantado. Resposta: `Project`.

```json
{"EnvironmentCreate":{"project_id":"prj_…","name":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `name` | `String` |

**Usado por:** GUI e web UI.

### EnvironmentList

Os ambientes do projeto de origem `project_id`. Resposta: `Environments`.

```json
{"EnvironmentList":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** web UI.

### EnvironmentCompare

Compara o ambiente `project_id` com a origem: serviço a serviço, a release no ar de cada lado e o que difere na configuração (sem domínios nem portas). Resposta: `EnvironmentComparison`.

```json
{"EnvironmentCompare":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** GUI e web UI.

### EnvironmentPromote

**Promove** a release no ar de `from_service_id` para o serviço irmão `to_service_id` (num ambiente e na origem, nos dois sentidos): deploy da mesma imagem, sem build. A configuração do destino **não muda**. Resposta: `Deployment`.

```json
{"EnvironmentPromote":{"from_service_id":"…","to_service_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `from_service_id` | `String` |
| `to_service_id` | `String` |

**Usado por:** GUI e web UI.

### EnvironmentDestroy

**Destrói** o ambiente `project_id` (só um projeto que é ambiente; a origem é recusada): para e apaga todos os serviços, os jobs e as rotas dele, e o projeto. `confirm_name` tem de ser o nome do ambiente (`staging`). `delete_volumes` (padrão `false`) apaga também os volumes próprios dos serviços; sem ele os dados ficam no servidor como órfãos. Volumes emprestados (`external`) nunca saem por aqui. Não toca na origem. Resposta: `Ok`.

```json
{"EnvironmentDestroy":{"project_id":"prj_…","confirm_name":"…","delete_volumes":false}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `confirm_name` | `String` |
| `delete_volumes` | `bool` |

**Usado por:** web UI.

### ProjectEnvSet

```json
{"ProjectEnvSet":{"project_id":"prj_…","env_vars":[],"env_comments":[]}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `env_vars` | `Vec<EnvVar>` |
| `env_comments` | `Vec<EnvComment>` |

**Usado por:** GUI e web UI.

### ProjectDeploy

Faz o deploy de **todos os serviços do projeto**, cada um com as suas dependências, na ordem necessária para todos funcionarem (o mesmo plano do `DeployWithDependencies`, para o projeto inteiro). Resposta: `DeployBatch`.

```json
{"ProjectDeploy":{"project_id":"prj_…","skip_running":false,"skip":[]}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Usado por:** GUI e web UI.

### ProjectDeployPlan

Como `DeployWithDependenciesPlan`, para o `ProjectDeploy` (o projeto inteiro).

```json
{"ProjectDeployPlan":{"project_id":"prj_…","skip_running":false,"skip":[]}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Usado por:** GUI e web UI.

## Serviços

### ServiceCreate

```json
{"ServiceCreate":{…}}
```

O valor é um `ServiceSpec`.

**Usado por:** web UI.

### ServiceUpdate

```json
{"ServiceUpdate":{"id":"svc_…","spec":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `spec` | `ServiceSpec` |

**Usado por:** GUI e web UI.

### ServiceDescriptionSet

Grava só a **descrição** do serviço (texto livre: para que serve, o que faz, do que depende), sem reenviar o spec. `description` vazio apaga. Até 4000 caracteres. Não muda o que roda (nada de redeploy). Os agentes leem a descrição no `list_services`. Resposta: `Service`.

```json
{"ServiceDescriptionSet":{"service_id":"svc_…","description":"…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `description` | `String` |

**Usado por:** GUI e web UI.

### ServiceDelete

Apaga o serviço. `delete_volumes`: apaga também os volumes nomeados dele (os **dados**); sem isso eles ficam no servidor e aparecem como **órfãos** na lista de volumes (`RuntimeVolumes`), com o nome do serviço de onde vieram.

```json
{"ServiceDelete":{"id":"svc_…","delete_volumes":false,"delete_external_volumes":false}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `delete_volumes` | `bool` |
| `delete_external_volumes` | `bool`<br />Apaga também os volumes **emprestados** (os `external: true` do Compose, que já existiam antes da stack). Sem isso eles ficam, mesmo com `delete_volumes`. |

**Usado por:** GUI e web UI.

### ServiceVolumeAttach

Monta um volume num serviço Application: `host_path` é o nome de um volume (um órfão, para adotar os dados de um serviço apagado, ou um nome novo) ou uma pasta absoluta do servidor. Recusa volume que já é de outro serviço. Vale no próximo deploy. Resposta: `Service`.

```json
{"ServiceVolumeAttach":{"service_id":"svc_…","volume":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `volume` | `VolumeMount` |

**Usado por:** GUI e web UI.

### ServiceVolumeDetach

Tira a montagem em `container_path` (os dados ficam no servidor). Vale no próximo deploy. Resposta: `Service`.

```json
{"ServiceVolumeDetach":{"service_id":"svc_…","container_path":"…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `container_path` | `String` |

**Usado por:** GUI e web UI.

### ServiceList

```json
{"ServiceList":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** GUI e web UI.

### ServiceGet

```json
{"ServiceGet":{"id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### ServiceStop

```json
{"ServiceStop":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ServiceReload

```json
{"ServiceReload":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ServiceConnectionInfo

Host e URL de conexão **dentro** da rede Docker do projeto (montada no daemon por `crate::domain::connection`, para GUI e webui não divergirem).

```json
{"ServiceConnectionInfo":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** web UI.

## Deploys

### DeployStart

```json
{"DeployStart":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### DeployWithDependencies

Faz o deploy de um serviço **e da árvore de dependências dele**: enfileira, na ordem certa (quem não depende de ninguém primeiro), todas as dependências (diretas e indiretas, inclusive o banco compartilhado a que o projeto tem acesso) e por último o serviço. Se o deploy de uma dependência falhar, quem depende dela **não roda** (fica "Failed: a dependência … não foi implantada"). Com `skip_running`, as dependências que já estão no ar não entram na fila. Resposta: `DeployBatch`.

```json
{"DeployWithDependencies":{"service_id":"svc_…","skip_running":false,"skip":[]}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Usado por:** GUI e web UI.

### DeployWithDependenciesPlan

**Só mostra** o plano de `DeployWithDependencies`, sem enfileirar nada: a ordem em que os serviços entrariam na fila (`Queued` = entraria; `Skipped` = ficaria de fora, com o motivo em `message`). É o que a tela mostra antes de a pessoa confirmar. Resposta: `DeployBatch` (sem `deployment_id`).

```json
{"DeployWithDependenciesPlan":{"service_id":"svc_…","skip_running":false,"skip":[]}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `skip_running` | `bool` |
| `skip` | `Vec<String>`<br />Serviços (ids) a deixar de fora: não entram na fila, e quem depende deles não os espera. |

**Usado por:** GUI e web UI.

### DeployAbort

```json
{"DeployAbort":{"deployment_id":"dep_…"}}
```

| Campo | Tipo |
|---|---|
| `deployment_id` | `String` |

**Usado por:** GUI e web UI.

### DeployRollback

Legado: só **consulta** o deploy Live anterior (não redeploya). O rollback de verdade é o `ReleaseRollback`.

```json
{"DeployRollback":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### ReleaseList

As releases do serviço (o que rodou em cada deploy que chegou a Live), da mais nova para a mais velha, com `is_current` e `image_status`. Resposta: `Releases`.

```json
{"ReleaseList":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ReleaseDiff

O que muda indo de `against_release_id` para `release_id`; sem `against_release_id`, indo do que está **declarado agora** para a release (o que um `ReleaseRollback` mudaria). Secrets aparecem como `secret:NOME`, nunca o valor. Resposta: `ReleaseDiff`.

```json
{"ReleaseDiff":{"release_id":"…","against_release_id":null}}
```

| Campo | Tipo |
|---|---|
| `release_id` | `String` |
| `against_release_id` | `Option<String>` |

**Usado por:** GUI e web UI.

### ReleaseRollback

**Voltar para uma release**: grava o spec dela como o spec atual do serviço (sobrescreve; o anterior fica no histórico do git de infra) e dispara um deploy que usa a imagem dela, sem build. As variáveis do projeto **não** voltam; os secrets valem com o valor atual. Compose: refaz o `compose up` com o conteúdo da release. Resposta: `Deployment`.

```json
{"ReleaseRollback":{"release_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `release_id` | `String` |

**Usado por:** GUI e web UI.

### DeployHistory

```json
{"DeployHistory":{"service_id":"svc_…","limit":20}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `limit` | `usize` |

**Usado por:** GUI e web UI.

### DeployDelete

```json
{"DeployDelete":{"deployment_id":"dep_…"}}
```

| Campo | Tipo |
|---|---|
| `deployment_id` | `String` |

**Usado por:** GUI e web UI.

### RecentDeployments

```json
{"RecentDeployments":{"limit":20}}
```

| Campo | Tipo |
|---|---|
| `limit` | `usize` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### GetBuildLogs

```json
{"GetBuildLogs":{"deployment_id":"dep_…"}}
```

| Campo | Tipo |
|---|---|
| `deployment_id` | `String` |

**Usado por:** web UI.

## Logs e métricas

### LogsGet

```json
{"LogsGet":{"service_id":"svc_…","tail":20}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `tail` | `usize` |

**Usado por:** GUI e web UI.

### LogsHistory

Log de runtime **persistido** do serviço (sobrevive à troca de container no deploy e ao rollback). Devolve até `limit` linhas em ordem cronológica, anteriores a `before` (ou as mais recentes, se omitido); para paginar para trás, repita com o `next_before` da resposta. `container_id` filtra por um container (id curto). Resposta: `LogsHistory`. Não cobre serviços Compose (só ao vivo, por `LogsGet`).

```json
{"LogsHistory":{"service_id":"svc_…","before":null,"limit":20,"container_id":null,"container_ids":[]}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `before` | `Option<chrono::DateTime<chrono::Utc>>` |
| `limit` | `usize` |
| `container_id` | `Option<String>` |
| `container_ids` | `Vec<String>`<br />Vários containers de uma vez (uma execução com réplicas); soma-se a `container_id`. Vazio (e sem `container_id`) = o serviço inteiro. |

**Usado por:** GUI e web UI.

### LogsExecutions

As execuções (um container = uma execução) com log guardado, da mais nova para a mais velha: início/fim, deploy, imagem, linhas, bytes e desfecho do deploy. Resposta: `LogsExecutions`. Não cobre serviços Compose.

```json
{"LogsExecutions":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### LogsExecutionDelete

Apaga o log guardado de execuções (irreversível; vários de uma vez). A execução atual é recusada (`ExecutionRunning`); id inexistente é ignorado. Resposta: `LogsExecutionsDeleted`.

```json
{"LogsExecutionDelete":{"service_id":"svc_…","container_ids":[]}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `container_ids` | `Vec<String>` |

**Usado por:** GUI e web UI.

### LogsSubscribe

```json
{"LogsSubscribe":{"service_id":"svc_…","tail":20}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `tail` | `usize` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### LogsUnsubscribe

```json
{"LogsUnsubscribe":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### MetricsSubscribe

```json
{"MetricsSubscribe":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### MetricsUnsubscribe

```json
{"MetricsUnsubscribe":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Banco compartilhado

### SharedAccessList

Projetos autorizados a alcançar um servidor de banco compartilhado.

```json
{"SharedAccessList":{"server_service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `server_service_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### SharedAccessGrant

Autoriza um projeto: conecta o servidor à rede dele sob o alias global.

```json
{"SharedAccessGrant":{"server_service_id":"svc_…","project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `server_service_id` | `String` |
| `project_id` | `String` |

**Usado por:** GUI e web UI.

### SharedAccessRevoke

```json
{"SharedAccessRevoke":{"server_service_id":"svc_…","project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `server_service_id` | `String` |
| `project_id` | `String` |

**Usado por:** GUI e web UI.

### ManagedDatabaseList

Databases gerenciados de um servidor compartilhado.

```json
{"ManagedDatabaseList":{"server_service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `server_service_id` | `String` |

**Usado por:** GUI e web UI.

### ManagedDatabaseCreate

Cria database + usuário, autoriza o projeto e grava a env var nele.

```json
{"ManagedDatabaseCreate":{…}}
```

O valor é um `crate::domain::ManagedDatabaseCreateReq`.

**Usado por:** GUI e web UI.

### ManagedDatabaseDelete

Remove database + usuário do servidor (**apaga os dados**).

```json
{"ManagedDatabaseDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### ManagedDatabaseUpdate

Edita um database gerenciado sem apagar dados: renomeia a env var (tira a antiga só onde ela ainda tem esta connection string) e aplica limite de conexões / timeout no servidor.

```json
{"ManagedDatabaseUpdate":{…}}
```

O valor é um `crate::domain::ManagedDatabaseUpdateReq`.

**Usado por:** GUI e web UI.

### ManagedDatabaseListAll

Todos os databases gerenciados (de todos os servidores).

```json
"ManagedDatabaseListAll"
```

**Usado por:** GUI e web UI.

## Observabilidade

### InfraList

Seção Infra: itens com seus recursos e projetos autorizados.

```json
"InfraList"
```

**Usado por:** GUI e web UI.

### DependencyGraph

Quem depende de quem, para desenhar o mapa: os projetos com seus serviços e as ligações entre eles (vínculos, `depends_on`, uso e acesso a um servidor compartilhado). Só leitura e sem valor de variável nenhum. Resposta: `DependencyGraph`.

```json
"DependencyGraph"
```

**Usado por:** GUI e web UI.

### InfraCreate

Cria um item de infra (o wizard de banco/broker/storage; `project_id` é ignorado).

```json
{"InfraCreate":{…}}
```

O valor é um `crate::domain::WizardCreateReq`.

**Usado por:** GUI e web UI.

### InfraAdoptPlan

Prévia de adotar um serviço na Infra. Não grava nada.

```json
{"InfraAdoptPlan":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### InfraAdopt

Adota o serviço: só marca; container, dados e variáveis não mudam.

```json
{"InfraAdopt":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### InfraRelease

Desfaz a adoção.

```json
{"InfraRelease":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### InfraProjectEnv

Nomes das variáveis que a Infra entrega a um projeto.

```json
{"InfraProjectEnv":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Migração de banco

### MigrationStart

Inicia a migração (corre em segundo plano; acompanhe com `MigrationGet`).

```json
{"MigrationStart":{…}}
```

O valor é um `crate::domain::MigrationStartReq`.

**Usado por:** GUI e web UI.

### MigrationGet

```json
{"MigrationGet":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### MigrationList

```json
{"MigrationList":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** GUI e web UI.

### MigrationRollback

Volta a app para o banco antigo (env var + serviços).

```json
{"MigrationRollback":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### MigrationDiscard

Remove o banco antigo (**apaga os dados dele**) após o período de observação.

```json
{"MigrationDiscard":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

## Webhooks

### GetWebhookUrl

```json
{"GetWebhookUrl":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### RegenerateWebhookToken

```json
{"RegenerateWebhookToken":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** web UI.

## Daemon

### GetDaemonSettings

```json
"GetDaemonSettings"
```

**Usado por:** GUI e web UI.

### SetDaemonSettings

```json
{"SetDaemonSettings":{"acme_email":null,"registry_domain":null}}
```

| Campo | Tipo |
|---|---|
| `acme_email` | `Option<String>` |
| `registry_domain` | `Option<String>` |

**Usado por:** web UI.

### Ping

```json
"Ping"
```

**Usado por:** GUI.

### DaemonStatus

```json
"DaemonStatus"
```

**Usado por:** GUI e web UI.

### Snapshot

Snapshot completo do dashboard como JSON (o mesmo que o SSE `/api/events` empurra a cada 2s). O cliente usa após uma mutação para refletir a mudança na hora, sem esperar o próximo tick. Resposta: `Snapshot(String)`.

```json
"Snapshot"
```

**Usado por:** GUI e web UI.

## Secrets

### SecretSet

```json
{"SecretSet":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","value":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |
| `value` | `String` |

**Usado por:** GUI e web UI.

### SecretGenerate

Sorteia um valor **dentro do daemon** e o grava como secret cifrado (do projeto, de um serviço ou de um job). O valor nunca sai na resposta, só `SecretGenerated` com o tamanho e uma impressão digital; uma pessoa o lê pelo "ver valor" (auditado). É o jeito de o agente criar senhas sem vê-las. Grava uma linha `generate` na auditoria de secrets.

```json
{"SecretGenerate":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","kind":"{…}","length":null,"on_exists":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>` |
| `name` | `String` |
| `kind` | `SecretKind` |
| `length` | `Option<u32>`<br />Em caracteres; vazio = o padrão do `kind`. Mínimo 16, máximo 512. |
| `on_exists` | `SecretOnExists` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### SecretDelete

```json
{"SecretDelete":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |

**Usado por:** GUI e web UI.

### SecretList

```json
{"SecretList":{"project_id":"prj_…","service_id":null,"job_id":null}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |

**Usado por:** GUI e web UI.

### SecretReveal

Devolve o **valor** de um secret (botão "ver valor"). Fica fora do MCP/`rpc` do agente e grava uma linha de auditoria (quem, qual secret, quando — nunca o valor).

```json
{"SecretReveal":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String` |

**Usado por:** GUI e web UI.

### InfraAudit

Lista o que está em claro (ou parece estar) no estado de infra — a trava para ligar a sincronização com git, e o guia de "o que ainda falta mover para secret". Nunca devolve valores.

```json
"InfraAudit"
```

**Usado por:** GUI.

### StateGitStatus

Situação da sincronização do estado de infra com o git.

```json
"StateGitStatus"
```

**Usado por:** GUI.

### StateGitConfigure

Liga/desliga/configura a sincronização. `mode`: `off` | `commit` | `sync`. Ligar (`commit`/`sync`) é **recusado** enquanto houver valor em claro no estado (ver `InfraAudit`). `remote` só em `https://` (a credencial vem do `provider_id`) ou `file://` (testes/cópia local).

```json
{"StateGitConfigure":{"mode":"…","remote":null,"branch":null,"provider_id":null}}
```

| Campo | Tipo |
|---|---|
| `mode` | `String` |
| `remote` | `Option<String>` |
| `branch` | `Option<String>` |
| `provider_id` | `Option<String>` |

**Usado por:** web UI.

### StateGitSyncNow

"Sincronizar agora": faz o commit pendente e, em `sync`, o `fetch`, a aplicação do que veio de fora e o `push`.

```json
"StateGitSyncNow"
```

**Usado por:** GUI e web UI.

### StateGitResume

Retoma a sincronização pausada por histórico divergido (depois de resolver no repositório).

```json
"StateGitResume"
```

**Usado por:** GUI e web UI.

### StateGitResolve

Resolve a divergência **sem usar o terminal**: descarta um dos lados, com cópia de segurança do que for descartado (ver `StateGitResolveChoice`). Só vale com a sincronização pausada.

```json
{"StateGitResolve":{"choice":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `choice` | `StateGitResolveChoice` |

**Usado por:** web UI.

### StateGitDismissRemoval

Esquece uma marca de "removido no git" (`id` vem em `StateGitStatus.removed_in_git`).

```json
{"StateGitDismissRemoval":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### InfraAuditAllow

Marca (ou desmarca) uma **suspeita** da auditoria como "não é segredo", para não travar o git. Certezas (senha de banco, webhook…) não podem ser liberadas.

```json
{"InfraAuditAllow":{"project":"…","scope":"…","what":"…","allowed":false}}
```

| Campo | Tipo |
|---|---|
| `project` | `String` |
| `scope` | `String` |
| `what` | `String` |
| `allowed` | `bool` |

**Usado por:** web UI.

### StopContainer

Para um container (`id` completo, vindo de `RuntimeContainers`). **Recusa** container que ainda pertence a um serviço do estado: esses se param pelo serviço. Serve ao container órfão ("removido no git"): parar aqui e depois `RemoveContainer`.

```json
{"StopContainer":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### SecretMove

Move um item entre env e secret, ou entre escopos. Sempre atômico: ou tudo muda, ou nada. Falha se o destino já tem um item com o mesmo nome. Ver `SecretMoveOp`.

```json
{"SecretMove":{"project_id":"prj_…","service_id":null,"job_id":null,"name":"…","op":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>`<br />Depende da operação (ver `SecretMoveOp`). |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `name` | `String`<br />Nome do secret — ou a chave da env, em `SecretMoveOp::EnvToSecret`. |
| `op` | `SecretMoveOp` |

**Usado por:** GUI e web UI.

### EnvKeyRename

Renomeia a **chave** de uma env (do projeto, ou do serviço se `service_id` vier), mantendo o valor — `Plain` ou `Secret` — sem que ele passe pelo chamador, e acompanhando os comentários do editor `.env` ancorados nela. Falha se `from` não existe ou `to` já existe no escopo. Resposta: `Ok`.

```json
{"EnvKeyRename":{"project_id":"prj_…","service_id":null,"job_id":null,"from":"…","to":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `from` | `String` |
| `to` | `String` |

**Usado por:** GUI e web UI.

### EnvValueSet

Troca só o **valor** de uma env existente (do projeto, ou do serviço se `service_id` vier), na mesma posição da lista — edição "no lugar", sem reenviar a lista inteira como o `ProjectEnvSet`/`ServiceUpdate` (que são substituição total e perdem o que o cliente não conhece). `value` é `{"Plain":"…"}` ou `{"Secret":"NOME"}`; um `Secret` precisa existir no escopo (do serviço ou, caindo para ele, do projeto). Falha se a chave não existe, se o valor é a máscara `***` (cópia de uma tela que escondeu o segredo) ou se o secret não existe. Resposta: `Ok`.

```json
{"EnvValueSet":{"project_id":"prj_…","service_id":null,"job_id":null,"key":"…","value":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `key` | `String` |
| `value` | `EnvVarValue` |

**Usado por:** GUI e web UI.

### SecretRename

Renomeia um **secret** (do projeto, ou do serviço se `service_id` vier) e atualiza, na mesma transação, toda env `Secret(from)` que resolvia para ele. O valor cifrado não é lido. Falha se `from` não existe ou `to` já existe no escopo. Resposta: `Ok`.

```json
{"SecretRename":{"project_id":"prj_…","service_id":null,"job_id":null,"from":"…","to":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `job_id` | `Option<String>`<br />Escopo de **job** (`Some` = secret/env daquele job; exige `service_id: None`). Na resolução de um secret do job vale o do job, depois o do serviço gatilho, depois o do projeto. |
| `from` | `String` |
| `to` | `String` |

**Usado por:** GUI e web UI.

### SecretsPublicKey

A chave pública `age` deste daemon (`age1…`), para onde outro daemon sela um secret. Resposta: `SecretsPublicKey`.

```json
"SecretsPublicKey"
```

**Usado por:** GUI.

### SecretSealedExport

Decifra um secret aqui e o sela **só** para `recipient_public_key`. Interno da rede de servidores (o `RemoteSecretCopy` de outro daemon chama): exige a chave mestra (ou a única) e fica fora do agente e do `RemoteRpc`. Resposta: `SecretSealed`.

```json
{"SecretSealedExport":{"project_id":"prj_…","service_id":null,"name":"…","recipient_public_key":"…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `name` | `String` |
| `recipient_public_key` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

### SecretSealedSet

Recebe um envelope selado para a identidade deste daemon e o grava como secret. Interno da rede de servidores. Resposta: `SecretGenerated` (nome, gravou?, tamanho, impressão digital).

```json
{"SecretSealedSet":{"project_id":"prj_…","service_id":null,"name":"…","envelope":"…","on_exists":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `service_id` | `Option<String>` |
| `name` | `String` |
| `envelope` | `String` |
| `on_exists` | `SecretOnExists` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Infra (baixar)

### InfraDownload

Baixa a infra: os mesmos arquivos que o `state_git` grava no repositório (`settings.yml`, `providers.yml`, `projects/<id>/project.yml`…), com os segredos como `ENC[age:…]`. Resposta: `InfraFiles`. **Recusado** enquanto houver valor em claro que travaria o commit no git (ver `InfraAudit`): o download não pode vazar o que o git não aceitaria.

```json
"InfraDownload"
```

**Usado por:** GUI e web UI.

## Copiar serviço entre servidores

### ServiceExportPlan

O que dá para levar do serviço: suas variáveis e as do projeto (com a sugestão de pré-marcação). Nunca devolve valores. Resposta: `ServiceExportPlan`.

```json
{"ServiceExportPlan":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ServiceExport

Gera o pacote (YAML) do serviço. `project_env_keys` são as variáveis do projeto marcadas pelo usuário (as demais não entram no arquivo); `include_values: false` leva só os nomes (`${CHAVE}`). Resposta: `ServiceBundleYaml`.

```json
{"ServiceExport":{"service_id":"svc_…","include_values":false,"project_env_keys":[]}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `include_values` | `bool` |
| `project_env_keys` | `Vec<String>` |

**Usado por:** GUI e web UI.

### ServiceImport

Cria UM serviço novo a partir de um pacote, sem sobrescrever nada. `dry_run` só devolve o relatório. Resposta: `ServiceImportReport`.

```json
{"ServiceImport":{…}}
```

O valor é um `ServiceImportReq`.

**Usado por:** GUI e web UI.

## Pacote de serviço (copiar um serviço entre servidores)

### ServiceDataPlan

Dados do serviço (volumes): o que um export levaria. Só olha, não muda nada. Os bytes vão por `GET /api/services/<id>/data/export` e `POST /api/services/<id>/data/import`. Resposta: `ServiceDataPlan`.

```json
{"ServiceDataPlan":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ServicePortSuggestions

Portas do container que o serviço provavelmente tem (o que o container escuta, o que a imagem e o compose declaram, e uma tabela por produto), para sugerir ao configurar as portas TCP. Só olha. Resposta: `ServicePortSuggestions`.

```json
{"ServicePortSuggestions":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** web UI.

### BackupDestinationGet

O destino S3 dos backups de dados (sem a chave secreta). Resposta: `BackupDestination`.

```json
"BackupDestinationGet"
```

**Usado por:** GUI e web UI.

### BackupDestinationSet

Grava o destino S3. `secret_key: None` mantém a chave já gravada. Confere os campos, mas não conecta (use `BackupDestinationTest`). Resposta: `BackupDestination`.

```json
{"BackupDestinationSet":{"destination":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `destination` | `BackupDestination` |

**Usado por:** GUI e web UI.

### BackupDestinationClear

Apaga o destino gravado (os backups já enviados ficam no S3). Resposta: `Ok`.

```json
"BackupDestinationClear"
```

**Usado por:** GUI e web UI.

### BackupDestinationTest

Testa a conexão: grava, lê e apaga um objeto pequeno. `destination: None` testa o gravado; com valor, testa o rascunho da tela (e `secret_key: None` usa a chave gravada). Resposta: `Ok`.

```json
{"BackupDestinationTest":{"destination":null}}
```

| Campo | Tipo |
|---|---|
| `destination` | `Option<BackupDestination>` |

**Usado por:** GUI e web UI.

### NotificationList

As notificações, da mais nova para a mais antiga, com a situação de cada e-mail. `before`: o id da última já recebida (página seguinte). Resposta: `Notifications`.

```json
{"NotificationList":{"unread_only":false,"before":null,"limit":20}}
```

| Campo | Tipo |
|---|---|
| `unread_only` | `bool` |
| `before` | `Option<String>` |
| `limit` | `u32` |

**Usado por:** GUI e web UI.

### NotificationMarkRead

"Entendi": marca como lidas, para todos os clientes. Resposta: `Ok`.

```json
{"NotificationMarkRead":{"ids":[]}}
```

| Campo | Tipo |
|---|---|
| `ids` | `Vec<String>` |

**Usado por:** GUI e web UI.

### NotificationMarkAllRead

Marca todas como lidas. Resposta: `Ok`.

```json
"NotificationMarkAllRead"
```

**Usado por:** GUI e web UI.

### NotificationEmailRetry

"Reenviar": devolve à fila os e-mails da notificação que falharam. Resposta: `Ok`.

```json
{"NotificationEmailRetry":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### ReminderList

Os lembretes com o próximo vencimento e os próximos avisos já calculados. Resposta: `Reminders`.

```json
"ReminderList"
```

**Usado por:** GUI e web UI.

### ReminderPreview

As datas dos avisos e o e-mail montado, sem gravar. `template`: um modelo ainda em edição. Resposta: `ReminderPreview`.

```json
{"ReminderPreview":{"reminder":"{…}","template":null}}
```

| Campo | Tipo |
|---|---|
| `reminder` | `ReminderInput` |
| `template` | `Option<NotificationTemplate>` |

**Usado por:** GUI e web UI.

### ReminderCalendar

O lembrete como arquivo de calendário (`.ics`). Resposta: `ReminderCalendar`.

```json
{"ReminderCalendar":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### ReminderCreate

Cria um lembrete. Resposta: `Reminder`.

```json
{"ReminderCreate":{"reminder":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `reminder` | `ReminderInput` |

**Usado por:** web UI.

### ReminderUpdate

Troca o cadastro inteiro do lembrete. Mudar a data recomeça os avisos. Resposta: `Reminder`.

```json
{"ReminderUpdate":{"id":"…","reminder":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `reminder` | `ReminderInput` |

**Usado por:** web UI.

### ReminderDelete

Apaga o lembrete e cancela os avisos dele. Resposta: `Ok`.

```json
{"ReminderDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### ReminderMarkHandled

"Resolvido": encerra o vencimento `due_at` e cancela os avisos que faltavam dele; se repete, passa a valer o próximo. Resposta: `Reminder`.

```json
{"ReminderMarkHandled":{"id":"…","due_at":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `due_at` | `chrono::DateTime<chrono::FixedOffset>` |

**Usado por:** GUI e web UI.

### NotificationTemplateList

Os modelos de e-mail; o primeiro é o padrão, com id vazio. Resposta: `NotificationTemplates`.

```json
"NotificationTemplateList"
```

**Usado por:** GUI e web UI.

### NotificationTemplateSave

Cria (id vazio) ou altera um modelo. Resposta: `NotificationTemplate`.

```json
{"NotificationTemplateSave":{"template":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `template` | `NotificationTemplate` |

**Usado por:** web UI.

### NotificationTemplateDelete

Recusa um modelo em uso. Resposta: `Ok`.

```json
{"NotificationTemplateDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### EmailSettingsGet

O servidor de e-mail (**sem** a senha), os destinatários e o último teste. Resposta: `EmailSettings`.

```json
"EmailSettingsGet"
```

**Usado por:** GUI e web UI.

### EmailSettingsSet

Grava o servidor de e-mail. `password: None` mantém a senha gravada. Resposta: `EmailSettings`.

```json
{"EmailSettingsSet":{"settings":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `settings` | `EmailSettings` |

**Usado por:** web UI.

### EmailSettingsTest

Conecta e faz login; com `recipient_id`, manda um e-mail de teste. `settings: None` testa o gravado; com valor, o rascunho da tela. Resposta: `Ok`.

```json
{"EmailSettingsTest":{"settings":null,"recipient_id":null}}
```

| Campo | Tipo |
|---|---|
| `settings` | `Option<EmailSettings>` |
| `recipient_id` | `Option<String>` |

**Usado por:** web UI.

### EmailSettingsClear

Apaga o servidor de e-mail (destinatários e lembretes ficam). Resposta: `EmailSettings`.

```json
"EmailSettingsClear"
```

**Usado por:** GUI e web UI.

### EmailRecipientSave

Cria (id vazio) ou altera um destinatário. Resposta: `EmailRecipient`.

```json
{"EmailRecipientSave":{"recipient":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `recipient` | `EmailRecipient` |

**Usado por:** web UI.

### EmailRecipientDelete

Recusa um destinatário em uso por um lembrete. Resposta: `Ok`.

```json
{"EmailRecipientDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** web UI.

### ServiceBackupList

Os backups de dados de um serviço no S3 e a última operação. Resposta: `ServiceBackups`.

```json
{"ServiceBackupList":{"service_id":"svc_…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |

**Usado por:** GUI e web UI.

### ServiceBackupNow

Faz o backup dos dados do serviço para o S3 **em segundo plano** (volumes e bancos, cifrado com a chave de recuperação). Responde `Ok` assim que começa; o andamento e o resultado vêm em `ServiceBackupList(.last_run)`. `stop`: parar o serviço durante a cópia de volume (padrão `true`; banco não para). `keep`: depois de enviar, manter só os `keep` mais novos.

```json
{"ServiceBackupNow":{"service_id":"svc_…","stop":false,"keep":null}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `stop` | `bool` |
| `keep` | `Option<u32>` |

**Usado por:** web UI.

### ServiceBackupRestore

Restaura um backup do S3 **substituindo** os dados atuais do serviço, em segundo plano (o mesmo caminho e a mesma rede de segurança da importação). Exige `confirm: true`. Resposta: `Ok`.

```json
{"ServiceBackupRestore":{"service_id":"svc_…","key":"…","confirm":false}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `key` | `String` |
| `confirm` | `bool` |

**Usado por:** web UI.

### ServiceBackupDelete

Apaga um backup do S3. Resposta: `Ok`.

```json
{"ServiceBackupDelete":{"service_id":"svc_…","key":"…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `key` | `String` |

**Usado por:** web UI.

### ServiceBackupPolicySet

Grava (ou, com `None`, apaga) a política de backup automático do serviço. Ligar exige o destino S3 configurado e a chave de recuperação. Resposta: `ServiceBackups` (já com a política e o próximo disparo).

```json
{"ServiceBackupPolicySet":{"service_id":"svc_…","policy":null}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `policy` | `Option<BackupPolicy>` |

**Usado por:** web UI.

### ServerRecoverStart

**Recuperar este servidor** (passo 1): num servidor **limpo**, traz a infra do repositório git e recifra os segredos para este servidor, **sem** mexer nos dados nem subir nada. A chave privada de recuperação fica só na memória (até `ServerRecoverRun`, `ServerRecoverCancel` ou 1 hora). Resposta: `ServerRecover` (`phase: "ready"`, com o que foi achado e os backups por serviço).

```json
{"ServerRecoverStart":{"remote":"…","token":"…","branch":null,"recovery_key":"…"}}
```

| Campo | Tipo |
|---|---|
| `remote` | `String`<br />Endereço do repositório da infra: `https://…`, `file://…` ou um caminho absoluto. |
| `token` | `String`<br />Token de acesso ao repositório (vira um provider git deste servidor). Dispensável num remoto local (`file://…` ou caminho absoluto). |
| `branch` | `Option<String>` |
| `recovery_key` | `String`<br />A chave privada de recuperação (`AGE-SECRET-KEY-1…`). |

**Usado por:** web UI.

### ServerRecoverStatus

Em que ponto a recuperação está. Resposta: `ServerRecover`.

```json
"ServerRecoverStatus"
```

**Usado por:** GUI e web UI.

### ServerRecoverRun

Recuperação (passo 2): restaura os dados e sobe cada serviço na ordem das dependências (volumes antes de subir, bancos depois). Em segundo plano; acompanhe por `ServerRecoverStatus`. Resposta: `Ok`.

```json
"ServerRecoverRun"
```

**Usado por:** GUI e web UI.

### ServerRecoverCancel

Desiste: esquece a chave de recuperação da memória. A infra restaurada continua no servidor. Resposta: `ServerRecover`.

```json
"ServerRecoverCancel"
```

**Usado por:** GUI e web UI.

### RecoveryKeyStatus

A chave **pública** de recuperação deste servidor (`[secrets] recovery_recipient`), se houver. Nunca devolve a privada. Resposta: `RecoveryKey`. Plano: `docs/arquivo/plano-chave-de-recuperacao.md`.

```json
"RecoveryKeyStatus"
```

**Usado por:** GUI e web UI.

### RecoveryKeyGenerate

**Gera** a chave de recuperação: grava só a pública no `config.toml` e devolve a privada **uma única vez** (o servidor não a guarda; quem chama deve baixá-la na hora). Já havendo chave, recusa — a não ser com `replace: true` (a antiga deixa de cifrar o que for exportado daí em diante). Resposta: `RecoveryKeyGenerated`. A privada sai num **arquivo de recuperação** (`.rpkit`, `features::data_backup::recovery_kit`) junto com o que a tela Recuperar pede: `infra_remote` (obrigatório), `infra_branch` (opcional) e o token da conta Git `provider_id` (obrigatório para `https://`; o token só entra se a URL for do host da conta). Tudo é conferido **antes** de gerar: um erro aqui não troca a chave. Plano: `docs/arquivo/plano-arquivo-de-recuperacao.md`.

```json
{"RecoveryKeyGenerate":{"replace":false,"infra_remote":"…","infra_branch":null,"provider_id":null}}
```

| Campo | Tipo |
|---|---|
| `replace` | `bool` |
| `infra_remote` | `String` |
| `infra_branch` | `Option<String>` |
| `provider_id` | `Option<String>` |

**Usado por:** web UI.

## Jobs

### JobCreate

```json
{"JobCreate":{"project_id":"prj_…","trigger_service_id":"svc_…","name":"…","description":null,"compose":"…","git_source":null,"main_service":"…","env_vars":[],"env_comments":[],"recurrence":null}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |
| `trigger_service_id` | `String`<br />`""` = sem serviço gatilho. `null` e chave ausente valem o mesmo (o job guarda `None` de qualquer jeito, e o `JobList` devolve `null`: o agente reenviava o que leu). |
| `name` | `String` |
| `description` | `Option<String>`<br />Para que o job serve (até 4000 caracteres; a primeira linha é o resumo). |
| `compose` | `String` |
| `git_source` | `Option<JobGitSource>`<br />`Some` = clona esse repo a cada execução em vez de usar `compose` (cliente manda `compose: ""` nesse caso). `#[serde(default)]`: os clientes só incluem esta chave no modo Git (Luau/JS table constructor com valor Lua/JS `nil`/`undefined` não gera a chave). |
| `main_service` | `String` |
| `env_vars` | `Vec<EnvVar>` |
| `env_comments` | `Vec<EnvComment>` |
| `recurrence` | `Option<Recurrence>` |

**Usado por:** GUI e web UI.

### JobUpdate

```json
{"JobUpdate":{"id":"…","name":"…","description":null,"compose":"…","git_source":null,"main_service":"…","env_vars":[],"env_comments":[],"enabled":false,"recurrence":null}}
```

| Campo | Tipo |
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

**Usado por:** GUI e web UI.

### JobDelete

```json
{"JobDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### JobDescriptionSet

Troca só a descrição do job (`""` apaga), sem reenviar o resto. Resposta: `Job`.

```json
{"JobDescriptionSet":{"job_id":"…","description":"…"}}
```

| Campo | Tipo |
|---|---|
| `job_id` | `String` |
| `description` | `String` |

**Usado por:** GUI e web UI.

### JobRename

Troca só o nome do job, sem reenviar o resto nem mexer no agendamento. Resposta: `Job`.

```json
{"JobRename":{"job_id":"…","name":"…"}}
```

| Campo | Tipo |
|---|---|
| `job_id` | `String` |
| `name` | `String` |

**Usado por:** GUI e web UI.

### JobList

Jobs de um único projeto (aba "Jobs" do projeto).

```json
{"JobList":{"project_id":"prj_…"}}
```

| Campo | Tipo |
|---|---|
| `project_id` | `String` |

**Usado por:** GUI.

### JobListAll

Todos os jobs, de todos os projetos (tela global da sidebar "Jobs").

```json
"JobListAll"
```

**Usado por:** GUI.

### JobRunNow

Dispara o job imediatamente, fora do agendamento.

```json
{"JobRunNow":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### JobRunCancel

Cancela um `job_run` em andamento: mata o processo `docker compose up` de verdade (não só a task) — ver `AppState::active_jobs`. Erro `NotFound` se o run já não estiver mais registrado como em execução (terminou, ou o id nunca existiu).

```json
{"JobRunCancel":{"job_run_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `job_run_id` | `String` |

**Usado por:** GUI e web UI.

### JobRunHistory

```json
{"JobRunHistory":{"job_id":"…","limit":20}}
```

| Campo | Tipo |
|---|---|
| `job_id` | `String` |
| `limit` | `usize` |

**Usado por:** GUI e web UI.

### GetJobLogs

```json
{"GetJobLogs":{"job_run_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `job_run_id` | `String` |

**Usado por:** GUI e web UI.

### JobWarmStatus

Fonte única da verdade de "este job está quente?": confere se as imagens e o cache de build dele ainda estão no host. Resposta: `JobWarmStatus`.

```json
{"JobWarmStatus":{"job_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `job_id` | `String` |

**Usado por:** GUI.

### JobWarm

Aquece o job (baixa as imagens que faltam e popula o cache de build) sem executá-lo. Já quente: não faz nada e avisa. Senão a vaga única da fila é disputada em segundo plano e o fim chega em `Event::JobWarmChanged`. `force = true` **reconstrói do zero** mesmo com o job quente: rebaixa as imagens de registry e roda o build sem cache (`--no-cache --pull`), para pegar imagem base nova ou refazer um `RUN` que buscou algo externo. Ausente no JSON (clientes antigos) vale `false`. Resposta: `JobWarmRequested`.

```json
{"JobWarm":{"job_id":"…","force":false}}
```

| Campo | Tipo |
|---|---|
| `job_id` | `String` |
| `force` | `bool` |

**Usado por:** GUI e web UI.

## Jobs (tarefas one-shot via docker-compose, agendadas ou manuais)

### ServiceWarmStatusList

O status de aquecimento (`ServiceWarmStatus`) de todos os serviços com fonte Git ou zip. Resposta: `ServiceWarmStatuses`.

```json
"ServiceWarmStatusList"
```

**Usado por:** GUI.

### ServiceWarm

Aquece o serviço: constrói a imagem dele na vaga única da fila, para o próximo deploy achar o cache quente. Já quente: não faz nada e avisa (a menos que `force`, que reconstrói sem cache). O fim chega em `Event::ServiceWarmChanged`. Resposta: `ServiceWarmRequested`.

```json
{"ServiceWarm":{"service_id":"svc_…","force":false}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `force` | `bool` |

**Usado por:** web UI.

## Docker

### PruneContainers

```json
"PruneContainers"
```

**Usado por:** GUI e web UI.

### PruneVolumes

`all=true` remove volumes mesmo que não sejam anônimos (equivalente ao `docker volume prune --all`); `false` é o padrão do Docker.

```json
{"PruneVolumes":{"all":false}}
```

| Campo | Tipo |
|---|---|
| `all` | `bool` |

**Usado por:** GUI e web UI.

### PruneImages

`all=true` remove toda imagem sem uso, não só as dangling/untagged (equivalente ao `docker image prune -a`); `false` é o padrão do Docker.

```json
{"PruneImages":{"all":false}}
```

| Campo | Tipo |
|---|---|
| `all` | `bool` |

**Usado por:** GUI e web UI.

### PruneBuildCache

```json
"PruneBuildCache"
```

**Usado por:** GUI e web UI.

### PruneNetworks

```json
"PruneNetworks"
```

**Usado por:** GUI e web UI.

### RemoveContainer

```json
{"RemoveContainer":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### RemoveImage

```json
{"RemoveImage":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### RemoveVolume

```json
{"RemoveVolume":{"name":"…"}}
```

| Campo | Tipo |
|---|---|
| `name` | `String` |

**Usado por:** GUI e web UI.

### RemoveNetwork

```json
{"RemoveNetwork":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### StopAllManaged

Stops every container labeled `rustploy.managed=true`, regardless of what the DB's service status currently says (more robust than looping over `Service` rows one `ServiceStop` at a time — see `Command::ServiceStop`). Scoped to rustploy's own containers; never touches unrelated containers on the same Docker host.

```json
"StopAllManaged"
```

**Usado por:** GUI e web UI.

## Limpeza automática (agendada) dos recursos acima

### RuntimeCleanupConfigGet

```json
"RuntimeCleanupConfigGet"
```

**Usado por:** GUI e web UI.

### RuntimeCleanupConfigSet

```json
{"RuntimeCleanupConfigSet":{"config":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `config` | `RuntimeCleanupConfig` |

**Usado por:** GUI e web UI.

### RuntimeCleanupRunNow

```json
"RuntimeCleanupRunNow"
```

**Usado por:** GUI e web UI.

### WarmAfterCleanupTargets

Os serviços (com build) e jobs que a limpeza pode aquecer em seguida, com a escolha de cada um. Resposta: `WarmAfterCleanupTargets`.

```json
"WarmAfterCleanupTargets"
```

**Usado por:** GUI e web UI.

### WarmAfterCleanupChoiceSet

Escolhe se `id` (serviço ou job) é aquecido depois da limpeza. Escolher o padrão apaga a escolha. Resposta: `WarmAfterCleanupTargets`, já atualizada.

```json
{"WarmAfterCleanupChoiceSet":{"id":"…","warm":false}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `warm` | `bool` |

**Usado por:** GUI e web UI.

## Docker inventory (every image/volume/network on the host, not just

### RuntimeImages

```json
"RuntimeImages"
```

**Usado por:** GUI.

### RuntimeVolumes

```json
"RuntimeVolumes"
```

**Usado por:** GUI.

### RuntimeNetworks

```json
"RuntimeNetworks"
```

**Usado por:** GUI.

### RuntimeContainers

Todo container do host (rodando + parado), para a sub-aba Containers.

```json
"RuntimeContainers"
```

**Usado por:** GUI.

## Remoção INDIVIDUAL de um recurso Docker (o par por-item dos `Prune*`)

### VolumeList

A tela **Volumes**: cada volume com o dono, o órfão, o backup e **quem monta** (serviço e caminho; `borrowed` = externo num Compose). Resposta: `Volumes`.

```json
"VolumeList"
```

**Usado por:** GUI e web UI.

### ComposeInsertExternalVolume

Insere no texto de um Compose a declaração `external: true` de um volume que já existe, sem reformatar o resto, e devolve a chave a usar na montagem (`- chave:/caminho`). Não grava nada: quem chama põe o texto no editor. Resposta: `ComposeWithVolume`.

```json
{"ComposeInsertExternalVolume":{"content":"…","volume_name":"…"}}
```

| Campo | Tipo |
|---|---|
| `content` | `String` |
| `volume_name` | `String` |

**Usado por:** web UI.

## Ingress

### IngressRoutes

Lê a tabela de rotas do ingress (domínios + portas). Diagnóstico de 502: a rota existe? para qual `ip:porta` ela aponta?

```json
"IngressRoutes"
```

**Usado por:** GUI.

### IngressReconcile

Recalcula as rotas a partir dos containers que realmente existem no Docker, sem redeployar. `service_id = None` varre todos os serviços. É o mesmo caminho do reconcile de boot, exposto sob demanda.

```json
{"IngressReconcile":{"service_id":null}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `Option<String>` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Ingress proxy

### RouteList

As rotas próprias (domínio → caminhos de serviços, redirect, senha), de todos os projetos. A senha nunca volta (`basic_auth.password` vem `None`). Resposta: `Routes`.

```json
"RouteList"
```

**Usado por:** GUI e web UI.

### RouteSave

Cria (`id` vazio) ou atualiza uma rota. `basic_auth.password`: a senha em claro, ou `None` para manter a gravada. Um domínio não pode estar numa rota e num serviço ao mesmo tempo. Resposta: `Route`.

```json
{"RouteSave":{"route":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `route` | `Route` |

**Usado por:** GUI e web UI.

### RouteDelete

Apaga uma rota (o domínio passa a responder 404). Resposta: `Ok`.

```json
{"RouteDelete":{"route_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `route_id` | `String` |

**Usado por:** GUI e web UI.

## Backup de variáveis

### EnvBackupList

Lista os snapshots disponíveis (retorna Vec&lt;String&gt; com nomes de ficheiro).

```json
"EnvBackupList"
```

**Usado por:** GUI.

### EnvBackupRestore

Restaura o snapshot com o nome dado (caminho relativo ao backup_dir).

```json
{"EnvBackupRestore":{"snapshot":"…"}}
```

| Campo | Tipo |
|---|---|
| `snapshot` | `String` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Fila de deploys

### DeployEngineStatus

```json
"DeployEngineStatus"
```

**Usado por:** GUI.

### DeployQueuePromote

Move um deploy enfileirado para o início da fila ("furar fila"). Sem efeito se o id não estiver na fila (ex.: já rodando/terminado). Resposta: `Ok`.

```json
{"DeployQueuePromote":{"deployment_id":"dep_…"}}
```

| Campo | Tipo |
|---|---|
| `deployment_id` | `String` |

**Usado por:** GUI e web UI.

### DeployQueueReorder

Reordena a fila para exatamente a ordem dada (ids de deployment). Ids ausentes/desconhecidos são ignorados; enfileirados omitidos ficam ao fim preservando a ordem relativa. Usado pelo drag-and-drop da GUI. Resposta: `Ok`.

```json
{"DeployQueueReorder":{"order":[]}}
```

| Campo | Tipo |
|---|---|
| `order` | `Vec<String>` |

**Usado por:** GUI e web UI.

### DeployQueuePause

Pausa (`true`) ou retoma (`false`) a fila global. Pausada, o worker não puxa o próximo deploy; o que já estiver rodando segue até o fim. Resposta: `Ok`.

```json
{"DeployQueuePause":{"paused":false}}
```

| Campo | Tipo |
|---|---|
| `paused` | `bool` |

**Usado por:** GUI e web UI.

## Infraestrutura

### CheckUpdate

Pergunta ao GitHub se há release mais nova que o daemon. Só leitura: não instala nada. O resultado fica em cache no daemon (o GitHub limita a API anônima a 60 req/h por IP); `force` ignora o cache, mas o daemon ainda espaça consultas forçadas em ~1 min. Resposta: `UpdateInfo` (ou `Err` com `UpdateCheckFailed` se o GitHub não responder).

```json
{"CheckUpdate":{"force":false}}
```

| Campo | Tipo |
|---|---|
| `force` | `bool` |

**Usado por:** GUI e web UI.

### ApplyUpdate

Atualiza o daemon para a última release **estável** (a que o `CheckUpdate` vê): baixa o pacote e a assinatura, tira um snapshot do banco e pede a instalação ao helper root, que só instala o que estiver assinado. O daemon reinicia no meio; acompanhe com `UpdateStatus`. Recusa se há deploy em andamento ou na fila, a menos que `allow_active_deploys`. O agente MCP só pode usar se `[update] allow_agent_apply = true`. Resposta: `Ok`.

```json
{"ApplyUpdate":{"allow_active_deploys":false}}
```

| Campo | Tipo |
|---|---|
| `allow_active_deploys` | `bool` |

**Usado por:** web UI.

### UpdateStatus

Estado da atualização em curso, ou o resultado da última. Resposta: `UpdateProgress`.

```json
"UpdateStatus"
```

**Usado por:** GUI e web UI.

### UpdateRollback

Volta os binários para os do backup da última atualização (o único caminho que aceita uma versão menor). Mesma trava do agente MCP que `ApplyUpdate`. Resposta: `Ok`.

```json
"UpdateRollback"
```

**Usado por:** GUI e web UI.

### ApplyAppUpdate

Atualiza o **app desktop** (`rustploy-gui`) desta máquina para o da última release, pelo helper root do daemon (sem a senha do `pkexec`). Recusa se o app não está instalado aqui ou já está na versão mais nova. Espera a instalação terminar. Mesma trava do agente MCP que `ApplyUpdate`. O app aberto segue na versão antiga até ser reaberto. Resposta: `AppUpdated`.

```json
"ApplyAppUpdate"
```

**Usado por:** GUI.

## Provedores Git

### GitProviderList

```json
"GitProviderList"
```

**Usado por:** GUI e web UI.

### GitProviderCreate

```json
{"GitProviderCreate":{"kind":"{…}","name":"…","base_url":"…","auth_mode":"{…}","oauth_client_id":null,"oauth_client_secret":null,"pat":null}}
```

| Campo | Tipo |
|---|---|
| `kind` | `GitProviderKind` |
| `name` | `String` |
| `base_url` | `String` |
| `auth_mode` | `GitAuthMode` |
| `oauth_client_id` | `Option<String>` |
| `oauth_client_secret` | `Option<String>` |
| `pat` | `Option<String>`<br />Personal Access Token, when `auth_mode == Pat`. |

**Usado por:** GUI e web UI.

### GitProviderDelete

Remove uma conta git. **Recusa** (`InUse`, com a lista) enquanto algum serviço ou job ainda aponta para ela — sem a conta eles não conseguem mais clonar —, a menos que `force` seja `true`. Os clientes avisam o usuário antes e só então mandam `force`. Resposta: `Ok`.

```json
{"GitProviderDelete":{"id":"…","force":false}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |
| `force` | `bool` |

**Usado por:** web UI.

### GitOAuthStart

Returns the Gitea authorization URL for the client to open in a browser.

```json
{"GitOAuthStart":{"provider_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `provider_id` | `String` |

**Usado por:** GUI e web UI.

### GitRepoList

```json
{"GitRepoList":{"provider_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `provider_id` | `String` |

**Usado por:** web UI.

### GitBranchList

```json
{"GitBranchList":{"provider_id":"…","repo_full_name":"…"}}
```

| Campo | Tipo |
|---|---|
| `provider_id` | `String` |
| `repo_full_name` | `String` |

**Usado por:** web UI.

### GitRepoRefList

Os repositórios em uso por serviços e jobs e se cada um está referenciado por ID. Só consulta.

```json
"GitRepoRefList"
```

**Usado por:** GUI.

### GitRepoRefPin

Grava os IDs conferidos. Não redeploya nem reinicia nada.

```json
{"GitRepoRefPin":{"pins":[]}}
```

| Campo | Tipo |
|---|---|
| `pins` | `Vec<GitRepoPin>` |

**Usado por:** só pela API e pelo MCP (nenhuma tela).

## Assistente e templates

### WizardCatalog

```json
{"WizardCatalog":{"search":"…"}}
```

| Campo | Tipo |
|---|---|
| `search` | `String` |

**Usado por:** GUI e web UI.

### WizardCreate

```json
{"WizardCreate":{…}}
```

O valor é um `WizardCreateReq`.

**Usado por:** GUI e web UI.

## Registry embutido

### RegistryStatus

```json
"RegistryStatus"
```

**Usado por:** GUI.

### RegistryRepoList

```json
"RegistryRepoList"
```

**Usado por:** GUI.

### RegistryTagList

```json
{"RegistryTagList":{"repo":"…"}}
```

| Campo | Tipo |
|---|---|
| `repo` | `String` |

**Usado por:** GUI e web UI.

### RegistryTagDelete

Remove a tag; se outra tag apontar pro mesmo digest (mesmo manifest), ela também é removida — mesma semântica do DELETE da OCI spec (por digest, não por tag).

```json
{"RegistryTagDelete":{"repo":"…","tag":"…"}}
```

| Campo | Tipo |
|---|---|
| `repo` | `String` |
| `tag` | `String` |

**Usado por:** GUI e web UI.

### RegistryRepoDelete

```json
{"RegistryRepoDelete":{"repo":"…"}}
```

| Campo | Tipo |
|---|---|
| `repo` | `String` |

**Usado por:** GUI e web UI.

### RegistryGc

Garbage collection do registry: remove manifests pendurados (sem tag e não referenciados por nenhum index), blobs órfãos (metadados + arquivos do CAS) e uploads abandonados há mais de 24 h. Resposta: `RegistryGcResult`.

```json
"RegistryGc"
```

**Usado por:** GUI e web UI.

### RegistryRetentionSet

Grava a política de retenção de tags (ligar/desligar e quantas manter). A leitura vem em `RegistryStatus(.retention)`. Resposta: `Ok`.

```json
{"RegistryRetentionSet":{"config":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `config` | `crate::domain::RegistryRetentionConfig` |

**Usado por:** GUI e web UI.

### RegistryTokenCreate

Cria um token de acesso (Basic auth) — `scope` é `"pull"` ou `"push"`. Resposta traz o segredo em texto plano UMA ÚNICA VEZ.

```json
{"RegistryTokenCreate":{"name":"…","scope":"…"}}
```

| Campo | Tipo |
|---|---|
| `name` | `String` |
| `scope` | `String` |

**Usado por:** GUI e web UI.

### RegistryTokenList

```json
"RegistryTokenList"
```

**Usado por:** GUI e web UI.

### RegistryTokenRevoke

```json
{"RegistryTokenRevoke":{"name":"…"}}
```

| Campo | Tipo |
|---|---|
| `name` | `String` |

**Usado por:** GUI e web UI.

## ── Rede de servidores (docs/plano-rede-entre-servidores.md) ──

### RemoteServerList

Os servidores rustploy remotos cadastrados **neste daemon**, sem credencial. Resposta: `RemoteServers`.

```json
"RemoteServerList"
```

**Usado por:** GUI e web UI.

### RemoteServerSave

Cadastra (sem `id`) ou atualiza (com `id`) um servidor remoto. `access_key` é o token de conexão do remoto (`base64(host:porta::token)`); só o token da API é guardado, cifrado. Atualizar sem `access_key` mantém o token e o endereço (só renomeia). `scheme` vazio = tenta `https` e, se não houver resposta, `http` — e grava o que respondeu. Cadastrar testa a conexão antes de gravar: token recusado não é gravado. Resposta: `RemoteServer`.

```json
{"RemoteServerSave":{"id":null,"name":null,"access_key":null,"scheme":null}}
```

| Campo | Tipo |
|---|---|
| `id` | `Option<String>` |
| `name` | `Option<String>` |
| `access_key` | `Option<String>` |
| `scheme` | `Option<RemoteServerScheme>` |

**Usado por:** GUI e web UI.

### RemoteServerDelete

Remove o cadastro. Não altera nada no servidor remoto; os remote links que apontavam para ele continuam entregando o que gravaram. Resposta: `Ok`.

```json
{"RemoteServerDelete":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### RemoteServerTest

Conecta, confere o token, lê a versão e a chave pública de secrets do remoto e grava o resultado. Resposta: `RemoteServer` (com `last_status`).

```json
{"RemoteServerTest":{"id":"…"}}
```

| Campo | Tipo |
|---|---|
| `id` | `String` |

**Usado por:** GUI e web UI.

### RemoteRpc

Executa um `Command` **no servidor remoto**, com o token cadastrado. Só passa o que está na lista permitida (leitura, criar/alterar/importar serviço, gerar secret, deploy); revelar secret, apagar e restaurar ficam sempre fora. A resposta é a do remoto, como ele a deu.

```json
{"RemoteRpc":{"remote_server_id":"…","command":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `remote_server_id` | `String` |
| `command` | `Box<Command>` |

**Usado por:** GUI e web UI.

### RemoteSecretCopy

Copia um secret de um servidor para outro **sem o valor passar por cliente nenhum**: a origem sela para a chave pública do destino, o destino abre e grava, e as duas impressões digitais são conferidas. Cada ponta é este daemon (`remote_server_id` vazio) ou um remoto cadastrado. `generate_if_missing` sorteia o secret na origem antes (com `kind`). Resposta: `RemoteSecretCopied`.

```json
{"RemoteSecretCopy":{"source":"{…}","destination":"{…}","name":"…","destination_name":null,"generate_if_missing":false,"kind":"{…}","on_exists":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |
| `name` | `String` |
| `destination_name` | `Option<String>`<br />Nome no destino; vazio = o mesmo da origem. |
| `generate_if_missing` | `bool` |
| `kind` | `SecretKind` |
| `on_exists` | `SecretOnExists` |

**Usado por:** GUI e web UI.

### RemoteServiceSecretsCopy

Copia para o projeto `project_id` **daqui** todos os secrets que o serviço remoto usa (env `secret:NOME` e a chave dos remote links dele), selados como no `RemoteSecretCopy`. Vale o secret do serviço remoto, senão o do projeto remoto; aqui grava no escopo do projeto, que o serviço importado depois enxerga. `on_exists` padrão `Keep`: um que já exista aqui com outro valor fica como está e volta com erro. É o "Exportar para cá". Resposta: `RemoteServiceSecretsCopied`.

```json
{"RemoteServiceSecretsCopy":{"remote_server_id":"…","remote_service_id":"…","project_id":"prj_…","on_exists":null}}
```

| Campo | Tipo |
|---|---|
| `remote_server_id` | `String` |
| `remote_service_id` | `String` |
| `project_id` | `String` |
| `on_exists` | `Option<SecretOnExists>`<br />`None` = `Keep`. |

**Usado por:** GUI e web UI.

### RemoteEnvImportPlan

Prévia do "Importar de outro servidor": as variáveis (com valor) e os nomes dos secrets de `source` (um projeto ou um serviço de um servidor da Rede), cada um marcado com como está em `destination` (projeto ou serviço **daqui**). Não grava nada. Resposta: `RemoteEnvImportPlan`.

```json
{"RemoteEnvImportPlan":{"source":"{…}","destination":"{…}"}}
```

| Campo | Tipo |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |

**Usado por:** GUI e web UI.

### RemoteEnvImport

Traz de `source` para `destination` as variáveis `variables` e os secrets `secrets` (por nome). Os secrets vão selados como no `RemoteSecretCopy` (o valor não passa por cliente); as variáveis vão com o valor da origem. `on_exists`: `Keep` (padrão) deixa o que já existe aqui; `Replace` troca. Uma variável que aponta para um secret que não existe aqui falha sozinha (traga o secret junto). Resposta: `RemoteEnvImported`.

```json
{"RemoteEnvImport":{"source":"{…}","destination":"{…}","variables":[],"secrets":[],"on_exists":null}}
```

| Campo | Tipo |
|---|---|
| `source` | `RemoteSecretLocation` |
| `destination` | `RemoteSecretLocation` |
| `variables` | `Vec<String>` |
| `secrets` | `Vec<String>` |
| `on_exists` | `Option<SecretOnExists>`<br />`None` = `Keep`. |

**Usado por:** web UI.

### RemoteLinkPlan

O que `RemoteLinkSet` gravaria no serviço local `service_id`: endereços oferecidos pelo serviço remoto, variáveis entregues e se o secret local já existe. Não grava nada. Resposta: `RemoteLinkPlan`.

```json
{"RemoteLinkPlan":{"service_id":"svc_…","remote_server_id":"…","remote_project_id":"…","remote_service_id":"…","endpoint":null,"env_prefix":null,"env_names":"{…}","secret_name":null}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `remote_server_id` | `String` |
| `remote_project_id` | `String` |
| `remote_service_id` | `String` |
| `endpoint` | `Option<RemoteEndpoint>`<br />Vazio = o primeiro endereço oferecido (domínio HTTPS antes de porta). |
| `env_prefix` | `Option<String>` |
| `env_names` | `std::collections::BTreeMap<String, String>` |
| `secret_name` | `Option<String>`<br />Vazio = `<PREFIXO>_API_KEY`. |

**Usado por:** GUI e web UI.

### RemoteLinkSet

Grava (ou troca, pelo mesmo serviço remoto) um remote link no serviço local. Endereço `PlainHostPort` exige `allow_plain`. Não faz deploy. Resposta: `Service`.

```json
{"RemoteLinkSet":{"service_id":"svc_…","link":"{…}","allow_plain":false}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `link` | `RemoteLink` |
| `allow_plain` | `bool` |

**Usado por:** GUI e web UI.

### RemoteLinkDelete

Tira o remote link para `remote_service_id` do serviço local. Resposta: `Service`.

```json
{"RemoteLinkDelete":{"service_id":"svc_…","remote_server_id":"…","remote_service_id":"…"}}
```

| Campo | Tipo |
|---|---|
| `service_id` | `String` |
| `remote_server_id` | `String` |
| `remote_service_id` | `String` |

**Usado por:** GUI e web UI.
