# ADR-015: Não adotar Scout e Meilisearch na busca de pacientes

- Status: Rejected
- Data: 2023-06-06

## Contexto e problema

Clínicas grandes relataram que erros de digitação e nomes sem acentos podiam impedir a recepção de encontrar um paciente. Em 9 de maio, a equipe autorizou um teste de duas semanas com Laravel Scout e Meilisearch, sem aprovar a adoção. Durante a prova de conceito, uma reinicialização do Meilisearch deixou o índice de uma clínica desatualizado; novos pacientes não apareciam, e foi necessário reindexar.

## Opções consideradas

- Adotar Laravel Scout com Meilisearch em contêiner separado, indexando os pacientes para tolerar variações na grafia.
- Manter a busca no banco; se necessário, melhorar o filtro de nome sem adicionar um serviço de busca.

## Decisão

A proposta de adotar Scout e Meilisearch foi rejeitada. Com cerca de 30 mil pacientes na maior clínica, a equipe considerou pequena a diferença para o volume de então. O ganho não justificava manter um índice separado, reindexar em caso de falha, configurar alertas e cuidar de backups. A decisão foi reverter o experimento, não negar a existência do problema de busca.

## Consequências

- **Positivas:** a busca voltou ao banco, sem depender de um índice externo, de um contêiner adicional ou de rotinas de reindexação para exibir pacientes.
- **Negativas:** a tolerância adicional a erros e à falta de acentos não foi incorporada por essa via. Melhorar o filtro existente foi sugerido, sem compromisso de implementação no rastro.

## Evidências

- [#geral, 09/05 a 07/06 de 2023](../../contexto/slack/geral.md#L65-L81): autorização do teste, índice desatualizado, decisão de reverter em 06/06 e desligamento do contêiner em 07/06.
- POC: `a08461fc0cb50af41cc54b34c174871369376799` introduziu o POC com Scout, incluindo `app/Models/Paciente.php`, `composer.json` e `config/scout.php`; `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` adicionou o serviço em `docker-compose.yml`; `8629f57bfac93805951caaa655e00a959f5058b8` completou a indexação e alterou `app/Http/Controllers/PacienteController.php`.
- Reversões em 06/06: `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b`. As referências aos arquivos do POC são históricas, não indicações de que o serviço existe no HEAD.

## Needs Input

Faltam os números prometidos no início do teste (qualidade dos resultados, tempo de resposta e limiar em que o ganho justificaria reavaliar a decisão). O rastro sustenta a avaliação qualitativa, não um benchmark.
