# ADR-004: Produção em uma VPS única

## Metadados

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - Superseded by: [ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)

## Contexto

O MVP precisava estar em produção para três clínicas em julho de 2019. Na ata do kickoff, a hospedagem aparece entre os "outros pontos de stack": "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups". O e-mail sairia pelo SMTP do provedor da VPS, e os lembretes por cron.

## Opções consideradas

**Needs Input:** nenhuma fonte registra alternativas avaliadas (nuvem pública com serviços gerenciados, PaaS, mais de um servidor). Falta saber se houve comparação.

## Decisão

Toda a produção roda numa **única VPS**: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor (`docs/ARQUITETURA.md`, Infraestrutura). O deploy é feito pelo `scripts/deploy.sh`, com crontab do `schedule:run` em `scripts/crontab` (`48fa4b5`). A partir de 2020, o worker de filas também roda ali, sob supervisor (`scripts/supervisor/horalis-worker.conf`, `e4cf1d5`).

**Needs Input:** o motivo da escolha não está registrado. Falta saber se pesaram custo, simplicidade para três clínicas, familiaridade do Rafael ou outro critério.

## Consequências

### Positivas

- Infraestrutura mínima para o prazo do MVP, operada por uma pessoa (ata do kickoff).

### Negativas

- Os recursos são disputados no mesmo servidor. Em 2020, o SMTP da VPS "fica lento de tarde" (Slack #arquitetura, 2020-02-11) e o Postgres "já fica apertado na VPS de tarde" (2020-02-12).
- A operação depende de uma pessoa: o disco chegou a 85% com dumps antigos de backup que só o Rafael limpava (Slack #arquitetura, 2020-05-06).
- Não há redundância: uma única instância da aplicação.

## Substituição

Substituída pela [ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md). A migração para a AWS terminou em junho de 2021, a VPS foi desligada em 2021-06-30 (Slack #arquitetura, 2021-06-07) e o script de deploy foi removido em `cad4e26`.

## Evidências

- **Commits:** `48fa4b5` (script de deploy na VPS), `e4cf1d5` (worker sob supervisor), `cad4e26` (remove script de deploy da VPS).
- **Arquivos:** `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (removidos em `cad4e26`).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2), `docs/ARQUITETURA.md` (Infraestrutura), `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07).
