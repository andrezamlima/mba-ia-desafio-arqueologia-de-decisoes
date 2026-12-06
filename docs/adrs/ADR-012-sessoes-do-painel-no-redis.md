# ADR-012: Sessões do painel no Redis

## Metadados

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - Depends on: [ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)
  - Relates to: [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) (reaproveita o Redis introduzido para a fila)

## Contexto

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`) (`docs/ARQUITETURA.md`, Autenticação). Quando a segunda instância da aplicação entrou no balanceador, em 2021-08-09 ([ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)), usuários passaram a ser "deslogados do nada": "trocou de instância, perdeu a sessão" (Juliana, Slack #arquitetura, 2021-08-10). O problema foi diagnosticado junto com o dos anexos ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)).

## Opções consideradas

1. **Sessão no Redis**, usando o ElastiCache já existente para a fila.

**Needs Input:** só essa opção aparece nas fontes. Não há registro de que tenham sido avaliadas alternativas como sessão no banco (`database`) ou afinidade de sessão (sticky sessions) no balanceador.

## Decisão

"no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael, Slack #arquitetura, 2021-08-10). Implementado em `4e96d46`, que também levou o cache para o Redis (`config/cache.php`). No HEAD, `config/session.php` tem `redis` como padrão.

## Consequências

### Positivas

- Sessões compartilhadas entre instâncias, sem logout ao trocar de servidor (Slack #arquitetura, 2021-08-18).
- Nenhuma infraestrutura nova: reaproveita o Redis da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

### Negativas

- O Redis passou a concentrar fila, cache e sessões. Uma indisponibilidade dele derruba o login do painel, e não só os lembretes (postmortem de 2022-04-12 registra "Redis gerenciado (ElastiCache) para fila e sessões").

## Evidências

- **Commits:** `4e96d46` (sessões no Redis).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), `docs/ARQUITETURA.md` (Autenticação), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura).
