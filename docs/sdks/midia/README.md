# Midia

## Overview

Arquivos usados em mensagens.

### Available Operations

* [createMedia](#createmedia) - Enviar mídia
* [getMedia](#getmedia) - Consultar mídia

## createMedia

Permissão: `inbox:write`.

Envie o arquivo como `multipart/form-data`, no campo `file`. Use o `id`
devolvido em mensagens.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="createMedia" method="post" path="/v1/media" -->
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

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { midiaCreateMedia } from "@blu-direct/sdk/funcs/midia-create-media.js";
import { openAsBlob } from "node:fs";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await midiaCreateMedia(blu, {
    file: await openAsBlob("example.file"),
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("midiaCreateMedia failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateMediaRequest](../../models/operations/create-media-request.md)                                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.CreateMediaResponse](../../models/operations/create-media-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 422, 4XX             | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getMedia

Permissão: `inbox:read`.

Devolve o arquivo com uma URL de download temporária. Os arquivos das
mensagens recebidas também têm um `media_` id.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getMedia" method="get" path="/v1/media/{media}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.midia.getMedia({
    media: "media_3JdK2",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { midiaGetMedia } from "@blu-direct/sdk/funcs/midia-get-media.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await midiaGetMedia(blu, {
    media: "media_3JdK2",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("midiaGetMedia failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetMediaRequest](../../models/operations/get-media-request.md)                                                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetMediaResponse](../../models/operations/get-media-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 422, 4XX             | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |