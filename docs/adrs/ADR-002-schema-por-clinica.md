# ADR-002 — Schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **superseded by:** [ADR-014](ADR-014-tenancy-public-com-escopo-global.md)

## Contexto
O produto armazena dados sensíveis de saúde. A ata registra recomendação jurídica de isolamento forte entre clínicas. O mecanismo concreto foi decidido pela equipe técnica; o [documento histórico](../ARQUITETURA.md) associa o desenho à recomendação jurídica em termos mais amplos. A ata de decisão preserva a distinção e não trata um schema por clínica como obrigação legal.

## Opções consideradas
- Um schema por clínica, selecionado pela aplicação conforme a clínica da requisição.
- Tabelas compartilhadas com filtro manual `clinica_id`: descartadas na época pelo risco de esquecer o filtro.

## Decisão
Usar um schema PostgreSQL por clínica, com as mesmas tabelas e `search_path` definido pelo middleware. Esta decisão é histórica, não descreve o HEAD.

## Consequências
- **Positivas:** a consulta comum, com o schema correto selecionado, não precisava lembrar um filtro por clínica para acessar apenas as tabelas daquele schema.
- **Negativas:** provisionamento e migrations passaram a exigir trabalho por clínica. O postmortem relata deploy em cerca de 5h30, com 380 schemas e versões de estrutura diferentes durante a operação.
- **Needs Input:** não há evidência de uma comparação formal com RLS no kickoff.

## Evidências
- [Ata do kickoff, §3 — Dados das clínicas e LGPD](../../contexto/atas/2019-04-02-kickoff-tecnico.md#3-dados-das-clínicas-e-lgpd); [Slack #arquitetura, 14/05/2019](../../contexto/slack/arquitetura.md#L3-L6).
- `7a4da6a` (2019-05-08; `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`) e `797ec44` (2019-05-10, comando de migrations por tenant).
- [Postmortem de 12/04/2022](../postmortems/2022-04-12-deploy-travado.md).
