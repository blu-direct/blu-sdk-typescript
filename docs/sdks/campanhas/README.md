# Campanhas

## Overview

Um modelo de mensagem enviado para vários destinatários.

### Available Operations

* [listBroadcasts](#listbroadcasts) - Listar campanhas
* [createBroadcast](#createbroadcast) - Criar uma campanha
* [getBroadcast](#getbroadcast) - Consultar uma campanha
* [updateBroadcast](#updatebroadcast) - Atualizar uma campanha
* [listBroadcastRecipients](#listbroadcastrecipients) - Listar os destinatários de uma campanha

## listBroadcasts

Permissão: `campaigns:read`.

As campanhas dos números que a chave pode usar, das mais novas para as
mais antigas: as da API oficial (`official`) e as enviadas por QR code
(`session`).


### Example Usage

<!-- UsageSnippet language="typescript" operationID="listBroadcasts" method="get" path="/v1/broadcasts" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.listBroadcasts({});

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { campanhasListBroadcasts } from "@blu-direct/sdk/funcs/campanhas-list-broadcasts.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasListBroadcasts(blu, {});
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasListBroadcasts failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListBroadcastsRequest](../../models/operations/list-broadcasts-request.md)                                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.ListBroadcastsResponse](../../models/operations/list-broadcasts-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## createBroadcast

Permissão: `campaigns:write`.

Cria uma campanha da API oficial deste número como `draft` (rascunho),
com um modelo aprovado. Nada é enviado até a campanha ser atualizada com
`status: sending`.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="createBroadcast" method="post" path="/v1/phone_numbers/{phone_number}/broadcasts" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.createBroadcast({
    phoneNumber: "pn_8f3aK1",
    body: {
      template: "tmpl_4Ld8",
      recipients: [
        {
          contact: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
          variables: {
            "name": "Ana",
          },
        },
        {
          phone: "+5511988887777",
          variables: {
            "name": "Bruno",
          },
        },
      ],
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
import { campanhasCreateBroadcast } from "@blu-direct/sdk/funcs/campanhas-create-broadcast.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasCreateBroadcast(blu, {
    phoneNumber: "pn_8f3aK1",
    body: {
      template: "tmpl_4Ld8",
      recipients: [
        {
          contact: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
          variables: {
            "name": "Ana",
          },
        },
        {
          phone: "+5511988887777",
          variables: {
            "name": "Bruno",
          },
        },
      ],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasCreateBroadcast failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateBroadcastRequest](../../models/operations/create-broadcast-request.md)                                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.CreateBroadcastResponse](../../models/operations/create-broadcast-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 422, 4XX             | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getBroadcast

Permissão: `campaigns:read`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getBroadcast" method="get" path="/v1/broadcasts/{broadcast}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.getBroadcast({
    broadcast: "bcast_9c2M",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { campanhasGetBroadcast } from "@blu-direct/sdk/funcs/campanhas-get-broadcast.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasGetBroadcast(blu, {
    broadcast: "bcast_9c2M",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasGetBroadcast failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetBroadcastRequest](../../models/operations/get-broadcast-request.md)                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetBroadcastResponse](../../models/operations/get-broadcast-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## updateBroadcast

Permissão: `campaigns:write`, e também `campaigns:send` para `status: sending`.

Só campanhas `draft` mudam. Troque o modelo ou os destinatários,
confirme o consentimento, inicie a campanha com `status: sending` ou
cancele-a com `status: canceled`, sem outros campos. Trocar os
destinatários exige confirmar o consentimento de novo.

Para iniciar, `consent_confirmed` precisa ser `true`. A campanha é
conferida com a Meta e passa a `sending`. As mudanças enviadas junto com
`status: sending` são salvas mesmo se o início for recusado.


### Example Usage: cancel

<!-- UsageSnippet language="typescript" operationID="updateBroadcast" method="patch" path="/v1/broadcasts/{broadcast}" example="cancel" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.updateBroadcast({
    broadcast: "bcast_",
    body: {
      status: "canceled",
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
import { campanhasUpdateBroadcast } from "@blu-direct/sdk/funcs/campanhas-update-broadcast.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasUpdateBroadcast(blu, {
    broadcast: "bcast_",
    body: {
      status: "canceled",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasUpdateBroadcast failed:", res.error);
  }
}

run();
```
### Example Usage: start

<!-- UsageSnippet language="typescript" operationID="updateBroadcast" method="patch" path="/v1/broadcasts/{broadcast}" example="start" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.updateBroadcast({
    broadcast: "bcast_",
    body: {
      status: "sending",
      consentConfirmed: true,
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
import { campanhasUpdateBroadcast } from "@blu-direct/sdk/funcs/campanhas-update-broadcast.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasUpdateBroadcast(blu, {
    broadcast: "bcast_",
    body: {
      status: "sending",
      consentConfirmed: true,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasUpdateBroadcast failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateBroadcastRequest](../../models/operations/update-broadcast-request.md)                                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.UpdateBroadcastResponse](../../models/operations/update-broadcast-response.md)\>**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| errors.ErrorResponse    | 400, 403, 409, 422, 4XX | application/json        |
| errors.ErrorResponse    | 5XX                     | application/json        |

## listBroadcastRecipients

Permissão: `campaigns:read`.

Na ordem da campanha, com até onde a mensagem de cada um chegou.
Paginada com `limit` e `offset`.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="listBroadcastRecipients" method="get" path="/v1/broadcasts/{broadcast}/recipients" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.campanhas.listBroadcastRecipients({
    broadcast: "bcast_9c2M",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { campanhasListBroadcastRecipients } from "@blu-direct/sdk/funcs/campanhas-list-broadcast-recipients.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await campanhasListBroadcastRecipients(blu, {
    broadcast: "bcast_9c2M",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("campanhasListBroadcastRecipients failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListBroadcastRecipientsRequest](../../models/operations/list-broadcast-recipients-request.md)                                                                      | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.ListBroadcastRecipientsResponse](../../models/operations/list-broadcast-recipients-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |