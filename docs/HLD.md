# HLD: Horalis (estado atual)

> **Escopo:** a Horalis como ela está no HEAD do repositório (último commit de produto `989d7cc`, 2025-11-18), conferida no código.
> **Origem de cada informação:** tudo o que vem do código está citado por arquivo. O repositório não tem infraestrutura como código, então o que se sabe de **produção** vem de rastros (postmortem de 2022 e Slack até 2025) e aparece marcado como *(rastro)*.
> **Decisões:** cada escolha com ADR vigente leva link para ela. O índice está em [docs/adrs/README.md](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento de consultas. Tecnicamente, o sistema precisa:

- oferecer à **equipe da clínica** (admin, recepção, profissional) um painel web para agenda, pacientes, profissionais, anexos e lista de espera;
- oferecer ao **paciente** uma API estável para o app mobile: login, horários livres, marcação, consulta, cancelamento e reagendamento, sem quebrar versões antigas do app instaladas;
- enviar **lembretes automáticos** antes de cada consulta (24 h), pelo canal com maior chance de leitura, para reduzir faltas;
- **isolar os dados de cada clínica** e proteger dados sensíveis de saúde (LGPD) num banco compartilhado;
- escalar horizontalmente para centenas de clínicas (900 ativas em 2025-02 *(rastro: Slack #geral, 2025-02-03)*), com deploys em que as migrations rodam uma vez para todas as clínicas.

## 2. Arquitetura geral

É um **monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)). O mesmo código roda em três papéis de processo: o **aplicativo web** (PHP-FPM atrás do nginx), o **worker de filas** e o **scheduler**. O painel é renderizado no servidor em Blade. A API REST `/api/v1` mora no mesmo código ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)).

Os dados ficam num **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)) com **schema único e coluna `tenant_id`** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). O **Redis** serve de fila, cache, sessão e trava de deduplicação ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-012](adrs/ADR-012-sessoes-do-painel-no-redis.md)). Os anexos ficam num **armazenamento de objetos S3** ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Os lembretes saem por **WhatsApp Cloud API**, com fallback para **SMS via Twilio** ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md), [ADR-007](adrs/ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md)). Os erros vão para o **Sentry**.

```mermaid
flowchart LR
    equipe([Equipe da clínica<br/>navegador]) -->|HTTPS| lb[Balanceador / nginx]
    app_pac([App do paciente]) -->|HTTPS JSON /api/v1| lb
    lb -->|FastCGI| web[app: Laravel PHP-FPM<br/>painel Blade + API v1]
    sched[scheduler<br/>schedule:work] -->|lembretes:enfileirar| pg[(PostgreSQL)]
    sched -->|enfileira jobs| redis[(Redis<br/>fila, cache, sessão)]
    web --> pg
    web --> redis
    web -->|put/get, URL pré-assinada| s3[(S3<br/>anexos)]
    worker[worker<br/>queue:work] -->|consome notificacoes| redis
    worker --> pg
    worker -->|HTTPS| meta[WhatsApp Cloud API]
    worker -->|HTTPS| twilio[Twilio SMS]
    web -.->|erros| sentry[Sentry]
    worker -.->|erros| sentry
    equipe -.->|download direto por URL assinada| s3
```

### Implantação

