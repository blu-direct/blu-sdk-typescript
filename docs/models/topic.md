# Topic

## Example Usage

```typescript
import { Topic } from "@blu-direct/sdk/models";

let value: Topic = {
  title: "<value>",
  body: "<value>",
  reason: "<value>",
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `title`                              | *string*                             | :heavy_check_mark:                   | N/A                                  |
| `body`                               | *string*                             | :heavy_check_mark:                   | O texto a acrescentar às instruções. |
| `reason`                             | *string*                             | :heavy_check_mark:                   | Por que o tópico foi sugerido.       |