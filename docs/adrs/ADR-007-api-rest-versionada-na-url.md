# ADR-007 — Versionar a API REST do paciente na URL

- **Status:** Accepted
- **Data:** 2021-02-17

## Contexto

O aplicativo do paciente precisava consultar horários e marcar, listar e cancelar agendamentos. O painel existente era Blade. Como não era possível obrigar a atualização do app distribuído em lojas, clientes antigos ainda precisariam funcionar depois de mudanças incompatíveis.

## Opções consideradas

- Versão na URL: visível no log, simples de rotear e de configurar como URL base no app.
- Versão no cabeçalho: proposta válida, mas a equipe preferiu a visibilidade e o roteamento da URL.

## Decisão

Expor uma API REST no monólito Laravel em `/api/v1/...`. Se houver uma quebra de contrato, criar uma nova versão e manter a anterior enquanto os clientes antigos atualizam.

## Consequências positivas

- A versão fica explícita no caminho da requisição; não é necessário implantar outra aplicação.
- O contrato da série v1 continua atendendo apps antigos. O app 3.0 ainda usava a v1 em 2023.

## Consequências negativas

- Uma alteração incompatível exige manter contratos em paralelo durante a transição. **Needs Input:** não foi registrada uma regra precisa de retirada de versão antiga.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17 10:00–10:16 e 10:30; 2021-03-24 10:05 (produção); 2023-08-01 14:30 (app 3.0).
- Commit `c1f87bc` (2021-03-09), [`routes/api.php`](../../routes/api.php): endpoint de horários dentro de v1.
