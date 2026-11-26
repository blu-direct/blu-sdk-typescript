# PlatformType

`cloud_api` usa a API do WhatsApp Cloud, da Meta. `qr` usa o WhatsApp
conectado por QR code. `coexistence` usa os dois: o mesmo número no app
do WhatsApp Business e na API do WhatsApp Cloud.


## Example Usage

```typescript
import { PlatformType } from "@blu-direct/sdk/models";

let value: PlatformType = "coexistence";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"cloud_api" | "qr" | "coexistence" | Unrecognized<string>
```