# SkipReason

`agent_declined`: pela conversa, o agente decidiu não enviar.
`agent_off` / `plan_feature_disabled`: o agente do número está desligado ou o
plano não inclui mensagens agendadas, sem `fallback_text`.
`operator_answering` / `lane_override` / `label_paused`: uma pessoa está
atendendo a conversa, ficou com ela ou uma etiqueta pausa a IA.
`subscription_inactive`: a assinatura da conta ficou inativa. `canceled`:
cancelada no painel.


## Example Usage

```typescript
import { SkipReason } from "@blu-direct/sdk/models";

let value: SkipReason = "operator_answering";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"agent_declined" | "agent_off" | "plan_feature_disabled" | "subscription_inactive" | "operator_answering" | "label_paused" | "lane_override" | "canceled" | Unrecognized<string>
```