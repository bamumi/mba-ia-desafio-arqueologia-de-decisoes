# ADR-005 — Fila Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **supersedes:** [ADR-003](ADR-003-lembretes-sincronos-por-email.md) (modo de execução)

## Contexto
O envio síncrono chegou a levar 14 minutos num cron de dez minutos. Execuções sobrepostas reprocessavam os mesmos agendamentos.

## Opções consideradas
- `withoutOverlapping` sozinho evitaria execução simultânea, mas pularia a próxima rodada sem reduzir o tempo do envio.
- Fila no PostgreSQL dispensaria outro serviço, mas foi descartada por polling, locks e pela dúvida sobre o schema da tabela `jobs`.
- SQS foi descartado naquele momento: a operação ainda não usava AWS.
- Redis com worker em processo separado.

## Decisão
Usar Redis e worker dedicado: o comando `lembretes:enfileirar` seleciona os lembretes e despacha um job por lembrete na fila `notificacoes`. O time também registrou a necessidade de trava por agendamento.

## Consequências
- **Positivas:** o agendamento deixou de esperar pelo envio externo; em 17/02 a equipe observou enfileiramento em três segundos. O relato de 18/02 sobre não haver novas reclamações não prova ausência de duplicações no longo prazo.
- **Negativas:** envolve operar Redis e um worker além da aplicação. **Needs Input:** não há medição de custo operacional atribuível à mudança.

## Evidências
- [Slack #arquitetura, 11–18/02/2020](../../contexto/slack/arquitetura.md#L11-L44).
- `e4cf1d5` (2020-02-12; [Docker Compose](../../docker-compose.yml)), `2fb26b9` (2020-02-13; `app/Jobs/EnviarLembreteAgendamento.php`), `d79772d` (2020-02-17; `app/Console/Commands/EnfileirarLembretes.php` e `app/Console/Kernel.php`).
