# ADR-008 — Autenticar o app com tokens do Sanctum por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **depends on:** [ADR-007 — API REST versionada](ADR-007-api-rest-versionada-na-url.md)

## Contexto

A API precisava autenticar pacientes. A equipe queria revogar o acesso em caso de perda do celular ou bloqueio do paciente.

## Opções consideradas

- JWT sem estado (via `tymon/jwt-auth`): a equipe discutiu lista de revogação no cache ou tokens curtos com renovação, mas rejeitou a gestão adicional.
- Tokens opacos do Sanctum, componente oficial do Laravel: o registro no banco permite revogação direta.

## Decisão

Usar Sanctum com um token por dispositivo. No desenho original a tabela de tokens ficava no schema da clínica, selecionado antes da autenticação. A identificação do tenant mudou com a unificação descrita na [ADR-014](ADR-014-tenancy-public-com-escopo-global.md); isso não substituiu o Sanctum.

## Consequências positivas

- Revogar um token é possível sem reconstruir controle de sessão sobre JWT e sem a dependência de terceiros considerada.
- O login guarda tokens identificados pelo dispositivo.

## Consequências negativas

- Ao contrário da opção sem estado, o token depende de um registro persistido no banco.
- **Needs Input:** o rastro de fevereiro não define prazo de validade ou uma política operacional de limpeza.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17 10:20–10:30 e 2021-02-18 15:12–15:20.
- Commit `4381c6b` (2021-03-02), [`composer.json`](../../composer.json) e `config/sanctum.php`; commit `e75f608` (2021-03-04), [`app/Http/Controllers/Api/V1/AuthController.php`](../../app/Http/Controllers/Api/V1/AuthController.php).
