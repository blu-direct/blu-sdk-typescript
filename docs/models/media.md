# Media

## Example Usage

```typescript
import { Media } from "@blu-direct/sdk/models";

let value: Media = {
  id: "media_3JdK2",
  object: "media",
  mimeType: "image/jpeg",
  size: 840633,
  filename: "example.file",
  sha256: "<value>",
  url: "https://filthy-spirit.name",
  urlExpiresAt: 1760190012,
  created: 1760190012,
};
```

## Fields

| Field                           | Type                            | Required                        | Description                     | Example                         |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `id`                            | *string*                        | :heavy_check_mark:              | N/A                             | media_3JdK2                     |
| `object`                        | *"media"*                       | :heavy_check_mark:              | N/A                             |                                 |
| `mimeType`                      | *string*                        | :heavy_check_mark:              | N/A                             | image/jpeg                      |
| `size`                          | *number*                        | :heavy_check_mark:              | Tamanho em bytes.               |                                 |
| `filename`                      | *string*                        | :heavy_check_mark:              | N/A                             |                                 |
| `sha256`                        | *string*                        | :heavy_check_mark:              | N/A                             |                                 |
| `url`                           | *string*                        | :heavy_check_mark:              | Uma URL de download temporária. |                                 |
| `urlExpiresAt`                  | *number*                        | :heavy_check_mark:              | Horário Unix em segundos.       | 1760190012                      |
| `created`                       | *number*                        | :heavy_check_mark:              | Horário Unix em segundos.       | 1760190012                      |