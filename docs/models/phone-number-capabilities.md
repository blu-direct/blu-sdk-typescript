# PhoneNumberCapabilities

O que este número permite.

## Example Usage

```typescript
import { PhoneNumberCapabilities } from "@blu-direct/sdk/models";

let value: PhoneNumberCapabilities = {
  freeformMessaging: false,
  templates: true,
  groups: false,
};
```

## Fields

| Field                                                                                                                                                         | Type                                                                                                                                                          | Required                                                                                                                                                      | Description                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `freeformMessaging`                                                                                                                                           | *boolean*                                                                                                                                                     | :heavy_check_mark:                                                                                                                                            | Se envia mensagens livres a qualquer momento. Números `cloud_api` só as enviam dentro da janela de atendimento de 24 horas após a última mensagem do contato. |
| `templates`                                                                                                                                                   | *boolean*                                                                                                                                                     | :heavy_check_mark:                                                                                                                                            | Se tem modelos de mensagem e faz campanhas pela API.                                                                                                          |
| `groups`                                                                                                                                                      | *boolean*                                                                                                                                                     | :heavy_check_mark:                                                                                                                                            | Se conversa com grupos.                                                                                                                                       |