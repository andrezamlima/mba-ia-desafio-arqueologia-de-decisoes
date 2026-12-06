# ADR-010: Migração da VPS para a AWS, com serviços gerenciados e aplicação em contêineres atrás de balanceador

## Metadados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (CTO). **Needs Input:** as fontes não dizem quem mais participou.
- **Relações:**
  - Supersedes: [ADR-004](ADR-004-producao-em-vps-unica.md)

## Contexto

Desde 2019, a produção rodava numa VPS única ([ADR-004](ADR-004-producao-em-vps-unica.md)), com Postgres, aplicação, worker e cron no mesmo servidor. Em 2020 já havia sinais de aperto: SMTP lento, Postgres "apertado na VPS de tarde" e disco em 85% (Slack #arquitetura, 2020-02-11, 2020-02-12, 2020-05-06). Em fevereiro de 2020, ao escolher a fila, Rafael tinha dito: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

Em maio de 2021, a aplicação foi preparada para rodar atrás de um balanceador: `TrustProxies` aceitando o proxy e logs indo para `stderr`, como se espera de contêiner (`69b2887`, 2021-05-11). Em 2021-06-07, Rafael registrou no Slack: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

**Needs Input:** nenhuma fonte registra o problema que motivou a migração nem quando ela foi decidida. A discussão não está no Slack nem nas atas exportadas. O `contexto/LEIA-ME.md` avisa que muita conversa aconteceu "em call, em DM ou em ferramentas que já foram canceladas". Os sinais de 2020 citados acima são contexto, não motivo registrado.

## Opções consideradas

**Needs Input:** as fontes não registram as alternativas avaliadas (outro provedor de nuvem, VPS maior, PaaS). Também não registram se, já na AWS, a troca do Redis por SQS foi reavaliada, como Rafael tinha sinalizado em 2020. O que se sabe é que o Redis foi mantido, como ElastiCache (postmortem de 2022-04-12).

## Decisão

Sair da VPS para a AWS:
- **PostgreSQL gerenciado (RDS)**, uma instância;
- **Redis gerenciado (ElastiCache)**, para fila e, a partir de 2021-08, sessões;
- **aplicação e worker em contêineres**, com mais de uma instância da aplicação atrás de um balanceador (a segunda entrou em 2021-08-09);
- **scheduler em contêiner próprio** (`schedule:work`, `d93c79b`), no lugar do crontab da VPS;
- **rota de health check** para o balanceador (`3f8c39d`);
- **deploy por pipeline**, que atualiza o código nas instâncias, roda as migrations e reinicia o worker (postmortem de 2022-04-12). O `scripts/deploy.sh` da VPS foi removido (`cad4e26`).

**Needs Input:** o motivo da decisão (ver Contexto).

## Consequências

### Positivas

- Banco e Redis passaram a ser gerenciados pelo provedor, e a VPS foi desligada em 2021-06-30 (Slack #arquitetura, 2021-06-07).
- A aplicação passou a escalar horizontalmente: duas instâncias atrás do balanceador desde 2021-08-18 (Slack #arquitetura) e na época do postmortem de 2022.

### Negativas

- Rodar mais de uma instância expôs o estado local de cada servidor. Anexos gravados no disco local davam 404 quando o download caía na outra instância, e sessões em arquivo deslogavam usuários. Foi preciso tirar a segunda instância do ar até levar anexos para o S3 ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)) e sessões para o Redis ([ADR-012](ADR-012-sessoes-do-painel-no-redis.md)) (Slack #arquitetura, 2021-08-10).
- O limite de conexões do RDS virou restrição de desenho: pesou contra a opção "um banco por clínica" em 2022 (ata de 2022-05-20).
- O deploy da pipeline troca o código antes de migrar, o que contribuiu para o incidente de 2022-04-12 (postmortem, causa raiz 2).

## Evidências

- **Commits:** `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `routes/web.php`, `scripts/deploy.sh` (removido em `cad4e26`).
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10, 2021-08-18), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura), `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b), `contexto/LEIA-ME.md`.
