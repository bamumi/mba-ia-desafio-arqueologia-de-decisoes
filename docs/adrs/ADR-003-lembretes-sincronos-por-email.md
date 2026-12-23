# ADR-003 — Lembretes síncronos por e-mail

- **Status:** Superseded
- **Data:** 2019-06-03
- **superseded by:** [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md) (modo de execução)

## Contexto
No MVP com três clínicas, o comando de lembretes já estava previsto para rodar no cron. Em 03/06 o time confirmou manter o envio síncrono por enquanto.

## Opções consideradas
- Processar e enviar lembretes na própria execução agendada.
- **Needs Input:** os rastros de 2019 não registram outra opção de processamento avaliada; as alternativas de fila só aparecem em 2020.

## Decisão
Rodar `lembretes:enviar` a cada dez minutos e enviar por e-mail os lembretes de consultas das próximas 24 horas na própria execução. A adoção de processamento assíncrono não foi a retirada imediata do canal de e-mail.

## Consequências
- **Positivas:** com as três clínicas, a execução levava cerca de 20 segundos, segundo relato retrospectivo de Juliana.
- **Negativas:** em fevereiro de 2020, uma execução levou 14 minutos. Como a próxima começava em dez, duas execuções pegavam os mesmos agendamentos; houve relatos de dois ou três lembretes ao mesmo paciente.

## Evidências
- [Slack #arquitetura, 03/06/2019 e 11/02/2020](../../contexto/slack/arquitetura.md#L7-L19); [ata do kickoff, §2](../../contexto/atas/2019-04-02-kickoff-tecnico.md#2-stack-e-forma-de-construir-o-sistema).
- `2187466` (2019-06-04; `app/Console/Commands/EnviarLembretes.php`, `app/Console/Kernel.php`); `5b4aca3` registra a retirada posterior do canal de e-mail.
