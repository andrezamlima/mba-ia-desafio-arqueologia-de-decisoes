# ADR-009: Autenticação da API com tokens opacos do Laravel Sanctum

## Metadados

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - Depends on: [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)

## Contexto

A API do app do paciente ([ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)) precisava autenticar pacientes, que até então não tinham login no sistema. Um requisito apareceu na discussão: conseguir **derrubar o acesso** de um paciente. "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, Slack #arquitetura, 2021-02-17).

## Opções consideradas

1. **JWT com o pacote jwt-auth (tymon)**, proposto por Beatriz, que já usava no emprego anterior. Para revogar, seria preciso uma blacklist no cache ou um token curto com refresh. Descartado: "aí a gente reinventa sessão em cima de jwt" (Rafael).
2. **Laravel Sanctum**, com token opaco guardado no banco: "revogar é apagar a linha" (Rafael). Além disso, "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Decisão

Opção 2: Sanctum, com **um token por dispositivo** (Slack #arquitetura, 2021-02-17). O paciente troca as credenciais por um token em `POST /api/v1/auth/token`. As demais rotas exigem `auth:sanctum` (`routes/api.php`). A senha do app é definida pela recepção na ficha do paciente (`7e10085`).

## Consequências

### Positivas

- Revogar um acesso é apagar o registro em `personal_access_tokens`.
- Sem dependência de terceiros para autenticação.
- Depois da unificação do banco, o próprio token passou a identificar a clínica: o tenant vem do dono do token (`9356b12`). Assim o app deixou de enviar o header `X-Clinica`.

### Negativas

- Toda requisição autenticada consulta a tabela de tokens no banco, já que o token não carrega estado próprio.
- No modelo de schema por clínica ([ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)), a tabela de tokens ficava no schema da clínica. O paciente precisava informar a clínica no login e no header `X-Clinica` antes de o Sanctum atuar (Slack #arquitetura, 2021-02-18).

## Evidências

- **Commits:** `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `routes/api.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
