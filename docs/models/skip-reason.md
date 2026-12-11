# SkipReason

`agent_declined`: pela conversa, o agente decidiu não enviar.
`operator_answering` / `lane_override` / `label_paused`: uma pessoa está
atendendo a conversa, ficou com ela ou uma etiqueta pausa a IA.


## Example Usage

```typescript
import { SkipReason } from "@blu-direct/sdk/models";

let value: SkipReason = "label_paused";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"agent_declined" | "operator_answering" | "label_paused" | "lane_override" | Unrecognized<string>
```