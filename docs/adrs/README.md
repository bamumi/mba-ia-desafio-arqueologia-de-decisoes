# Decisões reconstruídas

As datas representam a decisão registrada ou, quando a deliberação não sobreviveu, a primeira evidência de adoção indicada na ADR. Para a arquitetura vigente, leia o [HLD](../HLD.md).

## Linha do tempo

| Nº | Decisão | Status | Data |
| --- | --- | --- | --- |
| 001 | [Monólito Laravel com Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [Schema por clínica](ADR-002-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Lembretes síncronos por e-mail](ADR-003-lembretes-sincronos-por-email.md) | Superseded | 2019-06-03 |
| 004 | [Sentry para erros](ADR-004-sentry-para-erros.md) | Accepted | 2019-09-10 |
| 005 | [Fila Redis com worker dedicado](ADR-005-fila-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 006 | [Interface de canais de lembrete](ADR-006-interface-de-canais-de-lembrete.md) | Accepted | 2020-03-10 |
| 007 | [Versionar a API REST do paciente na URL](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticar o app com tokens do Sanctum por dispositivo](ADR-008-tokens-sanctum-por-dispositivo.md) | Accepted | 2021-02-17 |
| 009 | [Migrar a VPS de produção para a AWS](ADR-009-migracao-da-vps-para-aws.md) | Accepted | 2021-05-11 |
| 010 | [Isolar o scheduler em um contêiner próprio](ADR-010-scheduler-em-conteiner-proprio.md) | Accepted | 2021-06-15 |
| 011 | [Compartilhar os anexos privados no S3](ADR-011-anexos-compartilhados-no-s3.md) | Accepted | 2021-08-10 |
| 012 | [Compartilhar as sessões do painel no Redis](ADR-012-sessoes-compartilhadas-no-redis.md) | Accepted | 2021-08-10 |
| 013 | [Proteger CPF e notas clínicas nos campos de origem](ADR-013-criptografia-em-campos-de-pacientes.md) | Accepted | 2022-05-04 |
| 014 | [Unificar o tenancy em public com tenant_id e escopo global](ADR-014-tenancy-public-com-escopo-global.md) | Accepted | 2022-05-20 |
| 015 | [Não adotar Scout e Meilisearch na busca de pacientes](ADR-015-busca-sem-scout-meilisearch.md) | Rejected | 2023-06-06 |
| 016 | [Priorizar WhatsApp Cloud API direta com fallback para SMS](ADR-016-whatsapp-cloud-com-fallback-sms.md) | Accepted | 2023-09-12 |

## Relações

O grafo usa uma seta por par. Onde há substituição, a seta sai da decisão que substitui e aponta para a substituída. As ADRs inversas carregam o metadado correspondente.

```mermaid
flowchart LR
    A001["001 Monólito Laravel com Blade"]
    A002["002 Schema por clínica"]
    A003["003 Lembretes síncronos por e-mail"]
    A004["004 Sentry para erros"]
    A005["005 Fila Redis com worker dedicado"]
    A006["006 Interface de canais de lembrete"]
    A007["007 Versionar a API REST do paciente na URL"]
    A008["008 Autenticar o app com tokens do Sanctum por dispositivo"]
    A009["009 Migrar a VPS de produção para a AWS"]
    A010["010 Isolar o scheduler em um contêiner próprio"]
    A011["011 Compartilhar os anexos privados no S3"]
    A012["012 Compartilhar as sessões do painel no Redis"]
    A013["013 Proteger CPF e notas clínicas nos campos de origem"]
    A014["014 Unificar o tenancy em public com tenant_id e escopo global"]
    A015["015 Não adotar Scout e Meilisearch na busca de pacientes"]
    A016["016 Priorizar WhatsApp Cloud API direta com fallback para SMS"]
    A005 -->|relates to| A012
    A005 -->|supersedes| A003
    A006 -->|relates to| A016
    A008 -->|depends on| A007
    A009 -->|relates to| A010
    A009 -->|relates to| A011
    A011 -->|relates to| A012
    A014 -->|depends on| A013
    A014 -->|supersedes| A002
```

## Candidatos avaliados que não viraram ADR

Uma ADR exige os três Es: decisão **estrutural**, **evidente** nas fontes e **estável** como escolha do sistema, não apenas como comportamento que pode continuar no código.

| Candidato e evidência | Resultado pela regra dos 3 Es |
| --- | --- |
| Adotar Pint e reformatar: `d179407` e `97ab0bf`. | Evidente nos commits e relativamente estável como convenção de desenvolvimento. Não muda a estrutura, interfaces ou implantação do sistema. |
| Pedir confirmação antes de cancelar no painel: `21df2bb`. | Evidente e pode permanecer, mas é uma interação local do painel, não uma fronteira nem um mecanismo arquitetural novo. |
| Adicionar convênio ao agendamento: `bc6e413` e [postmortem do deploy](../postmortems/2022-04-12-deploy-travado.md). | Evidente e possivelmente durável como requisito de produto; um campo não muda o modelo de isolamento. O incidente embasou uma decisão estrutural diferente, a ADR-014. |
| Ajustar timeout, tentativas e backoff: `83763e2` e [#arquitetura, 12/03/2024](../../contexto/slack/arquitetura.md). | Evidente, mas parâmetros ajustáveis dentro da fila já escolhida. Não é um novo compromisso estrutural estável. |
| Criar fluxo de lista de espera: `7af58ab` e `3f24942`. | Evidente e pode permanecer como requisito. O listener usa a emissão de eventos que já existia; o histórico não demonstra novo limite estrutural. |
| Corrigir fuso de lembrete: `81c9949` e [#geral, 08/11/2022](../../contexto/slack/geral.md). | Evidente como reparo da comparação de horários. Não estabelece uma nova escolha de armazenamento, isolamento ou execução que satisfaça os outros Es. |
| Unificar o cálculo de disponibilidade entre painel e API, em 2025: `e3b2252` e `8cd4f7d`. | É evidente e o serviço reaproveitado permanece. O histórico sustenta a refatoração da mesma regra no monólito, mas não mostra novo limite de serviço nem decisão arquitetural autônoma; o componente entra no HLD. |
