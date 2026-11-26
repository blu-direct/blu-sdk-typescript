# CustomFieldType

## Example Usage

```typescript
import { CustomFieldType } from "@blu-direct/sdk/models";

let value: CustomFieldType = "text";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"text" | "number" | "date" | "select" | Unrecognized<string>
```