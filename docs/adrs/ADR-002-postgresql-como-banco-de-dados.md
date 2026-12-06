# ADR-002: PostgreSQL como banco de dados

## Metadados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - Relates to: [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md) (o isolamento por schema usa o `search_path` do PostgreSQL; a relação está declarada na ADR-003 como depends on)

## Contexto

O projeto nasceu com o PostgreSQL configurado como conexão padrão. O `.env.example` do commit inicial já traz `DB_CONNECTION=pgsql`, e o `docker-compose.yml` de desenvolvimento sobe um serviço `postgres` (`c5c258b`, 2019-04-01). Na ata do kickoff do dia seguinte, a escolha aparece só como fato consumado: "Banco: Postgres (o Rafael já deixou configurado)".

## Opções consideradas

**Needs Input:** nenhuma fonte registra outras opções avaliadas (MySQL, por exemplo, que é comum com Laravel). Falta saber se houve comparação e quais bancos entraram nela.

## Decisão

Usar PostgreSQL como único banco relacional da aplicação.

**Needs Input:** o motivo da escolha não está em nenhuma fonte. A ata registra só que o Rafael "já deixou configurado". Falta saber por que PostgreSQL: experiência do Rafael, um recurso específico como schemas e `search_path` (usados um mês depois na [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)), custo ou outro critério.

## Consequências

### Positivas

- Permitiu isolar as clínicas por schema com troca de `search_path` por requisição (`7a4da6a`, [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)).
- Continua vigente no HEAD: `postgres:16.15-alpine` no `docker-compose.yml`, RDS em produção (postmortem de 2022-04-12). As versões foram atualizadas sem trocar de tecnologia (`ea99585`, `3962b4f`, `c83bd4a`).

### Negativas

- Enquanto durou o schema por clínica, a aplicação dependeu de um recurso específico do PostgreSQL (`search_path`), o que prendia o modelo de tenancy ao banco.
- **Needs Input:** as fontes não registram outras consequências negativas avaliadas na escolha.

## Evidências

- **Commits:** `c5c258b` (projeto inicial com `DB_CONNECTION=pgsql` e serviço `postgres` no compose), `c83bd4a` (Postgres 16).
- **Arquivos:** `.env.example`, `config/database.php`, `docker-compose.yml`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2, "Outros pontos de stack"), `docs/ARQUITETURA.md` (Banco de dados e clínicas).
