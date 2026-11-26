# Conta

## Overview

A conta à qual sua chave de API pertence.

### Available Operations

* [getAccount](#getaccount) - Consultar a conta

## getAccount

Funciona com qualquer chave válida, sem permissão específica.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getAccount" method="get" path="/v1/account" -->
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

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { contaGetAccount } from "@blu-direct/sdk/funcs/conta-get-account.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await contaGetAccount(blu);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contaGetAccount failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetAccountResponse](../../models/operations/get-account-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |