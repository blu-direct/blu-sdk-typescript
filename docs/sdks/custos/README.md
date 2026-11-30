# Custos

## Overview

O que a Meta cobra pelas mensagens dos seus números.

### Available Operations

* [getCosts](#getcosts) - Consultar os custos

## getCosts

Permissão: `campaigns:read`.

O custo na Meta por dia, número e categoria de preço, estimado pela tabela
de preços da Meta, sem impostos, como a página de custos do painel. A
cobrança oficial está no WhatsApp Manager. Uma chave restrita a alguns
números, ou o filtro `phone_number`, vê só os custos desses números.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getCosts" method="get" path="/v1/costs" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.custos.getCosts({
    start: 1790823600,
    end: 1793502000,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { custosGetCosts } from "@blu-direct/sdk/funcs/custos-get-costs.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await custosGetCosts(blu, {
    start: 1790823600,
    end: 1793502000,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("custosGetCosts failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetCostsRequest](../../models/operations/get-costs-request.md)                                                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetCostsResponse](../../models/operations/get-costs-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |