# ADR-012 — Compartilhar as sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-005 — Fila Redis e worker](ADR-005-fila-redis-com-worker-dedicado.md)
- **relates to:** [ADR-011 — Anexos no S3](ADR-011-anexos-compartilhados-no-s3.md)

## Contexto

Quando o balanceador enviava o usuário do painel à outra instância, ela não encontrava o arquivo de sessão da primeira. Havia relatos de usuários deslogados sem ação deles.

## Opções consideradas

- Voltar temporariamente a uma instância e manter os arquivos locais; foi o que se fez na manhã do incidente.
- Sessão compartilhada no Redis, reaproveitando a conexão já disponível no ElastiCache.
- **Needs Input:** não há registro de debate sobre outras opções para sessões, como afinidade no balanceador ou armazenamento em banco relacional.

## Decisão

Trocar o driver de sessões para Redis e usar a conexão já existente. Essa decisão é para as sessões web, não para os tokens do app do paciente.

## Consequências positivas

- A sessão deixa de depender da instância que recebeu o primeiro pedido; a equipe registrou o retorno às duas instâncias em 18/08.

## Consequências negativas

- A sessão passa a depender da disponibilidade do Redis.
- **Needs Input:** retenção, failover e capacidade específica para sessões não foram registrados na decisão.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 10:46–10:51, 11:06, 11:13 e 2021-08-18 08:50.
- Commit `4e96d46` (2021-08-17), [`config/session.php`](../../config/session.php), [`config/cache.php`](../../config/cache.php) e `.env.example`.