| Ambiente | Como roda | Fonte |
|---|---|---|
| Desenvolvimento | `docker-compose.yml`: `nginx` (1.27.5), `app` (imagem `horalis-app:dev`, PHP-FPM 8.2), `worker`, `scheduler` (mesma imagem), `postgres` (16.15), `redis` (7.2.16), `s3` (adobe s3mock 4.7.0, bucket `horalis-anexos`). O `docker/entrypoint.sh` espera o banco, roda `migrate` e `db:seed` e só então marca o contêiner `app` como saudável | código |
| Produção | AWS ([ADR-010](adrs/ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)): RDS PostgreSQL (uma instância), ElastiCache Redis, bucket S3 privado com criptografia e role restrita, duas ou mais instâncias da aplicação atrás de um balanceador, contêiner de worker, deploy por pipeline | *(rastro: postmortem de 2022-04-12; Slack #arquitetura 2021-06-07, 2021-08-10, 2024-02-07)* |

## 3. Componentes

### 3.1 Containers (processos e serviços)

| Container | Tecnologia | Responsabilidade |
|---|---|---|
| **nginx** | nginx 1.27 | Recebe HTTP, serve `public/`, repassa PHP por FastCGI para `app:9000`, gzip e limite de upload de 20 MB (`docker/nginx/default.conf`) |
| **app** | PHP-FPM 8.2, Laravel 10 | Painel web (Blade) e API REST `/api/v1`. Sem estado local: sessão no Redis, anexos no S3 |
| **worker** | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Executa os jobs, hoje o envio dos lembretes ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) |
| **scheduler** | mesma imagem, `php artisan schedule:work` | Dispara `lembretes:enfileirar` a cada 10 min, com `withoutOverlapping` (`app/Console/Kernel.php`) |
| **PostgreSQL** | PostgreSQL 16 (RDS em produção) | Dados de todas as clínicas num schema único com `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) |
| **Redis** | Redis 7.2 (ElastiCache em produção) | Fila `notificacoes` e `default`, cache, sessões do painel, travas `lembretes:enfileirado:{id}` |
| **Armazenamento de objetos** | S3 (s3mock em dev) | Anexos em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |

### 3.2 Componentes internos da aplicação

| Componente | Onde | Papel |
|---|---|---|
| Painel web | `app/Http/Controllers/AgendaController.php`, `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/PacienteController.php`, `app/Http/Controllers/ProfissionalController.php`, `app/Http/Controllers/ListaEsperaController.php`, `app/Http/Controllers/AnexoController.php`, `app/Http/Controllers/Auth/LoginController.php`, `resources/views/` | Telas Blade da equipe |
| API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`, `routes/api.php` | Contrato REST do app do paciente ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)) |
| Autenticação | guard de sessão `web` (painel); Sanctum `auth:sanctum` (API) | Login da equipe por sessão; paciente por token opaco, um por dispositivo ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-do-sanctum.md)) |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` | Define a clínica da requisição a partir do usuário ou do dono do token e filtra os models por `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | Cálculo de horários livres (disponibilidades, bloqueios, feriados, agendamentos), compartilhado entre painel e API |
| Criptografia | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; `app/Criptografia/HashCpf.php` | Dados sensíveis cifrados; busca por CPF via HMAC ([ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload ao S3 e URL pré-assinada de 10 min ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleção por clínica no fuso dela, um job por lembrete, cadeia de canais WhatsApp → SMS ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-007](adrs/ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)) |
| Eventos de domínio | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php` | Listeners síncronos: log da mudança de status e marcação da lista de espera quando há cancelamento |
| Comandos operacionais | `relatorios:faltas`, `pacientes:criptografar` (`app/Console/Commands/`) | Relatório de faltas por clínica e mês; conversão de dados para o formato cifrado (feita em 2022) |
| Relato de erros | `app/Exceptions/Handler.php`, `config/sentry.php` | Integração com o Sentry |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. O navegador chama `GET /agenda` por HTTPS. O balanceador (produção) e o nginx repassam a requisição ao PHP-FPM.
2. O grupo `web` inicia a sessão a partir do Redis e valida o CSRF nos POSTs.
3. `auth` exige um usuário logado. Em seguida `tenant` (`IdentificarTenant`) carrega a clínica do `users.tenant_id` e a coloca no `TenantContext`.
4. O controller consulta os models. O `TenantScope` acrescenta `where tenant_id = ?` a todas as consultas Eloquent dos models com `BelongsToTenant`.
5. A view Blade é renderizada e devolvida como HTML.

### 4.2 API do app do paciente

```mermaid
sequenceDiagram
    participant App as App do paciente
    participant API as app (Laravel /api/v1)
    participant DB as PostgreSQL
    App->>API: POST /api/v1/auth/token {email, senha, clinica, dispositivo}
    API->>DB: tenants por slug; pacientes por e-mail (escopo da clínica)
    API->>DB: insere personal_access_tokens
    API-->>App: 201 {token, tipo: Bearer}
    App->>API: GET /api/v1/horarios (Authorization: Bearer)
    API->>DB: valida token (Sanctum); tenant = clínica do dono do token
    API->>DB: Disponibilidade calcula horários livres
    API-->>App: 200 JSON
    App->>API: POST /api/v1/agendamentos
    API-->>App: 201, ou 409 se o horário já foi ocupado
```

### 4.3 Lembrete de consulta

```mermaid
sequenceDiagram
    participant S as scheduler
    participant DB as PostgreSQL
    participant R as Redis
    participant W as worker
    participant WA as WhatsApp Cloud API
    participant SMS as Twilio
    S->>DB: a cada 10 min, por clínica: agendados/confirmados sem lembrete nas próximas 24h (fuso da clínica)
    S->>R: Cache::add(lembretes:enfileirado:{id}, 1h)
    S->>R: dispatch EnviarLembreteAgendamento(id) na fila notificacoes
    W->>R: consome job (timeout 30s, 3 tentativas, backoff 30/120/300s)
    W->>DB: carrega agendamento, paciente e clínica
    alt paciente aceita WhatsApp
        W->>WA: mensagem por template
        WA-->>W: falha?
        W->>SMS: fallback SMS
    else sem opt-in
        W->>SMS: SMS
    end
    W->>DB: grava lembrete_enviado_em
```

### 4.4 Anexo

Upload: `POST /agendamentos/{id}/anexos` grava o arquivo no S3 e registra uma linha em `anexos`. Download: `GET /anexos/{id}` verifica login e clínica (escopo) e responde com **redirect** para uma URL pré-assinada válida por 10 minutos. O arquivo é baixado direto do S3, sem passar pela aplicação.

## 5. Modelo de dados

Schema único no PostgreSQL. As tabelas de clínica têm `tenant_id` com FK para `tenants` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    tenants ||--o{ agendamentos : ""
    tenants ||--o{ lista_espera : ""
    profissionais ||--o{ disponibilidades : ""
    profissionais ||--o{ bloqueios : "nulo = clínica inteira"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokenable"

    tenants { bigint id string nome string slug string timezone }
    users { bigint id bigint tenant_id string email string papel }
    pacientes { bigint id bigint tenant_id string nome text cpf_cifrado string cpf_hash string telefone string email string senha bool aceita_whatsapp }
    agendamentos { bigint id bigint tenant_id datetime inicio datetime fim string status text notas_clinicas_cifradas string convenio string link_teleconsulta timestamp lembrete_enviado_em }
    anexos { bigint id bigint tenant_id string caminho string nome_original string tipo int tamanho }
    lista_espera { bigint id bigint tenant_id date data_desejada timestamp avisado_em }
```

Observações:
- **Status do agendamento:** `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado` (`app/Models/Agendamento.php`).
- **Campos cifrados:** `pacientes.cpf` (coluna `text`) e `agendamentos.notas_clinicas`. O `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`) é indexado para busca exata ([ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)).
- **Unicidade:** `pacientes (tenant_id, email)`, porque o login do app é por e-mail dentro da clínica.
- **Tabelas de infraestrutura:** `personal_access_tokens` (Sanctum, com `expires_at`), `failed_jobs`, `password_resets`.
- **Horários:** `inicio` e `fim` são gravados no horário local. O "agora" é calculado no fuso de cada clínica (`tenants.timezone`, `Tenant::agora()`).

## 6. Interfaces públicas

### 6.1 API REST para o app do paciente (`routes/api.php`)

Prefixo `/api/v1`, JSON, middleware `throttle:api`. Exceto o login, exige `Authorization: Bearer <token>` ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md), [ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-do-sanctum.md)).

| Método e rota | Uso |
|---|---|
| `POST /api/v1/auth/token` | Troca `email`, `senha`, `clinica` (slug) e `dispositivo` por um token |
| `GET /api/v1/horarios` | Horários livres de um profissional/serviço numa data (rejeita data no passado) |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, paginados |
| `POST /api/v1/agendamentos` | Marca uma consulta (409 se o horário foi ocupado). Com `reagendar_de`, faz o reagendamento: cria o novo agendamento e cancela o anterior na mesma transação (`09c6423`) |
| `DELETE /api/v1/agendamentos/{id}` | Cancela (404 se o agendamento é de outro paciente) |

Compromisso de compatibilidade: mudanças incompatíveis vão para uma `/api/v2`, e a v1 continua viva enquanto houver app antigo instalado. O reagendamento entrou como campo opcional numa rota existente, sem quebrar o contrato.

### 6.2 Painel web (`routes/web.php`)

Login e logout por sessão. Com `auth` e `tenant`: `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes` (lista, busca e ficha), `POST /pacientes`, `/profissionais`, `/lista-espera`.

### 6.3 Saúde e operação

- `GET /health` responde `{"status":"ok"}`. É usada pelo balanceador e não verifica banco nem Redis.
- Comandos Artisan: `lembretes:enfileirar` (agendado), `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar`.

### 6.4 Integrações de saída

| Sistema | Protocolo | Configuração |
|---|---|---|
| Meta WhatsApp Cloud API | HTTPS REST, mensagem por template | `config/lembretes.php` (`whatsapp.*`, `WHATSAPP_*`) |
| Twilio | HTTPS REST | `config/lembretes.php` (`sms.*`, `TWILIO_*`) |
| AWS S3 | HTTPS (API S3) | `config/filesystems.php`, disco `s3` |
| Sentry | HTTPS (SDK) | `config/sentry.php`, `SENTRY_LARAVEL_DSN` |

## 7. Escalabilidade

- **Aplicação sem estado local:** sessão no Redis e anexos no S3 permitem várias instâncias atrás do balanceador ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessoes-do-painel-no-redis.md), [ADR-010](adrs/ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)).
- **Migrations com custo constante por clínica:** com o schema único, o deploy roda `php artisan migrate` uma vez ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). O custo agora depende do tamanho das tabelas, e não do número de clínicas.
- **Trabalho assíncrono:** o envio de lembretes fica fora do ciclo de requisição e do scheduler, e escala com mais workers na fila `notificacoes` ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- **Limites conhecidos:**
  - o banco é uma única instância de RDS *(rastro)*, e o limite de conexões já era preocupação em 2022 (ata de 2022-05-20);
  - o `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 min, e o `withoutOverlapping` faz uma execução lenta pular a próxima;
  - a busca de pacientes é feita no banco. A alternativa com Meilisearch foi testada e revertida em 2023 por não compensar no volume da época (maior clínica com ~30 mil pacientes).

## 8. Segurança

- **Isolamento entre clínicas:** feito na aplicação, por escopo global Eloquent com `tenant_id` e middleware `IdentificarTenant`, com testes de isolamento em `tests/Feature/Tenancy/` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis (LGPD):** CPF e notas clínicas cifrados na aplicação (cast `encrypted`, chave da aplicação); CPF pesquisável só via HMAC com chave separada ([ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)). Em produção, o RDS também tem criptografia de disco *(rastro: e-mail da DPO, 2022-05-03)*.
- **Autenticação:** a equipe entra por sessão (cookie cifrado, CSRF, sessão no Redis, 120 min). O paciente usa token Sanctum opaco por dispositivo, revogável apagando a linha ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-do-sanctum.md)). A senha do app é definida pela recepção e guardada com hash.
- **Anexos:** bucket privado com bloqueio de acesso público, criptografia e role só com put/get *(rastro: Slack #arquitetura 2021-08-10)*. O acesso é por URL pré-assinada de 10 min, emitida só depois de verificar login e clínica ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- **Transporte e borda:** `TrustProxies` aceita qualquer proxy (`'*'`), pensado para rodar atrás do balanceador. O nginx nega arquivos ocultos. A API tem rate limit `throttle:api`.
- **Papéis:** `users.papel` admite `admin`, `recepcao` e `profissional` (ver risco R3).

## 9. Observabilidade

- **Erros:** Sentry (pacote sentry-laravel 4, `app/Exceptions/Handler.php`). `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`, ou seja, sem tracing de performance por padrão. O postmortem de 2022 registra que o Sentry detectou o incidente em 2 minutos.
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`), coletado pelo runtime de contêiner. Eventos de negócio registrados: mudança de status do agendamento (`RegistrarMudancaDeStatus`), aviso da lista de espera e falha de canal de lembrete (`warning` no `CanalComFallback`).
- **Filas:** jobs que falham vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Saúde:** `GET /health`, só liveness.
- **Lacuna:** não há métricas de aplicação no repositório (tamanho da fila, taxa de entrega por canal, tempo do `lembretes:enfileirar`). Os alertas citados no postmortem (regra de volume no Sentry) ficam fora do repositório.

## 10. Riscos

Riscos observados no HEAD. São registro, não decisão nem correção. Onde não há fonte para dizer se o risco já foi tratado fora do repositório, isso está dito.

