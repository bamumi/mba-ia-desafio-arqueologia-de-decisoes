# ADR-009 — Migrar a VPS de produção para a AWS

- **Status:** Accepted
- **Data:** 2021-05-11 (primeiro registro técnico localizado; a deliberação não foi preservada)

## Contexto

O monólito era operado numa VPS, com nginx, PHP-FPM, PostgreSQL e agendamento no mesmo servidor. Em maio aparece no código a adaptação para operar atrás de um balanceador. Em junho a equipe informou que a VPS seria desativada no dia 30.

## Opções consideradas

- VPS única: arranjo anterior, comprovado no histórico; não há registro de que tenha sido comparado formalmente.
- AWS: destino que foi executado. **Needs Input:** outras alternativas, critérios de escolha entre fornecedores/topologias e motivo original da migração não aparecem nas fontes encontradas.

## Decisão

Passar a operação de produção para a AWS, com banco no RDS, Redis no ElastiCache e aplicação e worker rodando no ambiente novo. O relato de 7 de junho informa que a migração terminou na sexta-feira anterior; não é a data em que se decidiu migrar.

## Consequências positivas

- Aplicação, worker, RDS e ElastiCache passaram a operar na AWS. O balanceador depois permitiu usar duas instâncias da aplicação, com os ajustes de anexos e sessões.

## Consequências negativas

- O mecanismo anterior de deploy foi retirado. Ao introduzir a segunda instância, continuavam existindo dois estados locais na aplicação; isso causou perda de sessão e falhas intermitentes de download, tratados separadamente.
- **Needs Input:** custos, compromissos operacionais e contrapartidas que pesaram na deliberação original.

## Evidências

- [Arquitetura de 2019](../ARQUITETURA.md#infraestrutura), seção Infraestrutura (estado anterior).
- Commit `69b2887` (2021-05-11), `app/Http/Middleware/TrustProxies.php`; commit `cad4e26` (2021-06-08), `scripts/deploy.sh`, removido.
- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-06-07 09:35 e 2021-08-10 09:12–11:13.
