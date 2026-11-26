# AgentFollowUp

Uma mensagem automática quando o contato para de responder.

## Example Usage

```typescript
import { AgentFollowUp } from "@blu-direct/sdk/models";

let value: AgentFollowUp = {
  enabled: false,
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `enabled`                                         | *boolean*                                         | :heavy_check_mark:                                | N/A                                               |
| `delayMinutes`                                    | *number*                                          | :heavy_minus_sign:                                | Quanto tempo esperar antes de retomar a conversa. |