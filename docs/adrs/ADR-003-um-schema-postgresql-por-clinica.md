# ADR-003: Isolamento de clínicas com um schema PostgreSQL por clínica

## Metadados

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - Depends on: [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - Superseded by: [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

A Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. No kickoff, Helena trouxe a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata do kickoff, §3).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas em cada schema.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. O schema `public` guarda só o que é comum (`tenants` e `users`). Cada clínica tem um schema `clinica_<slug>` com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos. O middleware `DefinirSchemaTenant` identifica a clínica do usuário logado e troca o `search_path` da conexão para `clinica_<slug>, public` (`7a4da6a`). As migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate` (`797ec44`). Uma clínica nova é criada com `tenants:criar` (`47031f4`).

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata do kickoff, §3).

## Consequências

### Positivas

- Uma consulta que esquece o filtro não enxerga outra clínica: o isolamento vem do banco, não do código (`docs/ARQUITETURA.md`).

### Negativas

- Toda migration de tabela da clínica precisa ir para `database/migrations/tenant`. Se for para a pasta normal, a tabela só é criada no `public` e a tela quebra (`docs/ARQUITETURA.md`).
- Cada recurso novo esbarra na pergunta "em qual schema fica?": a tabela de jobs da fila (Slack #arquitetura, 2020-02-12) e a tabela de tokens da API, que exigiu o header `X-Clinica` antes do login (Slack #arquitetura, 2021-02-18).
- O tempo de migration cresce com o número de clínicas. Em 2020, com ~60 clínicas, uma migration levava ~10 minutos. Em 2022-04-12, com 380 schemas, levou 5h30, e as clínicas ainda não migradas ficaram com erro 500 (postmortem de 2022-04-12). Esse incidente motivou a substituição desta decisão pela [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).

## Substituição

Substituída pela [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), decidida em 2022-05-20 e concluída em 2022-06-28 com a remoção do schema por clínica (`827b1b7`). O `DefinirSchemaTenant`, o `GerenciadorSchemas` e o `tenants:migrate` não existem mais no HEAD.

## Evidências

- **Commits:** `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica com `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `827b1b7` (remoção, já na ADR-014).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php` (todos removidos em `827b1b7`), `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§3), `docs/ARQUITETURA.md` (Banco de dados e clínicas), `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md` (2019-05-14, 2020-02-12, 2021-02-18).
