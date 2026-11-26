# MessageInput

O conteúdo da mensagem. `type` indica o objeto que guarda o conteúdo, como na API do WhatsApp Cloud.


## Supported Types

### `models.MessageTextMessage`

```typescript
const value: models.MessageTextMessage = {
  type: "text",
  text: {
    body: "<value>",
  },
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "received",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageImageMessage`

```typescript
const value: models.MessageImageMessage = {
  type: "image",
  image: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "received",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: null,
  mentions: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageVideoMessage`

```typescript
const value: models.MessageVideoMessage = {
  type: "video",
  video: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "inbound",
  status: "sent",
  errors: [],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [
    "<value 1>",
  ],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageAudioMessage`

```typescript
const value: models.MessageAudioMessage = {
  type: "audio",
  audio: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "received",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [
    "<value 1>",
  ],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageDocumentMessage`

```typescript
const value: models.MessageDocumentMessage = {
  type: "document",
  document: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "accepted",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: null,
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageStickerMessage`

```typescript
const value: models.MessageStickerMessage = {
  type: "sticker",
  sticker: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "inbound",
  status: "accepted",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageLocationMessage`

```typescript
const value: models.MessageLocationMessage = {
  type: "location",
  location: {
    latitude: 7277.67,
    longitude: 611.06,
  },
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "inbound",
  status: "accepted",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  broadcast: null,
  pricing: null,
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.ContactsMessage`

```typescript
const value: models.ContactsMessage = {
  type: "contacts",
  contacts: [],
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "received",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: null,
  mentions: [],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageReactionMessage`

```typescript
const value: models.MessageReactionMessage = {
  type: "reaction",
  reaction: {
    messageId: "<id>",
    emoji: "<value>",
  },
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "received",
  errors: [],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [],
  broadcast: "<value>",
  pricing: null,
  whatsappMessageId: null,
  created: 1760190012,
};
```

### `models.MessagePollMessage`

```typescript
const value: models.MessagePollMessage = {
  type: "poll",
  poll: {
    name: "<value>",
    options: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "inbound",
  status: "accepted",
  errors: [],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [
    "<value 1>",
  ],
  broadcast: null,
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

### `models.MessageTemplateMessageInput`

```typescript
const value: models.MessageTemplateMessageInput = {
  type: "template",
  template: {
    id: "<id>",
  },
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "inbound",
  status: "sent",
  errors: [
    {
      code: "<value>",
      message: "<value>",
    },
  ],
  context: {
    messageId: "<id>",
  },
  from: null,
  mentions: [],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: null,
  created: 1760190012,
};
```

### `models.UnsupportedMessage`

```typescript
const value: models.UnsupportedMessage = {
  type: "unsupported",
  unsupported: {},
  id: "msg_3EB0C431C26A1916E2",
  object: "message",
  chat: "<value>",
  direction: "outbound",
  status: "accepted",
  errors: [],
  context: {
    messageId: "<id>",
  },
  from: {
    waId: "5511988887777",
    name: "<value>",
  },
  mentions: [],
  broadcast: "<value>",
  pricing: {
    billable: true,
    category: "marketing",
  },
  whatsappMessageId: "<id>",
  created: 1760190012,
};
```

