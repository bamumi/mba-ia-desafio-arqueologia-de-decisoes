# ADR-014 — Unificar o tenancy em public com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **supersedes:** [ADR-002 — Um schema por clínica](ADR-002-schema-por-clinica.md)
- **depends on:** [ADR-013 — Proteção de campos clínicos](ADR-013-criptografia-em-campos-de-pacientes.md)

## Contexto

No deploy de 12/04/2022, migrar os 380 schemas levou cerca de 5h30; clínicas ainda não migradas retornavam 500. O tempo crescia com a quantidade de clínicas, e coexistiam versões diferentes do schema durante o deploy.

## Opções consideradas

- Schemas por clínica com migrations em paralelo: o protótipo com oito processos estimou cerca de 50 minutos, mas ainda havia estado misto, crescimento com o número de clínicas e limitação de carga do banco.
- Banco por clínica: aumentaria o trabalho de migrar, o custo e o número de conexões a gerir, já relevante no RDS.
- Schema único e Row Level Security no PostgreSQL: o time registrou preocupações com reaproveitamento de conexões e falta de experiência para operar a solução.
- Schema único com `tenant_id` e escopo global na aplicação: migration executada uma vez e filtro uniforme nos modelos.

## Decisão

Unificar as tabelas de clínicas no schema `public`, com identificação da clínica por `tenant_id`. Aplicar escopo global aos modelos e contextualizar a clínica nas requisições e nos jobs. Usar o fluxo normal de migrations, sem `tenants:migrate`. A conversão de campos sensíveis da ADR-013 foi condição prévia.

### Divergência de motivação

Em 17/10/2023 no #geral, Helena atribuiu a mudança à economia no RDS, e Thiago confirmou que a conta caiu depois. A ata contemporânea diz expressamente que essa economia era um possível efeito, não o motivo. A ata prevalece sobre a lembrança posterior porque registra a deliberação, as opções rejeitadas e o incidente que exigiu a mudança; o Slack fornece um relato útil do efeito posterior, não do motivo original.

## Consequências positivas

- Cada migration de estrutura roda uma vez, em vez de uma por clínica, eliminando a janela em que algumas clínicas já tinham o schema novo e outras não.
- Após a janela de migração, houve confirmação de contagens consistentes em todas as tabelas; o relato de 2023 menciona redução de custo do RDS, sem quantificar a economia.

## Consequências negativas

- O isolamento deixa de repousar em schemas separados e passa a depender do escopo da aplicação. A ata prevê testes de isolamento e revisão obrigatória para consultas que contornem o filtro.
- Foi preciso copiar registros legados, atribuir a clínica e verificar contagens; a operação exigiu ensaio, janela e plano de volta segundo a ata.

## Evidências

- [Ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), seções Contexto, Opções avaliadas, Condição para a migração e Responsáveis e próximos passos.
- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2022-04-12 10:18–10:20 e 2022-06-27 09:10; [Slack #geral](../../contexto/slack/geral.md), 2023-10-17 15:00–15:05.
- `396964c` (2022-06-07), [`app/Tenancy/BelongsToTenant.php`](../../app/Tenancy/BelongsToTenant.php) e [`app/Tenancy/TenantScope.php`](../../app/Tenancy/TenantScope.php); `08fab1a` (2022-06-09), [`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`](../../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php); `f61f605` (2022-06-21), [`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`](../../tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php); `827b1b7` (2022-06-28), remoção de `app/Console/Commands/TenantsMigrate.php`; `9356b12` (2022-07-12), [`routes/api.php`](../../routes/api.php) ajusta a identificação da clínica na API autenticada.
