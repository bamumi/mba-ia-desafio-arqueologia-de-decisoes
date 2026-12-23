# ADR-010 — Isolar o scheduler em um contêiner próprio

- **Status:** Accepted
- **Data:** 2021-06-15 (mudança registrada no Compose)
- **relates to:** [ADR-009 — Migração para AWS](ADR-009-migracao-da-vps-para-aws.md)

## Contexto

Na VPS antiga, um cron chamava `schedule:run` a cada minuto. O arquivo de cron antigo foi removido junto com a automação daquela VPS. O Compose já tinha aplicação e worker em serviços próprios quando recebeu um contêiner separado para o agendamento.

## Opções consideradas

- O agendamento por cron do host é comprovadamente o arranjo anterior.
- O scheduler gerenciado pelo Compose é o arranjo implantado no código. **Needs Input:** quais alternativas foram de fato discutidas e por que o time optou pelo serviço separado em vez de manter o cron, associar o agendamento ao app ou usar outro mecanismo.

## Decisão

Adicionar ao Compose um serviço `scheduler` executando `php artisan schedule:work`, com a mesma construção da aplicação e dependências de PostgreSQL e Redis.

## Consequências positivas

- O agendamento pode ser iniciado como serviço próprio, separado da aplicação web e do consumidor da fila; é um efeito visível no Compose.

## Consequências negativas

- O Compose passa a manter mais um processo contínuo.
- **Needs Input:** não há fonte sobre os custos ou limites operacionais avaliados, nem sobre a estratégia de instância única em produção no momento da decisão.

## Evidências

- [Arquitetura de 2019](../ARQUITETURA.md#lembretes), seção Lembretes.
- Commit `cad4e26` (2021-06-08), `scripts/crontab` removido; commit `d93c79b` (2021-06-15), [`docker-compose.yml`](../../docker-compose.yml), serviço `scheduler`.
