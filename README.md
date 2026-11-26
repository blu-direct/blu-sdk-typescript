# @blu-direct/sdk

TypeScript SDK for the [blü API](https://docs.blu.direct).

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=@blu-direct/sdk&utm_campaign=typescript)
[![License: AGPL-3.0-only](https://img.shields.io/badge/LICENSE_//_AGPL--3.0--only-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://www.gnu.org/licenses/agpl-3.0.html)


<!-- Start Summary [summary] -->
## Summary

API do blü: Envie e receba mensagens no WhatsApp, gerencie contatos, funis, agentes de IA e campanhas.

A API do blü segue o modelo REST. Ela usa URLs previsíveis e orientadas a
recursos, recebe corpos de requisição em JSON, devolve respostas em JSON e
usa códigos de status, autenticação e métodos HTTP padrão.

## Vocabulário

A API usa os mesmos termos do WhatsApp. Um **número** é um número de
WhatsApp conectado à sua conta. Uma **conversa** liga um dos seus números a
um `wa_id` e reúne as **mensagens** trocadas entre eles. Um **contato** é
uma pessoa do CRM, única na conta mesmo quando conversa com vários dos seus
números. Uma **campanha** envia um modelo de mensagem aprovado para vários
destinatários.

## Tipos de plataforma

Um número usa a API do WhatsApp Cloud, da Meta (`cloud_api`), o WhatsApp
conectado por QR code (`qr`) ou os dois ao mesmo tempo (`coexistence`). O
campo `capabilities` do número informa o que ele permite, e a API devolve
um `whatsapp_error` com um `code` específico quando a requisição não segue
uma regra.

## Permissões

Cada chave de API tem permissões, e cada endpoint informa a que exige:

| Permissão | Permite |
| --- | --- |
| `phone_numbers:read` | Consultar os números e o risco de campanha deles. |
| `phone_numbers:write` | Renomear os números e escolher o agente, o fluxo e os atendentes de cada um. |
| `inbox:read` | Consultar conversas, mensagens, mídias, memórias e mensagens agendadas. |
| `inbox:write` | Abrir e atualizar conversas, enviar e apagar mensagens, enviar mídias. |
| `crm:read` | Consultar contatos, campos personalizados, funis e cards. |
| `crm:write` | Criar, alterar e excluir contatos, campos personalizados, funis e cards. |
| `agents:read` | Consultar agentes, simular respostas e gerar sugestões de instruções. |
| `agents:write` | Criar, alterar e excluir agentes. |
| `campaigns:read` | Consultar modelos de mensagem, campanhas e custos. |
| `campaigns:write` | Criar e excluir modelos e preparar campanhas. |
| `campaigns:send` | Iniciar campanhas, junto com `campaigns:write`. |
| `webhooks:manage` | Gerenciar os endpoints de webhook. |

Uma chave também pode ser restrita a alguns números. Os outros números, e o
que pertence a eles, não são encontrados (`404`).

## Convenções

- **Ids** são opacos e começam com um prefixo do tipo de objeto, como `pn_`, `chat_` ou `msg_`.
- Todo objeto tem `object`, com o tipo dele. Os objetos guardados também têm
  `id`, e as datas são em segundos Unix.
- **Números**: o que pertence a um número fica sob ele, como
  `POST /v1/phone_numbers/{phone_number}/chats`. As listas gerais, como
  `GET /v1/chats`, aceitam `phone_number` para filtrar por número.
- `POST` numa coleção cria e devolve `201`; `PATCH` num objeto atualiza os
  campos enviados; `PUT` numa ordem a substitui; `DELETE` exclui e devolve
  `204`, sem corpo.
- **Listas** devolvem um objeto de lista com `has_more`. A maioria é
  paginada por cursor, com `limit`, `starting_after` e `ending_before`. As
  de contatos e de destinatários de campanha são paginadas com `limit` e
  `offset` e também devolvem `total`.
- **Limite de requisições**: as respostas trazem `X-RateLimit-Limit`,
  `X-RateLimit-Remaining` e `X-RateLimit-Reset`. Acima do limite, a resposta
  é `429 rate_limit_exceeded`, com `Retry-After` em segundos.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [@blu-direct/sdk](#blu-directsdk)
  * [Vocabulário](#vocabulário)
  * [Tipos de plataforma](#tipos-de-plataforma)
  * [Permissões](#permissões)
  * [Convenções](#convenções)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [File uploads](#file-uploads)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @blu-direct/sdk
```

### PNPM

```bash
pnpm add @blu-direct/sdk
```

### Bun

```bash
bun add @blu-direct/sdk
```

### Yarn

```bash
yarn add @blu-direct/sdk
```

> [!NOTE]
> This package is published as an ES Module (ESM) only. For applications using
> CommonJS, use `await import("@blu-direct/sdk")` to import and use this package.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { Blu } from "@blu-direct/sdk/node";

const sdk = new Blu();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount();

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name        | Type | Scheme      |
| ----------- | ---- | ----------- |
| `secretKey` | http | HTTP Bearer |

To authenticate with the API the `secretKey` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount();

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Agentes](docs/sdks/agentes/README.md)

* [listAgents](docs/sdks/agentes/README.md#listagents) - Listar agentes
* [createAgent](docs/sdks/agentes/README.md#createagent) - Criar um agente
* [getAgent](docs/sdks/agentes/README.md#getagent) - Consultar um agente
* [updateAgent](docs/sdks/agentes/README.md#updateagent) - Atualizar um agente
* [deleteAgent](docs/sdks/agentes/README.md#deleteagent) - Excluir um agente
* [simulateAgent](docs/sdks/agentes/README.md#simulateagent) - Simular um agente
* [suggestAgentInstructions](docs/sdks/agentes/README.md#suggestagentinstructions) - Sugerir instruções

### [Campanhas](docs/sdks/campanhas/README.md)

* [listBroadcasts](docs/sdks/campanhas/README.md#listbroadcasts) - Listar campanhas
* [createBroadcast](docs/sdks/campanhas/README.md#createbroadcast) - Criar uma campanha
* [getBroadcast](docs/sdks/campanhas/README.md#getbroadcast) - Consultar uma campanha
* [updateBroadcast](docs/sdks/campanhas/README.md#updatebroadcast) - Atualizar uma campanha
* [listBroadcastRecipients](docs/sdks/campanhas/README.md#listbroadcastrecipients) - Listar os destinatários de uma campanha

### [CamposPersonalizados](docs/sdks/campospersonalizados/README.md)

* [listCustomFields](docs/sdks/campospersonalizados/README.md#listcustomfields) - Listar campos personalizados
* [createCustomField](docs/sdks/campospersonalizados/README.md#createcustomfield) - Criar um campo personalizado
* [reorderCustomFields](docs/sdks/campospersonalizados/README.md#reordercustomfields) - Reordenar campos personalizados
* [updateCustomField](docs/sdks/campospersonalizados/README.md#updatecustomfield) - Atualizar um campo personalizado
* [deleteCustomField](docs/sdks/campospersonalizados/README.md#deletecustomfield) - Excluir um campo personalizado

### [Cards](docs/sdks/cards/README.md)

* [listCards](docs/sdks/cards/README.md#listcards) - Listar os cards de um funil
* [createCard](docs/sdks/cards/README.md#createcard) - Colocar um contato no funil
* [updateCard](docs/sdks/cards/README.md#updatecard) - Atualizar um card
* [deleteCard](docs/sdks/cards/README.md#deletecard) - Tirar um contato do funil

### [Conta](docs/sdks/conta/README.md)

* [getAccount](docs/sdks/conta/README.md#getaccount) - Consultar a conta

### [Contatos](docs/sdks/contatos/README.md)

* [listContacts](docs/sdks/contatos/README.md#listcontacts) - Listar contatos
* [createContact](docs/sdks/contatos/README.md#createcontact) - Criar um contato
* [getContact](docs/sdks/contatos/README.md#getcontact) - Consultar um contato
* [updateContact](docs/sdks/contatos/README.md#updatecontact) - Atualizar um contato
* [deleteContact](docs/sdks/contatos/README.md#deletecontact) - Excluir um contato
* [importContacts](docs/sdks/contatos/README.md#importcontacts) - Importar contatos

### [Conversas](docs/sdks/conversas/README.md)

* [createChat](docs/sdks/conversas/README.md#createchat) - Abrir uma conversa
* [listChats](docs/sdks/conversas/README.md#listchats) - Listar conversas
* [getChat](docs/sdks/conversas/README.md#getchat) - Consultar uma conversa
* [updateChat](docs/sdks/conversas/README.md#updatechat) - Atualizar uma conversa
* [listMemories](docs/sdks/conversas/README.md#listmemories) - Listar as memórias de uma conversa
* [deleteMemory](docs/sdks/conversas/README.md#deletememory) - Excluir uma memória
* [listScheduledMessages](docs/sdks/conversas/README.md#listscheduledmessages) - Listar as mensagens agendadas de uma conversa
* [cancelScheduledMessage](docs/sdks/conversas/README.md#cancelscheduledmessage) - Cancelar uma mensagem agendada

### [Custos](docs/sdks/custos/README.md)

* [getCosts](docs/sdks/custos/README.md#getcosts) - Consultar os custos

### [EndpointsDeWebhook](docs/sdks/endpointsdewebhook/README.md)

* [listWebhookEndpoints](docs/sdks/endpointsdewebhook/README.md#listwebhookendpoints) - Listar os endpoints de webhook de um número
* [createWebhookEndpoint](docs/sdks/endpointsdewebhook/README.md#createwebhookendpoint) - Criar um endpoint de webhook para um número
* [getWebhookEndpoint](docs/sdks/endpointsdewebhook/README.md#getwebhookendpoint) - Consultar um endpoint de webhook
* [updateWebhookEndpoint](docs/sdks/endpointsdewebhook/README.md#updatewebhookendpoint) - Atualizar um endpoint de webhook
* [deleteWebhookEndpoint](docs/sdks/endpointsdewebhook/README.md#deletewebhookendpoint) - Excluir um endpoint de webhook

### [Funis](docs/sdks/funis/README.md)

* [listPipelines](docs/sdks/funis/README.md#listpipelines) - Listar funis
* [createPipeline](docs/sdks/funis/README.md#createpipeline) - Criar um funil
* [getPipeline](docs/sdks/funis/README.md#getpipeline) - Consultar um funil
* [updatePipeline](docs/sdks/funis/README.md#updatepipeline) - Atualizar um funil
* [deletePipeline](docs/sdks/funis/README.md#deletepipeline) - Excluir um funil
* [createStage](docs/sdks/funis/README.md#createstage) - Criar uma etapa
* [reorderStages](docs/sdks/funis/README.md#reorderstages) - Reordenar as etapas
* [updateStage](docs/sdks/funis/README.md#updatestage) - Atualizar uma etapa
* [deleteStage](docs/sdks/funis/README.md#deletestage) - Excluir uma etapa
* [createTag](docs/sdks/funis/README.md#createtag) - Criar uma etiqueta
* [updateTag](docs/sdks/funis/README.md#updatetag) - Atualizar uma etiqueta
* [deleteTag](docs/sdks/funis/README.md#deletetag) - Excluir uma etiqueta

### [Mensagens](docs/sdks/mensagens/README.md)

* [listMessages](docs/sdks/mensagens/README.md#listmessages) - Listar as mensagens de uma conversa
* [sendMessage](docs/sdks/mensagens/README.md#sendmessage) - Enviar uma mensagem
* [getMessage](docs/sdks/mensagens/README.md#getmessage) - Consultar uma mensagem
* [deleteMessage](docs/sdks/mensagens/README.md#deletemessage) - Apagar uma mensagem para todos

### [Midia](docs/sdks/midia/README.md)

* [createMedia](docs/sdks/midia/README.md#createmedia) - Enviar mídia
* [getMedia](docs/sdks/midia/README.md#getmedia) - Consultar mídia

### [ModelosDeMensagem](docs/sdks/modelosdemensagem/README.md)

* [listMessageTemplates](docs/sdks/modelosdemensagem/README.md#listmessagetemplates) - Listar os modelos de mensagem de um número
* [createMessageTemplate](docs/sdks/modelosdemensagem/README.md#createmessagetemplate) - Criar um modelo de mensagem
* [syncMessageTemplates](docs/sdks/modelosdemensagem/README.md#syncmessagetemplates) - Sincronizar os modelos com a Meta
* [getMessageTemplate](docs/sdks/modelosdemensagem/README.md#getmessagetemplate) - Consultar um modelo de mensagem
* [deleteMessageTemplate](docs/sdks/modelosdemensagem/README.md#deletemessagetemplate) - Excluir um modelo de mensagem

### [Numeros](docs/sdks/numeros/README.md)

* [listPhoneNumbers](docs/sdks/numeros/README.md#listphonenumbers) - Listar números
* [getPhoneNumber](docs/sdks/numeros/README.md#getphonenumber) - Consultar um número
* [updatePhoneNumber](docs/sdks/numeros/README.md#updatephonenumber) - Atualizar um número
* [getCampaignRisk](docs/sdks/numeros/README.md#getcampaignrisk) - Estimar o risco de uma campanha

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`agentesCreateAgent`](docs/sdks/agentes/README.md#createagent) - Criar um agente
- [`agentesDeleteAgent`](docs/sdks/agentes/README.md#deleteagent) - Excluir um agente
- [`agentesGetAgent`](docs/sdks/agentes/README.md#getagent) - Consultar um agente
- [`agentesListAgents`](docs/sdks/agentes/README.md#listagents) - Listar agentes
- [`agentesSimulateAgent`](docs/sdks/agentes/README.md#simulateagent) - Simular um agente
- [`agentesSuggestAgentInstructions`](docs/sdks/agentes/README.md#suggestagentinstructions) - Sugerir instruções
- [`agentesUpdateAgent`](docs/sdks/agentes/README.md#updateagent) - Atualizar um agente
- [`campanhasCreateBroadcast`](docs/sdks/campanhas/README.md#createbroadcast) - Criar uma campanha
- [`campanhasGetBroadcast`](docs/sdks/campanhas/README.md#getbroadcast) - Consultar uma campanha
- [`campanhasListBroadcastRecipients`](docs/sdks/campanhas/README.md#listbroadcastrecipients) - Listar os destinatários de uma campanha
- [`campanhasListBroadcasts`](docs/sdks/campanhas/README.md#listbroadcasts) - Listar campanhas
- [`campanhasUpdateBroadcast`](docs/sdks/campanhas/README.md#updatebroadcast) - Atualizar uma campanha
- [`camposPersonalizadosCreateCustomField`](docs/sdks/campospersonalizados/README.md#createcustomfield) - Criar um campo personalizado
- [`camposPersonalizadosDeleteCustomField`](docs/sdks/campospersonalizados/README.md#deletecustomfield) - Excluir um campo personalizado
- [`camposPersonalizadosListCustomFields`](docs/sdks/campospersonalizados/README.md#listcustomfields) - Listar campos personalizados
- [`camposPersonalizadosReorderCustomFields`](docs/sdks/campospersonalizados/README.md#reordercustomfields) - Reordenar campos personalizados
- [`camposPersonalizadosUpdateCustomField`](docs/sdks/campospersonalizados/README.md#updatecustomfield) - Atualizar um campo personalizado
- [`cardsCreateCard`](docs/sdks/cards/README.md#createcard) - Colocar um contato no funil
- [`cardsDeleteCard`](docs/sdks/cards/README.md#deletecard) - Tirar um contato do funil
- [`cardsListCards`](docs/sdks/cards/README.md#listcards) - Listar os cards de um funil
- [`cardsUpdateCard`](docs/sdks/cards/README.md#updatecard) - Atualizar um card
- [`contaGetAccount`](docs/sdks/conta/README.md#getaccount) - Consultar a conta
- [`contatosCreateContact`](docs/sdks/contatos/README.md#createcontact) - Criar um contato
- [`contatosDeleteContact`](docs/sdks/contatos/README.md#deletecontact) - Excluir um contato
- [`contatosGetContact`](docs/sdks/contatos/README.md#getcontact) - Consultar um contato
- [`contatosImportContacts`](docs/sdks/contatos/README.md#importcontacts) - Importar contatos
- [`contatosListContacts`](docs/sdks/contatos/README.md#listcontacts) - Listar contatos
- [`contatosUpdateContact`](docs/sdks/contatos/README.md#updatecontact) - Atualizar um contato
- [`conversasCancelScheduledMessage`](docs/sdks/conversas/README.md#cancelscheduledmessage) - Cancelar uma mensagem agendada
- [`conversasCreateChat`](docs/sdks/conversas/README.md#createchat) - Abrir uma conversa
- [`conversasDeleteMemory`](docs/sdks/conversas/README.md#deletememory) - Excluir uma memória
- [`conversasGetChat`](docs/sdks/conversas/README.md#getchat) - Consultar uma conversa
- [`conversasListChats`](docs/sdks/conversas/README.md#listchats) - Listar conversas
- [`conversasListMemories`](docs/sdks/conversas/README.md#listmemories) - Listar as memórias de uma conversa
- [`conversasListScheduledMessages`](docs/sdks/conversas/README.md#listscheduledmessages) - Listar as mensagens agendadas de uma conversa
- [`conversasUpdateChat`](docs/sdks/conversas/README.md#updatechat) - Atualizar uma conversa
- [`custosGetCosts`](docs/sdks/custos/README.md#getcosts) - Consultar os custos
- [`endpointsDeWebhookCreateWebhookEndpoint`](docs/sdks/endpointsdewebhook/README.md#createwebhookendpoint) - Criar um endpoint de webhook para um número
- [`endpointsDeWebhookDeleteWebhookEndpoint`](docs/sdks/endpointsdewebhook/README.md#deletewebhookendpoint) - Excluir um endpoint de webhook
- [`endpointsDeWebhookGetWebhookEndpoint`](docs/sdks/endpointsdewebhook/README.md#getwebhookendpoint) - Consultar um endpoint de webhook
- [`endpointsDeWebhookListWebhookEndpoints`](docs/sdks/endpointsdewebhook/README.md#listwebhookendpoints) - Listar os endpoints de webhook de um número
- [`endpointsDeWebhookUpdateWebhookEndpoint`](docs/sdks/endpointsdewebhook/README.md#updatewebhookendpoint) - Atualizar um endpoint de webhook
- [`funisCreatePipeline`](docs/sdks/funis/README.md#createpipeline) - Criar um funil
- [`funisCreateStage`](docs/sdks/funis/README.md#createstage) - Criar uma etapa
- [`funisCreateTag`](docs/sdks/funis/README.md#createtag) - Criar uma etiqueta
- [`funisDeletePipeline`](docs/sdks/funis/README.md#deletepipeline) - Excluir um funil
- [`funisDeleteStage`](docs/sdks/funis/README.md#deletestage) - Excluir uma etapa
- [`funisDeleteTag`](docs/sdks/funis/README.md#deletetag) - Excluir uma etiqueta
- [`funisGetPipeline`](docs/sdks/funis/README.md#getpipeline) - Consultar um funil
- [`funisListPipelines`](docs/sdks/funis/README.md#listpipelines) - Listar funis
- [`funisReorderStages`](docs/sdks/funis/README.md#reorderstages) - Reordenar as etapas
- [`funisUpdatePipeline`](docs/sdks/funis/README.md#updatepipeline) - Atualizar um funil
- [`funisUpdateStage`](docs/sdks/funis/README.md#updatestage) - Atualizar uma etapa
- [`funisUpdateTag`](docs/sdks/funis/README.md#updatetag) - Atualizar uma etiqueta
- [`mensagensDeleteMessage`](docs/sdks/mensagens/README.md#deletemessage) - Apagar uma mensagem para todos
- [`mensagensGetMessage`](docs/sdks/mensagens/README.md#getmessage) - Consultar uma mensagem
- [`mensagensListMessages`](docs/sdks/mensagens/README.md#listmessages) - Listar as mensagens de uma conversa
- [`mensagensSendMessage`](docs/sdks/mensagens/README.md#sendmessage) - Enviar uma mensagem
- [`midiaCreateMedia`](docs/sdks/midia/README.md#createmedia) - Enviar mídia
- [`midiaGetMedia`](docs/sdks/midia/README.md#getmedia) - Consultar mídia
- [`modelosDeMensagemCreateMessageTemplate`](docs/sdks/modelosdemensagem/README.md#createmessagetemplate) - Criar um modelo de mensagem
- [`modelosDeMensagemDeleteMessageTemplate`](docs/sdks/modelosdemensagem/README.md#deletemessagetemplate) - Excluir um modelo de mensagem
- [`modelosDeMensagemGetMessageTemplate`](docs/sdks/modelosdemensagem/README.md#getmessagetemplate) - Consultar um modelo de mensagem
- [`modelosDeMensagemListMessageTemplates`](docs/sdks/modelosdemensagem/README.md#listmessagetemplates) - Listar os modelos de mensagem de um número
- [`modelosDeMensagemSyncMessageTemplates`](docs/sdks/modelosdemensagem/README.md#syncmessagetemplates) - Sincronizar os modelos com a Meta
- [`numerosGetCampaignRisk`](docs/sdks/numeros/README.md#getcampaignrisk) - Estimar o risco de uma campanha
- [`numerosGetPhoneNumber`](docs/sdks/numeros/README.md#getphonenumber) - Consultar um número
- [`numerosListPhoneNumbers`](docs/sdks/numeros/README.md#listphonenumbers) - Listar números
- [`numerosUpdatePhoneNumber`](docs/sdks/numeros/README.md#updatephonenumber) - Atualizar um número

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept files as part of a multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> Depending on your JavaScript runtime, there are convenient utilities that return a handle to a file without reading the entire contents into memory:
>
> - **Node.js v20+:** Since v20, Node.js comes with a native `openAsBlob` function in [`node:fs`](https://nodejs.org/docs/latest-v20.x/api/fs.html#fsopenasblobpath-options).
> - **Bun:** The native [`Bun.file`](https://bun.sh/docs/api/file-io#reading-files-bun-file) function produces a file handle that can be used for streaming file uploads.
> - **Browsers:** All supported browsers return an instance to a [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) when reading the value from an `<input type="file">` element.
> - **Node.js v18:** A file stream can be created using the `fileFrom` helper from [`fetch-blob/from.js`](https://www.npmjs.com/package/fetch-blob).

```typescript
import { Blu } from "@blu-direct/sdk";
import { openAsBlob } from "node:fs";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.midia.createMedia({
    file: await openAsBlob("example.file"),
  });

  console.log(result);
}

run();

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount({
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount();

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`BluError`](./src/models/errors/blu-error.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { Blu } from "@blu-direct/sdk";
import * as errors from "@blu-direct/sdk/models/errors";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  try {
    const result = await blu.conta.getAccount();

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.BluError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ErrorResponse) {
        console.log(error.data$.error); // models.ErrorT
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`BluError`](./src/models/errors/blu-error.ts): The base class for HTTP error responses.
  * [`ErrorResponse`](./src/models/errors/error-response.ts): A requisição falhou. Códigos de status: `400` requisição inválida, `401` chave de API inválida, `403` a chave não tem permissão, `404` não encontrado, `409` conflito com o estado atual (como alterar uma campanha que já foi iniciada), `422` uma regra do WhatsApp recusou a requisição, `429` limite de requisições atingido, `5xx` erro do lado do blü ou do WhatsApp; `503` pode ser repetido.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/http-client-errors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/http-client-errors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/http-client-errors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/http-client-errors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/http-client-errors.ts): Unrecognised or unexpected error.


**Inherit from [`BluError`](./src/models/errors/blu-error.ts)**:
* [`ResponseValidationError`](./src/models/errors/response-validation-error.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  serverURL: "https://api.blu.direct",
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount();

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { Blu } from "@blu-direct/sdk";
import { ProxyAgent } from "undici";
import { HTTPClient } from "@blu-direct/sdk/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new Blu({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { Blu } from "@blu-direct/sdk";

const sdk = new Blu({ debugLogger: console });
```
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=@blu-direct/sdk&utm_campaign=typescript)
