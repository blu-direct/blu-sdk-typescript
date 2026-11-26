# ParameterFormat

`named` usa parâmetros como `{{name}}`; `positional`, como `{{1}}`.

## Example Usage

```typescript
import { ParameterFormat } from "@blu-direct/sdk/models";

let value: ParameterFormat = "named";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"named" | "positional" | Unrecognized<string>
```