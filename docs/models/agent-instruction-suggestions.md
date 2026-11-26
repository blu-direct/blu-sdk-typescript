# AgentInstructionSuggestions

## Example Usage

```typescript
import { AgentInstructionSuggestions } from "@blu-direct/sdk/models";

let value: AgentInstructionSuggestions = {
  object: "agent_instruction_suggestions",
  agent: "<value>",
  topics: [],
  conversations: 388661,
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `object`                             | *"agent_instruction_suggestions"*    | :heavy_check_mark:                   | N/A                                  |
| `agent`                              | *string*                             | :heavy_check_mark:                   | N/A                                  |
| `topics`                             | [models.Topic](../models/topic.md)[] | :heavy_check_mark:                   | N/A                                  |
| `conversations`                      | *number*                             | :heavy_check_mark:                   | Quantas conversas foram lidas.       |