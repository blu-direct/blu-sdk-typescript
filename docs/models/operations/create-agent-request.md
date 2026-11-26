# CreateAgentRequest

A configuração do agente. `null` limpa um campo opcional.

## Example Usage

```typescript
import { CreateAgentRequest } from "@blu-direct/sdk/models/operations";

let value: CreateAgentRequest = {
  name: "<value>",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `name`                                                                               | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `instructions`                                                                       | *string*                                                                             | :heavy_minus_sign:                                                                   | Como o agente deve se comportar e o que ele sabe.                                    |
| `faq`                                                                                | [models.AgentFaqEntry](../../models/agent-faq-entry.md)[]                            | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `pauseDurationSeconds`                                                               | *number*                                                                             | :heavy_minus_sign:                                                                   | Por quanto tempo o agente fica pausado numa conversa depois que uma pessoa responde. |
| `replyDelaySeconds`                                                                  | *number*                                                                             | :heavy_minus_sign:                                                                   | Quanto tempo o agente espera antes de responder.                                     |
| `followUp`                                                                           | [models.AgentFollowUp](../../models/agent-follow-up.md)                              | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `scheduleMessage`                                                                    | [models.AgentScheduleMessage](../../models/agent-schedule-message.md)                | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `files`                                                                              | [models.AgentFile](../../models/agent-file.md)[]                                     | :heavy_minus_sign:                                                                   | Os ids precisam ser únicos.                                                          |
| `media`                                                                              | [models.AgentMedia](../../models/agent-media.md)[]                                   | :heavy_minus_sign:                                                                   | Os ids precisam ser únicos.                                                          |