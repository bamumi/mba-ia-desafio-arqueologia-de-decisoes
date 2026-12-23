# ADR-011 — Compartilhar os anexos privados no S3

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-009 — Migração para AWS](ADR-009-migracao-da-vps-para-aws.md)
- **relates to:** [ADR-012 — Sessões no Redis](ADR-012-sessoes-compartilhadas-no-redis.md)

## Contexto

Com duas instâncias atrás do balanceador, o mesmo exame podia abrir ou dar 404. O upload ia para o disco de uma instância e o download podia ir para a outra.

## Opções consideradas

- Manter armazenamento em disco e voltar a uma instância: providência provisória adotada em 10/08 de manhã.
- S3 como armazenamento comum às instâncias.
- **Needs Input:** não há registro de avaliação de outras tecnologias de armazenamento compartilhado.

## Decisão

Guardar os anexos em um bucket S3 privado. Depois de autorizar o download, a aplicação dá acesso temporário por URL pré-assinada, sem publicar o arquivo. O ambiente de desenvolvimento ganhou armazenamento compatível com S3.

## Consequências positivas

- Um anexo recebido por uma instância pôde ser aberto por outra; a equipe testou os dois fluxos alternando de instância depois da mudança.
- O registro de infraestrutura descreveu bucket com bloqueio de acesso público, criptografia e permissão restrita para a aplicação.

## Consequências negativas

- A mudança exigiu copiar aproximadamente 41 mil arquivos, ajustar caminhos e conferir as contagens antes de apagar as cópias locais. O acesso depende do armazenamento compartilhado, não mais de um arquivo disponível no host.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 09:12–11:12; 2021-08-12 10:15–11:40; 2021-08-18 08:50–10:05; 2021-08-19 11:40.
- Commit `72295a3` (2021-08-10), [`docker-compose.yml`](../../docker-compose.yml); commit `1eec607` (2021-08-11), [`config/filesystems.php`](../../config/filesystems.php), [`app/Anexos/ArmazenamentoAnexos.php`](../../app/Anexos/ArmazenamentoAnexos.php).
