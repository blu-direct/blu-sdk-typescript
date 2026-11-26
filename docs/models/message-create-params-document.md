# MessageCreateParamsDocument

Ao enviar, um id de `media` vindo de `POST /v1/media` ou um `link` HTTPS
público, um dos dois. Mensagens devolvidas trazem o `media`.


## Example Usage

```typescript
import { MessageCreateParamsDocument } from "@blu-direct/sdk/models";

let value: MessageCreateParamsDocument = {};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `media`            | *string*           | :heavy_minus_sign: | N/A                |
| `link`             | *string*           | :heavy_minus_sign: | N/A                |
| `caption`          | *string*           | :heavy_minus_sign: | N/A                |
| `filename`         | *string*           | :heavy_minus_sign: | N/A                |