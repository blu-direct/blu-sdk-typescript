# Agent

## Example Usage

```typescript
import { Agent } from "@blu-direct/sdk/models";

let value: Agent = {
  id: "agent_12Rf",
  object: "agent",
  name: "<value>",
  instructions: "<value>",
  faq: [],
  pauseDurationSeconds: 250671,
  replyDelaySeconds: 2146.57,
  followUp: {
    enabled: false,
  },
  scheduleMessage: {
    enabled: false,
  },
  files: [],
  media: [
    {
      url: "https://general-pendant.net",
      type: "video",
      description: "and rapid desecrate till utterly however out lively",
    },
  ],
  phoneNumbers: [],
  created: 362336,
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                     | *string*                                                                                                 | :heavy_check_mark:                                                                                       | N/A                                                                                                      | agent_12Rf                                                                                               |
| `object`                                                                                                 | *"agent"*                                                                                                | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `name`                                                                                                   | *string*                                                                                                 | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `instructions`                                                                                           | *string*                                                                                                 | :heavy_check_mark:                                                                                       | Como o agente deve se comportar e o que ele sabe.                                                        |                                                                                                          |
| `faq`                                                                                                    | [models.AgentFaqEntry](../models/agent-faq-entry.md)[]                                                   | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `pauseDurationSeconds`                                                                                   | *number*                                                                                                 | :heavy_check_mark:                                                                                       | Por quanto tempo o agente fica pausado numa conversa depois que uma pessoa responde. Nulo para o padrão. |                                                                                                          |
| `replyDelaySeconds`                                                                                      | *number*                                                                                                 | :heavy_check_mark:                                                                                       | Quanto tempo o agente espera antes de responder. Nulo para o padrão.                                     |                                                                                                          |
| `followUp`                                                                                               | [models.AgentFollowUp](../models/agent-follow-up.md)                                                     | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `scheduleMessage`                                                                                        | [models.AgentScheduleMessage](../models/agent-schedule-message.md)                                       | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `files`                                                                                                  | [models.AgentFile](../models/agent-file.md)[]                                                            | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `media`                                                                                                  | [models.AgentMedia](../models/agent-media.md)[]                                                          | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |
| `phoneNumbers`                                                                                           | *string*[]                                                                                               | :heavy_check_mark:                                                                                       | Os números que usam o agente, entre os que a chave pode usar.                                            |                                                                                                          |
| `created`                                                                                                | *number*                                                                                                 | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |