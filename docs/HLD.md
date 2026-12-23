# Horalis — High Level Design

**Recorte:** código do repositório-base no commit `683762f`. Este documento descreve o comportamento implementado, a topologia reproduzível no Compose de desenvolvimento e, quando indicado, o que os relatos históricos registram sobre a operação. [Contexto C1](c4/horalis-c1.puml) · [Contêineres C2](c4/horalis-c2.puml) · [Componentes C3](c4/horalis-c3.puml) · [Decisões](adrs/README.md).

## Objetivo técnico

Oferecer agenda, cadastros e anexos a equipes de clínicas em um SaaS multitenant. Permitir que o paciente consulte horários e gerencie seus próprios agendamentos via API e desacoplar o envio de lembretes da requisição web.

## Arquitetura geral

Monólito PHP 8.2 / Laravel 10 ([ADR-001: monólito e Blade](adrs/ADR-001-monolito-laravel-com-blade.md)). O painel usa Blade, renderizado no servidor; a API REST fornece JSON para um app do paciente externo a este repositório ([ADR-007: versionamento REST](adrs/ADR-007-api-rest-versionada-na-url.md)). Aplicação HTTP, scheduler e worker compartilham código e imagem no Compose, mas são processos separados. PostgreSQL guarda os dados relacionais em tabelas compartilhadas por clínica; Redis mantém sessões, cache e filas no perfil de desenvolvimento. Os binários dos anexos ficam em armazenamento compatível com S3.

**Operação relatada, não inventário atual:** o [Slack de arquitetura](../contexto/slack/arquitetura.md#L105) registra a migração da VPS para AWS em 2021 (RDS, ElastiCache, aplicação e worker). O [postmortem](postmortems/2022-04-12-deploy-travado.md#L27) confirma RDS, Redis/ElastiCache e Sentry em 2022; o Slack registra adoção de S3 e sessões Redis. Não há no HEAD definição de produção que confirme o executor dos processos, número de réplicas, terminação TLS ou política de backup atual. Veja a [ADR-009: migração para AWS](adrs/ADR-009-migracao-da-vps-para-aws.md).

## Componentes e contêineres

| Contêiner no Compose | Tecnologia e responsabilidade |
|---|---|
| `nginx` | Nginx 1.27; expõe HTTP em `:8080` no host, serve arquivos estáticos e repassa PHP via FastCGI para `app:9000`. |
| `app` | PHP 8.2 / Laravel 10 / PHP-FPM; controladores Blade e API V1, autenticação, contexto da clínica, agenda, eventos e anexos. |
| `scheduler` | CLI Laravel, `schedule:work`; a cada 10 min dispara o comando que consulta os próximos agendamentos e põe os elegíveis na fila. |
| `worker` | CLI Laravel, `queue:work redis --queue=notificacoes,default`; consome jobs e aciona os canais de lembrete. |
| `postgres` | PostgreSQL 16; dados relacionais do negócio, tokens e configuração de persistência de falhas da fila. |
| `redis` | Redis 7.2 / Predis; fila, cache, trava de recorrência do scheduler e sessões do painel, conforme `.env.example`. |
| `s3` | Adobe S3Mock 4.7, substituto de S3 **somente para desenvolvimento**, exposto em `:9090` no host para acesso do navegador. |

Decisões vigentes: [fila e worker Redis](adrs/ADR-005-fila-redis-com-worker-dedicado.md) · [scheduler próprio](adrs/ADR-010-scheduler-em-conteiner-proprio.md) · [anexos em S3](adrs/ADR-011-anexos-compartilhados-no-s3.md) · [sessões no Redis](adrs/ADR-012-sessoes-compartilhadas-no-redis.md).

Fontes: [Compose](../docker-compose.yml), [Dockerfile](../docker/Dockerfile), [Nginx](../docker/nginx/default.conf), [Composer](../composer.json), [ambiente de exemplo](../.env.example). Os componentes internos da aplicação e suas relações constam no [C3](c4/horalis-c3.puml).

## Fluxos de requisição e processamento

1. **Painel:** navegador → Nginx → PHP-FPM → sessão Laravel. Após login da equipe, `IdentificarTenant` define a clínica pelo usuário autenticado; o escopo Eloquent aplica `tenant_id`. O painel consulta a agenda e renderiza HTML. Na criação, valida IDs no tenant, calcula o fim pela duração do serviço e checa bloqueio do dia e conflito antes de gravar.
2. **API:** na emissão de token, resolve a clínica pelo slug e autentica o paciente dessa clínica; retorna um token Bearer Sanctum. Rotas protegidas passam por autenticação e resolução do tenant. A consulta de horários considera profissional, serviço, data e regras de disponibilidade. Na criação, uma transação bloqueia a linha do profissional, verifica sobreposição e revalida o horário disponível; devolve 409 para concorrência de horário ou 422 para horário fora da agenda. No reagendamento, cria o novo registro e marca o anterior como cancelado nessa transação. Listagem e cancelamento são restritos aos agendamentos do próprio paciente.
3. **Anexos:** upload autenticado no painel (PDF/JPG/JPEG/PNG/TXT, limite de validação de 10 MiB); aplicação grava objeto via API S3 e metadados no PostgreSQL. Download passa pela autorização no painel e retorna um redirecionamento para URL temporária (10 min); o navegador baixa o objeto diretamente no endpoint de armazenamento, sem trafegar o binário pelo PHP nesse fluxo.
4. **Lembretes:** scheduler consulta registros ativos sem lembrete nas próximas 24 h; deduplicação temporária por cache antes de enfileirar. Worker revalida a elegibilidade, tenta WhatsApp Cloud quando aplicável e depois SMS via Twilio conforme configuração e falha/elegibilidade; grava `lembrete_enviado_em` após sucesso. Os dois canais usam driver de log por padrão local e não entregam mensagens reais nesse modo.
5. **Mudança de status:** evento de domínio alimenta log; no cancelamento, o listener busca entradas compatíveis da lista de espera, registra `avisado_em` e escreve log. Esse listener não envia WhatsApp ou SMS por si só.

Decisões vigentes: [interface de canais](adrs/ADR-006-interface-de-canais-de-lembrete.md) · [WhatsApp e fallback SMS](adrs/ADR-016-whatsapp-cloud-com-fallback-sms.md).

Fontes: [tenancy](../app/Http/Middleware/IdentificarTenant.php), [agenda do painel](../app/Http/Controllers/AgendamentoController.php), [API de agendamentos](../app/Http/Controllers/Api/V1/AgendamentoController.php), [anexos](../app/Anexos/ArmazenamentoAnexos.php), [scheduler](../app/Console/Kernel.php), [enfileiramento](../app/Console/Commands/EnfileirarLembretes.php), [worker](../app/Jobs/EnviarLembreteAgendamento.php), [canais](../config/lembretes.php), [listener](../app/Listeners/AvisarListaEspera.php).

## Modelo de dados

- **Clínica:** `tenants` identifica a clínica e o slug; `users` representa usuários da equipe vinculados à clínica. `pacientes` representa cadastro e identidade do app; unicidade de e-mail de paciente por tenant.
- **Agenda:** `profissionais` têm faixas semanais em `disponibilidades`; `bloqueios` podem atingir um profissional ou a clínica. `servicos` definem a duração. `agendamentos` relacionam paciente, profissional e serviço, com início, fim, status e dados opcionais de teleconsulta, convênio e notas clínicas.
- **Anexos e espera:** `anexos` liga metadados e chave do objeto ao agendamento. `lista_espera` liga paciente à clínica, com data desejada e filtros opcionais de profissional e serviço.
- **Infraestrutura:** `personal_access_tokens` armazena tokens Sanctum; `failed_jobs` registra falhas persistidas de jobs. Objetos binários não estão no PostgreSQL.

Fontes: [migrations](../database/migrations), [modelos](../app/Models), [remoção da coluna de schema](../database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php).

## Interfaces públicas

**Base local:** `http://localhost:8080`. URL pública de produção não comprovada por configuração versionada.

| Interface | Métodos e caminhos |
|---|---|
| Saúde, sem autenticação | `GET /health` retorna `{"status":"ok"}`. |
| Sessão do painel | `GET /login`, `POST /login`; `POST /logout` autenticado. |
| Painel autenticado | `GET /` (redireciona para `/agenda`), `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais`, `GET /lista-espera`. |
| API pública de autenticação | `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo` opcional; responde 201 para sucesso. |
| API Bearer | `GET /api/v1/horarios` com `profissional_id`, `servico_id`, `data`; `GET /api/v1/agendamentos`; `POST /api/v1/agendamentos` (opcionalmente `reagendar_de`); `DELETE /api/v1/agendamentos/{id}` cancela sem excluir o registro, resposta 204. |

Integrações de saída: API S3 compatível; Graph API do WhatsApp Cloud (`POST https://graph.facebook.com/{versao}/{phone_number_id}/messages`); Twilio SMS (`POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`); Sentry SDK quando DSN configurado. E-mail/SMTP não é o fluxo atual de lembretes, e o código não hospeda videoconferência (guarda/usa o link de teleconsulta).

Fontes: [rotas web](../routes/web.php), [rotas API](../routes/api.php), [prefixo e limite](../app/Providers/RouteServiceProvider.php), [integrações de lembrete](../app/Lembretes/Canais).

## Escalabilidade

Sessão compartilhada e armazenamento externo permitem discutir expansão de réplicas HTTP sem arquivos de aplicação em disco compartilhado; consumidores de fila escalam separadamente do tráfego web. Isso é uma propriedade do desenho, não evidência de autoscaling ou HA em produção. O Compose contém uma instância por serviço e o scheduler usa `withoutOverlapping()`. O modelo compartilhado evita repetir migrations por schema, mas PostgreSQL e Redis concentram carga operacional. A criação via API serializa reservas concorrentes para o mesmo profissional, não para todos os profissionais.

## Segurança

Painel com autenticação por sessão, regeneração após login e CSRF nas rotas web; API com Bearer Sanctum, middleware do tenant, escopo do paciente nas reservas e limitação de 60 requisições/minuto por identidade quando disponível, IP caso contrário. O tenant vem da identidade, não de um cabeçalho desenhado pelo cliente. CPF e notas clínicas têm casts de criptografia; CPF possui índice auxiliar por hash para busca exata, e senhas são guardadas como hash. Objetos são registrados em caminhos segregados por tenant; o acesso de download é concedido por URL de curta duração depois da verificação da aplicação. Variáveis de ambiente no exemplo são para desenvolvimento; chaves reais, políticas de storage, TLS externo e governança de logs exigem verificação de produção. Não se deduz conformidade LGPD só desses controles.

Decisões vigentes: [tokens Sanctum por dispositivo](adrs/ADR-008-tokens-sanctum-por-dispositivo.md) · [criptografia de campos](adrs/ADR-013-criptografia-em-campos-de-pacientes.md) · [tenancy com escopo global](adrs/ADR-014-tenancy-public-com-escopo-global.md).

Fontes: [kernel HTTP](../app/Http/Kernel.php), [login](../app/Http/Controllers/Auth/LoginController.php), [escopo](../app/Tenancy/TenantScope.php), [Paciente](../app/Models/Paciente.php), [Agendamento](../app/Models/Agendamento.php).

## Observabilidade

Logs Laravel configuráveis (`stderr` no exemplo), com eventos de status, lista de espera e fallback de canais. Sentry é integrado/configurável e aparece no relato do incidente; veja [ADR-004](adrs/ADR-004-sentry-para-erros.md). O DSN está vazio e tracing com amostragem zero no exemplo. A resposta de `/health` é rasa: não verifica PostgreSQL, Redis, storage ou fila. O healthcheck de `app` no Compose verifica `/tmp/horalis-pronto`, criado pelo entrypoint após migrations e seed; PostgreSQL e Redis têm checks próprios. Não há evidência de painel de métricas, SLO ou cobertura atual de alertas no HEAD.

Fontes: [logging](../config/logging.php), [Sentry](../config/sentry.php), [entrypoint](../docker/entrypoint.sh), [Compose](../docker-compose.yml).

## Riscos

| Risco observado no desenho | Controle/limite observado ou ponto a verificar |
|---|---|
| Isolamento na aplicação em tabelas compartilhadas | Escopo Eloquent depende de contexto ativo; rotinas globais precisam de filtro explícito quando atuam por clínica. Preservar testes de segregação também para novos caminhos administrativos. |
| Concorrência na agenda por caminhos distintos | A API usa transação e bloqueio de linha; o fluxo web faz leitura de conflito seguida de inserção sem a mesma transação/trava. Não assumir garantia global contra sobreposição. |
| Lembrete duplicado ou atrasado em falha parcial | Há cache de deduplicação, rechecagem e retentativas; envio externo e registro local não são uma única operação atômica. |
| Objeto e metadado em sistemas distintos | Upload S3 e insert no banco são operações separadas; verificar rotina de reconciliação de arquivos órfãos e política de retenção em produção. |
| Sinal de saúde excessivamente otimista | `/health` não testa dependências; documentar critérios de disponibilidade operacional e monitoração da fila. |
