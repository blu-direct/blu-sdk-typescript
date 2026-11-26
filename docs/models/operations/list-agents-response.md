# ListAgentsResponse

## Example Usage

```typescript
import { ListAgentsResponse } from "@blu-direct/sdk/models/operations";

let value: ListAgentsResponse = {
  headers: {},
  result: {
    object: "list",
    data: [
      {
        id: "agent_12Rf",
        object: "agent",
        name: "<value>",
        instructions: "<value>",
        faq: [],
        pauseDurationSeconds: null,
        replyDelaySeconds: 5897.79,
        followUp: {
          enabled: false,
        },
        scheduleMessage: {
          enabled: false,
        },
        files: [
          {
            name: "<value>",
            content: "<value>",
          },
        ],
        media: [
          {
            url: "https://general-pendant.net",
            type: "video",
            description: "and rapid desecrate till utterly however out lively",
          },
        ],
        phoneNumbers: [
          "<value 1>",
          "<value 2>",
          "<value 3>",
        ],
        created: null,
      },
    ],
    hasMore: true,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `headers`                                      | Record<string, *string*[]>                     | :heavy_check_mark:                             | N/A                                            |
| `result`                                       | [models.AgentList](../../models/agent-list.md) | :heavy_check_mark:                             | N/A                                            |