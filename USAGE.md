<!-- Start SDK Example Usage [usage] -->
```typescript
import { Blu } from "@blu-direct/sdk";

const blu = new Blu({
  secretKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await blu.conta.getAccount();

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->