# Tier

O nível do agente usado na simulação, que decide os recursos dele.

## Example Usage

```typescript
import { Tier } from "@blu-direct/sdk/models";

let value: Tier = "basico";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"basico" | "avancado" | "enterprise" | Unrecognized<string>
```