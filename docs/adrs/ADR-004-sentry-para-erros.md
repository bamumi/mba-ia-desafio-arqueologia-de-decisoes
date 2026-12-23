# ADR-004 — Sentry para erros

- **Status:** Accepted
- **Data:** 2019-09-10

## Contexto
O primeiro registro encontrado da adoção do Sentry é o commit que adiciona a dependência, a configuração e o ponto de integração no tratamento de exceções. A discussão inicial não consta do material recuperado.

## Opções consideradas
- Integrar o Sentry ao reporte de erros do Laravel.
- **Needs Input:** quais opções existiam, o que motivou a adoção naquela data e por que o Sentry foi escolhido em vez de outra ferramenta ou apenas logs locais.

## Decisão
Integrar o Sentry para reporte de erros. O SDK ainda está presente no HEAD; isso não confirma que todas as opções do SDK estejam habilitadas em produção.

## Consequências
- **Positivas:** no incidente de abril de 2022, o Sentry alertou em dois minutos e agrupou por mensagem, ajudando a identificar que a coluna faltava.
- **Negativas:** a integração adiciona dependência de SDK e configuração de DSN, identificáveis no código. **Needs Input:** custos, sobrecarga e efeitos adversos observados na implantação original não foram registrados nas fontes encontradas.

## Evidências
- `2bc64ae` (2019-09-10; `composer.json`, `app/Exceptions/Handler.php`, [configuração](../../config/sentry.php)); `4e03756` (2024-09-24, atualização do SDK).
- [Postmortem de 12/04/2022](../postmortems/2022-04-12-deploy-travado.md#L34-L65) confirma uso e efeito operacional, não o motivo da escolha em 2019.
