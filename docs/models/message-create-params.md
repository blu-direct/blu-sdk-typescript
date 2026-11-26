# MessageCreateParams

A mensagem a enviar. `contacts` e `unsupported` não podem ser enviadas.


## Supported Types

### `models.MessageCreateParamsTextMessage`

```typescript
const value: models.MessageCreateParamsTextMessage = {
  type: "text",
  text: {
    body: "<value>",
  },
};
```

### `models.MessageCreateParamsImageMessage`

```typescript
const value: models.MessageCreateParamsImageMessage = {
  type: "image",
  image: {},
};
```

### `models.MessageCreateParamsVideoMessage`

```typescript
const value: models.MessageCreateParamsVideoMessage = {
  type: "video",
  video: {},
};
```

### `models.MessageCreateParamsAudioMessage`

```typescript
const value: models.MessageCreateParamsAudioMessage = {
  type: "audio",
  audio: {},
};
```

### `models.MessageCreateParamsDocumentMessage`

```typescript
const value: models.MessageCreateParamsDocumentMessage = {
  type: "document",
  document: {},
};
```

### `models.MessageCreateParamsStickerMessage`

```typescript
const value: models.MessageCreateParamsStickerMessage = {
  type: "sticker",
  sticker: {},
};
```

### `models.MessageCreateParamsLocationMessage`

```typescript
const value: models.MessageCreateParamsLocationMessage = {
  type: "location",
  location: {
    latitude: 5896.91,
    longitude: 5687.89,
  },
};
```

### `models.MessageCreateParamsReactionMessage`

```typescript
const value: models.MessageCreateParamsReactionMessage = {
  type: "reaction",
  reaction: {
    messageId: "<id>",
    emoji: "<value>",
  },
};
```

### `models.MessageCreateParamsPollMessage`

```typescript
const value: models.MessageCreateParamsPollMessage = {
  type: "poll",
  poll: {
    name: "<value>",
    options: [],
  },
};
```

### `models.MessageCreateParamsTemplateMessage`

```typescript
const value: models.MessageCreateParamsTemplateMessage = {
  type: "template",
  template: {
    id: "<id>",
  },
};
```

