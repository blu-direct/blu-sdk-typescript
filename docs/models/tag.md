# Tag

Uma etiqueta que os cards do funil podem ter.

## Example Usage

```typescript
import { Tag } from "@blu-direct/sdk/models";

let value: Tag = {
  id: "<id>",
  object: "tag",
  pipeline: "<value>",
  name: "<value>",
  color: "mint green",
  position: 37871,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *string*           | :heavy_check_mark: | N/A                |
| `object`           | *"tag"*            | :heavy_check_mark: | N/A                |
| `pipeline`         | *string*           | :heavy_check_mark: | N/A                |
| `name`             | *string*           | :heavy_check_mark: | N/A                |
| `color`            | *string*           | :heavy_check_mark: | N/A                |
| `position`         | *number*           | :heavy_check_mark: | N/A                |