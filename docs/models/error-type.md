# ErrorType

## Example Usage

```typescript
import { ErrorType } from "@blu-direct/sdk/models";

let value: ErrorType = "rate_limit_error";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"invalid_request_error" | "authentication_error" | "permission_error" | "whatsapp_error" | "rate_limit_error" | "api_error" | Unrecognized<string>
```