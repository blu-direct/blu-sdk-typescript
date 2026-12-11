# Mensagens

## Overview

Mensagens enviadas e recebidas em uma conversa.

### Available Operations

* [listMessages](#listmessages) - Listar as mensagens de uma conversa
* [sendMessage](#sendmessage) - Enviar uma mensagem
* [getMessage](#getmessage) - Consultar uma mensagem
* [createAgentMessage](#createagentmessage) - Pedir uma mensagem ao agente de IA
* [getAgentMessage](#getagentmessage) - Consultar uma mensagem pedida ao agente

## listMessages

Permissão: `inbox:read`.

Da mais recente para a mais antiga. Mensagens apagadas para todos não aparecem.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="listMessages" method="get" path="/v1/chats/{chat}/messages" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.listMessages({
    chat: "chat_Q8x2",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensListMessages } from "@blu-direct/sdk/funcs/mensagens-list-messages.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensListMessages(blu, {
    chat: "chat_Q8x2",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensListMessages failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListMessagesRequest](../../models/operations/list-messages-request.md)                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.ListMessagesResponse](../../models/operations/list-messages-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## sendMessage

Permissão: `inbox:write`.

Modelos de mensagem são sempre enviados pela API do WhatsApp Cloud. Números
`cloud_api` enviam só `text` e `template`, sem `context` nem `follow_up`,
e mensagens livres só dentro da janela de atendimento (veja
`service_window_expires_at` da conversa). As mensagens enviadas pela API
do WhatsApp Cloud não podem ser consultadas depois por
`GET /v1/chats/{chat}/messages/{message}`.


### Example Usage: follow_up

<!-- UsageSnippet language="typescript" operationID="sendMessage" method="post" path="/v1/chats/{chat}/messages" example="follow_up" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.sendMessage({
    chat: "chat_Q8x2",
    body: {
      type: "text",
      text: {
        body: "Oi, Ana! Vi que sua compra não foi concluída. Posso ajudar?",
        previewUrl: false,
      },
      followUp: true,
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensSendMessage } from "@blu-direct/sdk/funcs/mensagens-send-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensSendMessage(blu, {
    chat: "chat_Q8x2",
    body: {
      type: "text",
      text: {
        body: "Oi, Ana! Vi que sua compra não foi concluída. Posso ajudar?",
        previewUrl: false,
      },
      followUp: true,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensSendMessage failed:", res.error);
  }
}

run();
```
### Example Usage: reply

<!-- UsageSnippet language="typescript" operationID="sendMessage" method="post" path="/v1/chats/{chat}/messages" example="reply" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.sendMessage({
    chat: "chat_",
    body: {
      type: "image",
      image: {
        link: "https://example.com/comprovante.jpg",
        caption: "Segue o comprovante.",
        viewOnce: false,
      },
      context: {
        messageId: "msg_3EB0C431C26A1916E2",
      },
      followUp: false,
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensSendMessage } from "@blu-direct/sdk/funcs/mensagens-send-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensSendMessage(blu, {
    chat: "chat_",
    body: {
      type: "image",
      image: {
        link: "https://example.com/comprovante.jpg",
        caption: "Segue o comprovante.",
        viewOnce: false,
      },
      context: {
        messageId: "msg_3EB0C431C26A1916E2",
      },
      followUp: false,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensSendMessage failed:", res.error);
  }
}

run();
```
### Example Usage: template

<!-- UsageSnippet language="typescript" operationID="sendMessage" method="post" path="/v1/chats/{chat}/messages" example="template" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.sendMessage({
    chat: "chat_",
    body: {
      type: "template",
      template: {
        id: "tmpl_4Ld8",
        parameters: {
          "name": "Ana",
        },
      },
      followUp: false,
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensSendMessage } from "@blu-direct/sdk/funcs/mensagens-send-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensSendMessage(blu, {
    chat: "chat_",
    body: {
      type: "template",
      template: {
        id: "tmpl_4Ld8",
        parameters: {
          "name": "Ana",
        },
      },
      followUp: false,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensSendMessage failed:", res.error);
  }
}

run();
```
### Example Usage: text

<!-- UsageSnippet language="typescript" operationID="sendMessage" method="post" path="/v1/chats/{chat}/messages" example="text" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.sendMessage({
    chat: "chat_",
    body: {
      type: "text",
      text: {
        body: "Oi! Seu pedido saiu para entrega.",
        previewUrl: false,
      },
      followUp: false,
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensSendMessage } from "@blu-direct/sdk/funcs/mensagens-send-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensSendMessage(blu, {
    chat: "chat_",
    body: {
      type: "text",
      text: {
        body: "Oi! Seu pedido saiu para entrega.",
        previewUrl: false,
      },
      followUp: false,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensSendMessage failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.SendMessageRequest](../../models/operations/send-message-request.md)                                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.SendMessageResponse](../../models/operations/send-message-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 422, 4XX             | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getMessage

Permissão: `inbox:read`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getMessage" method="get" path="/v1/chats/{chat}/messages/{message}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.getMessage({
    chat: "chat_Q8x2",
    message: "msg_3EB0C431C26A1916E2",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensGetMessage } from "@blu-direct/sdk/funcs/mensagens-get-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensGetMessage(blu, {
    chat: "chat_Q8x2",
    message: "msg_3EB0C431C26A1916E2",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensGetMessage failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetMessageRequest](../../models/operations/get-message-request.md)                                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetMessageResponse](../../models/operations/get-message-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## createAgentMessage

Permissão: `inbox:write`.

O agente de IA do número escreve e envia a mensagem a partir da
`instruction`, lendo as mensagens recentes da conversa. Ele adapta o texto ao
que está acontecendo, ou não envia quando a mensagem não cabe mais. A
resposta chega na hora, com `status` `pending`; consulte o resultado em
`GET /v1/agent_messages/{agent_message}`. Números `cloud_api` e grupos não
são aceitos.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="createAgentMessage" method="post" path="/v1/chats/{chat}/agent_messages" example="recovery" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.createAgentMessage({
    chat: "chat_Q8x2",
    body: {
      instruction: "O checkout do plano Plus expirou sem pagamento. Ofereça ajuda para concluir e envie o link.",
      verbatim: {
        "recovery_url": "https://checkout.example.com/r/c_9f2",
      },
      followUp: true,
      fallbackText: "Oi! Seu pagamento não foi concluído. Para continuar: https://checkout.example.com/r/c_9f2",
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensCreateAgentMessage } from "@blu-direct/sdk/funcs/mensagens-create-agent-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensCreateAgentMessage(blu, {
    chat: "chat_Q8x2",
    body: {
      instruction: "O checkout do plano Plus expirou sem pagamento. Ofereça ajuda para concluir e envie o link.",
      verbatim: {
        "recovery_url": "https://checkout.example.com/r/c_9f2",
      },
      followUp: true,
      fallbackText: "Oi! Seu pagamento não foi concluído. Para continuar: https://checkout.example.com/r/c_9f2",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensCreateAgentMessage failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateAgentMessageRequest](../../models/operations/create-agent-message-request.md)                                                                                | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.CreateAgentMessageResponse](../../models/operations/create-agent-message-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 409, 422, 4XX        | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getAgentMessage

Permissão: `inbox:read`.

Ficam disponíveis por 30 dias.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getAgentMessage" method="get" path="/v1/agent_messages/{agent_message}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.mensagens.getAgentMessage({
    agentMessage: "amsg_3f9c0d2a1b4e5f6a7b8c9d0e",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { mensagensGetAgentMessage } from "@blu-direct/sdk/funcs/mensagens-get-agent-message.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await mensagensGetAgentMessage(blu, {
    agentMessage: "amsg_3f9c0d2a1b4e5f6a7b8c9d0e",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("mensagensGetAgentMessage failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetAgentMessageRequest](../../models/operations/get-agent-message-request.md)                                                                                      | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetAgentMessageResponse](../../models/operations/get-agent-message-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |