# ADR-006 — Interface de canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **relates to:** [ADR-016](ADR-016-whatsapp-cloud-com-fallback-sms.md)

## Contexto
A equipe já enviava lembretes por e-mail e planejava introduzir SMS. A possibilidade de WhatsApp depois foi explicitada durante a discussão.

## Opções consideradas
- O job chamar diretamente o provedor de SMS: descartado explicitamente na discussão.
- O job chamar um contrato comum, com implementações separadas por canal.

## Decisão
Criar a interface `CanalLembrete` e usar adaptadores de canal em vez de chamar o Twilio diretamente no job. A escolha inicial de um canal global no `.env` não faz parte do contrato da interface. A configuração posterior de prioridade e contingência mudou sem suprimir o contrato.

## Consequências
- **Positivas:** mantém diferenças de canal fora do job; e-mail e SMS puderam ser implementações distintas. A equipe relatou depois que a incorporação do WhatsApp exigiu pouca mudança no job.
- **Negativas:** são necessários implementações e registro de configuração adicionais para os canais. **Needs Input:** os rastros não medem custo ou regressões dessa camada.

## Evidências
- [Slack #arquitetura, 10/03/2020 10h22–10h31](../../contexto/slack/arquitetura.md#L55-L62); [Slack #geral, 12/09/2023](../../contexto/slack/geral.md#L90).
- `850b301` (2020-03-10; `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`) e `8aad430` (2020-03-12; `app/Lembretes/Canais/SmsTwilio.php`).
