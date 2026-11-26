# MediaSource

Ao enviar, um id de `media` vindo de `POST /v1/media` ou um `link` HTTPS
público, um dos dois. Mensagens devolvidas trazem o `media`.


## Example Usage

```typescript
import { MediaSource } from "@blu-direct/sdk/models";

let value: MediaSource = {};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `media`            | *string*           | :heavy_minus_sign: | N/A                |
| `link`             | *string*           | :heavy_minus_sign: | N/A                |