| # | Risco | Evidência | Efeito possível |
|---|---|---|---|
| R1 | **Isolamento depende de contexto ativo.** O `TenantScope` só filtra quando há tenant no `TenantContext`. Fora de requisições (worker, scheduler, comandos) não há filtro automático. A ata de 2022 previa `tenant_id` no payload dos jobs, mas o job recebe só `agendamentoId` | `app/Tenancy/TenantScope.php`, `app/Jobs/EnviarLembreteAgendamento.php`, [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Um job ou comando novo que consulte models sem filtrar explicitamente por clínica mistura dados de clínicas diferentes |
| R2 | **Consultas que escapam do escopo.** `DB::table` no `pacientes:criptografar`. A ata de 2022 exige revisão obrigatória desses usos, mas não há verificação automatizada | `app/Console/Commands/CriptografarDadosPacientes.php` | Vazamento entre clínicas se o padrão for copiado para código de produto |
| R3 | **Papéis sem autorização.** `users.papel` existe, mas nenhum controller, policy ou middleware consulta o papel | `app/Models/User.php`; busca por `papel` em `app/` | Um profissional pode fazer o que a recepção e o admin fazem no painel |
| R4 | **Tokens da API sem expiração.** `sanctum.expiration = null`. Revogar é manual | `config/sanctum.php` | Token de celular perdido vale até alguém apagá-lo |
| R5 | **Redis concentra fila, cache, sessão e travas.** É ponto único de falha | `.env.example`, `config/session.php`, `config/queue.php` | Indisponibilidade derruba o login do painel e os lembretes ao mesmo tempo |
| R6 | **Canal "log" como padrão.** Se `LEMBRETES_WHATSAPP_DRIVER` ou `LEMBRETES_SMS_DRIVER` faltarem no ambiente, o canal vira `LogCanal` e o lembrete só é registrado em log, sem envio | `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php` | Lembretes silenciosamente não enviados em produção por erro de configuração |
| R7 | **Envio repetido em falha parcial.** O SMS ou WhatsApp pode sair e o job falhar antes de gravar `lembrete_enviado_em`. O retry reenvia | `app/Jobs/EnviarLembreteAgendamento.php`; Slack #arquitetura 2024-03-12 | Paciente recebe lembrete duplicado em instabilidade do provedor |
| R8 | **Dependência de dois provedores externos e de template aprovado na Meta** | [ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | Mudança de política ou de preço afeta o principal mecanismo contra faltas |
| R9 | **Aviso da lista de espera não notifica o paciente.** O listener só marca `avisado_em` e grava log | `app/Listeners/AvisarListaEspera.php` | A equipe ou o paciente podem supor que houve aviso, mas nenhuma mensagem sai |
| R10 | **URL de anexo transferível.** Quem obtém a URL assinada baixa o arquivo por 10 min sem login | `app/Anexos/ArmazenamentoAnexos.php` | Exposição de exame se o link for compartilhado |
| R11 | **Fuso horário.** Horários gravados em hora local e "agora" calculado por clínica. Já houve um bug de 3 h no lembrete (2022-11-08) | `app/Models/Tenant.php`; Slack #geral 2022-11-08 | Regressões de fuso em código novo que use `now()` do banco |
| R12 | **Produção não está no repositório.** Não há IaC, pipeline nem configuração de balanceador no repositório. O retrato de produção vem de rastros de 2021 a 2025, e a [ADR-010](adrs/ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md) tem Needs Input sobre o motivo da AWS | — | Este HLD pode divergir da produção real. Também não se sabe se a pipeline ainda troca o código antes de migrar (causa do incidente de 2022) |
| R13 | **Chaves de desenvolvimento versionadas.** `APP_KEY` e `CPF_HASH_KEY` fixas no `.env.example` | `.env.example` | Se reaproveitadas fora do dev, anulam a criptografia de campo |
| R14 | **`tenant_id` aceita nulo.** A migration de unificação criou `tenant_id` como `nullable` | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Linhas sem clínica ficam invisíveis no escopo ou aparecem em consultas sem contexto |

## Fora do retrato atual

Para quem lê documentos antigos (como o `docs/ARQUITETURA.md` de 2019): os itens abaixo **não existem mais** no HEAD e não devem ser tratados como vigentes. Schema por clínica, `search_path` e `tenants:migrate` ([ADR-003](adrs/ADR-003-um-schema-postgresql-por-clinica.md), substituída). VPS única e `scripts/deploy.sh` ([ADR-004](adrs/ADR-004-producao-em-vps-unica.md), substituída). Lembrete por e-mail síncrono e SMTP ([ADR-005](adrs/ADR-005-lembretes-por-email-enviados-de-forma-sincrona.md), substituída). Disco local de anexos, sessão em arquivo, Mailhog e Meilisearch.
