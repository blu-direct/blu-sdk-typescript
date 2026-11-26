# GetMediaResponse

## Example Usage

```typescript
import { GetMediaResponse } from "@blu-direct/sdk/models/operations";

let value: GetMediaResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
    "key2": [],
  },
  result: {
    id: "media_3JdK2",
    object: "media",
    mimeType: "image/jpeg",
    size: 765640,
    filename: "example.file",
    sha256: "<value>",
    url: "https://amused-affiliate.com/",
    urlExpiresAt: 1760190012,
    created: 1760190012,
  },
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `headers`                             | Record<string, *string*[]>            | :heavy_check_mark:                    | N/A                                   |
| `result`                              | [models.Media](../../models/media.md) | :heavy_check_mark:                    | N/A                                   |