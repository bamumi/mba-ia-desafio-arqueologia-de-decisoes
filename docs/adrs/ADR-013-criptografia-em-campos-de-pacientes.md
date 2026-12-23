# ADR-013 — Proteger CPF e notas clínicas nos campos de origem

- **Status:** Accepted
- **Data:** 2022-05-04
- **relates to:** [ADR-014 — Unificação do tenancy](ADR-014-tenancy-public-com-escopo-global.md)

## Contexto

A equipe consultou a DPO sobre unificar as tabelas de clínicas. A preocupação registrada era que o conteúdo de saúde e o CPF não ficassem legíveis numa leitura direta das tabelas. A recepção ainda precisava localizar pacientes por CPF.

## Opções consideradas

- Manter os campos em texto claro: estado anterior, não aceito como base para unificar os dados.
- Proteger os campos na aplicação e manter um valor auxiliar de busca exata de CPF, sem expor o número na tabela.
- **Needs Input:** o e-mail não registra avaliação formal de outras abordagens de armazenamento ou busca.

## Decisão

Criptografar CPF e notas clínicas campo a campo na aplicação, preservar a busca exata de CPF por um índice auxiliar separado e converter os registros existentes antes da unificação.

## Consequências positivas

- Leituras diretas das tabelas deixam de retornar CPF e notas clínicas em texto claro, mantendo a busca de igualdade necessária à recepção. O histórico contém testes para os dois comportamentos.

## Consequências negativas

- O CPF criptografado não pode ser pesquisado diretamente como antes. É necessário manter o valor auxiliar e converter a base existente.
- A ata afirma que a mudança no código estava em produção desde 17/05, mas ainda tinha como pendência confirmar a conversão em todos os schemas. **Needs Input:** registro da conclusão dessa checagem específica.

## Evidências

- [E-mail da DPO e resposta de Rafael](../../contexto/emails/2022-05-03-dpo-criptografia.md), 2022-05-03 e 2022-05-04 09:15; [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md#condição-para-a-migração), seção Condição para a migração.
- Commits `1be1d22` (2022-05-10), [`app/Models/Paciente.php`](../../app/Models/Paciente.php) e [`app/Models/Agendamento.php`](../../app/Models/Agendamento.php); `98ff77d` (2022-05-12), [`app/Http/Controllers/PacienteController.php`](../../app/Http/Controllers/PacienteController.php), busca exata; `1896d92` (2022-05-17), `app/Console/Commands/CriptografarDadosPacientes.php`; `0b019de` (2022-05-24), [`tests/Feature/CriptografiaTest.php`](../../tests/Feature/CriptografiaTest.php).
