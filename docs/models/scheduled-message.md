# ScheduledMessage

Uma mensagem que o agente de IA vai escrever e enviar na conversa.

## Example Usage

```typescript
import { ScheduledMessage } from "@blu-direct/sdk/models";

let value: ScheduledMessage = {
  id: "8c5b41a0-9883-45c7-9934-259c7ff97d92",
  object: "scheduled_message",
  chat: "<value>",
  type: "follow_up",
  context: "<value>",
  scheduledFor: 1760190012,
  created: 1760190012,
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `id`                                                                             | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |                                                                                  |
| `object`                                                                         | *"scheduled_message"*                                                            | :heavy_check_mark:                                                               | N/A                                                                              |                                                                                  |
| `chat`                                                                           | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |                                                                                  |
| `type`                                                                           | [models.ScheduledMessageType](../models/scheduled-message-type.md)               | :heavy_check_mark:                                                               | `follow_up` retoma uma conversa parada; `scheduled` foi combinada com o contato. |                                                                                  |
| `context`                                                                        | *string*                                                                         | :heavy_check_mark:                                                               | O que o agente deve dizer, como ele anotou ao agendar.                           |                                                                                  |
| `scheduledFor`                                                                   | *number*                                                                         | :heavy_check_mark:                                                               | Horário Unix em segundos.                                                        | 1760190012                                                                       |
| `created`                                                                        | *number*                                                                         | :heavy_check_mark:                                                               | Horário Unix em segundos.                                                        | 1760190012                                                                       |