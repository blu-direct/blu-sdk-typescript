# Numeros

## Overview

Números de WhatsApp conectados à sua conta.

### Available Operations

* [listPhoneNumbers](#listphonenumbers) - Listar números
* [getPhoneNumber](#getphonenumber) - Consultar um número
* [updatePhoneNumber](#updatephonenumber) - Atualizar um número
* [getCampaignRisk](#getcampaignrisk) - Estimar o risco de uma campanha

## listPhoneNumbers

Permissão: `phone_numbers:read`.

Os números são adicionados no painel. A lista vem dos mais novos para os mais antigos.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="listPhoneNumbers" method="get" path="/v1/phone_numbers" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.numeros.listPhoneNumbers({});

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { numerosListPhoneNumbers } from "@blu-direct/sdk/funcs/numeros-list-phone-numbers.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await numerosListPhoneNumbers(blu, {});
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("numerosListPhoneNumbers failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListPhoneNumbersRequest](../../models/operations/list-phone-numbers-request.md)                                                                                    | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.ListPhoneNumbersResponse](../../models/operations/list-phone-numbers-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getPhoneNumber

Permissão: `phone_numbers:read`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getPhoneNumber" method="get" path="/v1/phone_numbers/{phone_number}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.numeros.getPhoneNumber({
    phoneNumber: "pn_8f3aK1",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { numerosGetPhoneNumber } from "@blu-direct/sdk/funcs/numeros-get-phone-number.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await numerosGetPhoneNumber(blu, {
    phoneNumber: "pn_8f3aK1",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("numerosGetPhoneNumber failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetPhoneNumberRequest](../../models/operations/get-phone-number-request.md)                                                                                        | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetPhoneNumberResponse](../../models/operations/get-phone-number-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## updatePhoneNumber

Permissão: `phone_numbers:write`.

Um número que passa a ter um agente ou um fluxo ocupa uma vaga do seu
plano, como no painel. Trocar o agente de um número que já tem um não
ocupa outra vaga.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="updatePhoneNumber" method="patch" path="/v1/phone_numbers/{phone_number}" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.numeros.updatePhoneNumber({
    phoneNumber: "pn_8f3aK1",
    body: {},
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { numerosUpdatePhoneNumber } from "@blu-direct/sdk/funcs/numeros-update-phone-number.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await numerosUpdatePhoneNumber(blu, {
    phoneNumber: "pn_8f3aK1",
    body: {},
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("numerosUpdatePhoneNumber failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdatePhoneNumberRequest](../../models/operations/update-phone-number-request.md)                                                                                  | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.UpdatePhoneNumberResponse](../../models/operations/update-phone-number-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 409, 4XX             | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |

## getCampaignRisk

Permissão: `phone_numbers:read`.

A chance de uma campanha por QR code com `recipients` destinatários
fazer o WhatsApp desconectar o número, como o painel mostra antes de
iniciar uma campanha.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getCampaignRisk" method="get" path="/v1/phone_numbers/{phone_number}/campaign_risk" -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.numeros.getCampaignRisk({
    phoneNumber: "pn_8f3aK1",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BluCore } from "@blu-direct/sdk/core.js";
import { numerosGetCampaignRisk } from "@blu-direct/sdk/funcs/numeros-get-campaign-risk.js";

// Use `BluCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const blu = new BluCore({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await numerosGetCampaignRisk(blu, {
    phoneNumber: "pn_8f3aK1",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("numerosGetCampaignRisk failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetCampaignRiskRequest](../../models/operations/get-campaign-risk-request.md)                                                                                      | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetCampaignRiskResponse](../../models/operations/get-campaign-risk-response.md)\>**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 4XX                  | application/json     |
| errors.ErrorResponse | 5XX                  | application/json     |