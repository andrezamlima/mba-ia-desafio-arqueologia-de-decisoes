# Decisões arquiteturais da Horalis (ADRs)

Este é o ponto de entrada das decisões arquiteturais da Horalis de 2019 a 2025, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`).

- Formato: MADR, em português. Os status seguem o curso: Proposed, Accepted, Rejected, Deprecated, Superseded.
- A data de cada ADR é a da decisão. Ela coincide com um commit ou rastro citado na própria ADR.
- **Needs Input** marca o que as fontes não respondem. **Divergência entre fontes** registra onde elas discordam e qual foi adotada.
- O retrato do sistema atual está no [HLD](../HLD.md) e nos [diagramas C4](../c4/).
- O arquivo [`_mapeamento.md`](_mapeamento.md) é o rascunho de trabalho que originou estas ADRs. Não é uma ADR.

## Linha do tempo

| # | Data | Título | Status | Relações |
|---|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) | 2019-04-01 | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | relates to 008 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | 2019-04-01 | PostgreSQL como banco de dados | Accepted | relates to 003 |
| [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md) | 2019-04-02 | Isolamento de clínicas com um schema PostgreSQL por clínica | Superseded | depends on 002; superseded by 014 |
| [ADR-004](ADR-004-producao-em-vps-unica.md) | 2019-04-02 | Produção em uma VPS única | Superseded | superseded by 010 |
| [ADR-005](ADR-005-lembretes-por-email-enviados-de-forma-sincrona.md) | 2019-06-04 | Lembretes por e-mail enviados de forma síncrona por um comando agendado | Superseded | superseded by 006 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | 2020-02-12 | Fila no Redis com worker dedicado para o envio dos lembretes | Accepted | supersedes 005 |
| [ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md) | 2020-03-10 | Lembretes por SMS via Twilio, com o provedor atrás da interface `CanalLembrete` | Accepted | depends on 006; amended by 015 |
| [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) | 2021-02-17 | API REST no monólito, versionada na URL (`/api/v1`), para o app do paciente | Accepted | relates to 001 |
| [ADR-009](ADR-009-autenticacao-da-api-com-tokens-do-sanctum.md) | 2021-02-17 | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | depends on 008 |
| [ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md) | 2021-06-07 | Migração da VPS para a AWS, com serviços gerenciados e aplicação em contêineres atrás de balanceador | Accepted | supersedes 004 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no S3, com download por URL pré-assinada | Accepted | depends on 010 |
| [ADR-012](ADR-012-sessoes-do-painel-no-redis.md) | 2021-08-10 | Sessões do painel no Redis | Accepted | depends on 010; relates to 006 |
| [ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) | 2022-05-04 | Criptografia em nível de campo de CPF e notas clínicas, com hash do CPF para busca | Accepted | relates to 014 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | supersedes 003; depends on 013 |
| [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS | Accepted | amends 007 |

### Onde as fontes não bastam

| ADR | Needs Input | Divergência entre fontes |
|---|---|---|
| 001 | — | `ARQUITETURA.md` previa microsserviço da agenda; o código mostra monólito |
| 002 | Motivo e alternativas da escolha do PostgreSQL | — |
| 004 | Motivo e alternativas da VPS | — |
| 005 | Alternativas ao envio síncrono | — |
| 007 | Outros provedores de SMS avaliados | — |
| 008 | — | `ARQUITETURA.md` previa GraphQL; Slack e código mostram REST |
| 010 | Motivo, alternativas e participantes da migração para a AWS | — |
| 011 | Alternativas ao S3 | — |
| 012 | Alternativas ao Redis para sessão | — |
| 014 | — | **Motivo da unificação**: ata de 2022 (deploy) × Slack de 2023 (economia de RDS); adotada a ata |

### Linha do tempo visual

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel + Blade
         : ADR-002 PostgreSQL
         : ADR-003 Schema por clínica
         : ADR-004 VPS única
         : ADR-005 Lembrete por e-mail síncrono
    2020 : ADR-006 Fila Redis + worker
         : ADR-007 SMS Twilio + CanalLembrete
    2021 : ADR-008 API REST /api/v1
         : ADR-009 Sanctum
         : ADR-010 Migração para AWS
         : ADR-011 Anexos no S3
         : ADR-012 Sessões no Redis
    2022 : ADR-013 Criptografia de CPF e notas
         : ADR-014 Schema único com tenant_id
    2023 : ADR-015 WhatsApp com fallback SMS
```

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs, uma seta por par. Em vermelho, as ADRs com status Superseded.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Lembrete e-mail síncrono"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>SMS Twilio + CanalLembrete"]
    ADR008["ADR-008<br/>API REST /api/v1"]
    ADR009["ADR-009<br/>Sanctum"]
    ADR010["ADR-010<br/>AWS gerenciada"]
    ADR011["ADR-011<br/>Anexos no S3"]
    ADR012["ADR-012<br/>Sessões no Redis"]
    ADR013["ADR-013<br/>Criptografia de campo"]
    ADR014["ADR-014<br/>Schema único + tenant_id"]
    ADR015["ADR-015<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR014 -->|supersedes| ADR003
    ADR010 -->|supersedes| ADR004
    ADR006 -->|supersedes| ADR005
    ADR007 -->|depends on| ADR006
    ADR015 -->|amends| ADR007
    ADR008 -->|relates to| ADR001
    ADR009 -->|depends on| ADR008
    ADR011 -->|depends on| ADR010
    ADR012 -->|depends on| ADR010
    ADR012 -->|relates to| ADR006
    ADR014 -->|depends on| ADR013

    classDef superseded fill:#fde2e2,stroke:#c0392b,color:#7b241c
    class ADR003,ADR004,ADR005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: pela regra dos 3 Es, uma decisão só vira ADR se for **estrutural** (molda a arquitetura e é cara de reverter), **evidente** (há registro de que foi decidida) e **estável** (durou e moldou o que veio depois). Cada item abaixo falha em pelo menos um E.

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|---|
| POC de busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `c99efbb`, `307e564`, `a9de541`; `contexto/slack/geral.md` (2023-05-09 e 2023-06-06) | Sim | Sim | **Não** | Foi um experimento de duas semanas ("é teste. duas semanas e a gente decide"), revertido por completo sem deixar nada no HEAD. Experimento descartado não vira ADR, nem como Rejected. A conclusão "a busca no banco dá conta" não muda a arquitetura |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não** | Sim | Sim | Ferramenta de formatação de código. Não afeta componentes, dados nem integrações |
| Upgrades de Laravel/PHP (6, 8, 9 e 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não** | Sim | Sim | Manutenção de versão dentro da mesma stack. A decisão estrutural é a [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) |
| Atualização de versões do Postgres e do Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Não** | Sim | Sim | Troca de versão sem troca de tecnologia ([ADR-002](ADR-002-postgresql-como-banco-de-dados.md), [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não** | Sim | Sim | Ajuste de configuração operacional dentro da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md); registrado nela como consequência |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (comparar com `16d93d2`) | **Não** | **Não** | — | Desde `16d93d2`, a `FabricaDeCanais` já não instanciava o `EmailCanal`. O commit só apaga código morto. A mudança real de canais está na [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não** | **Não** | Sim | Padrão local do framework, com listeners síncronos que gravam log e marcam a lista de espera. Não muda a topologia, e nenhum rastro discute a escolha |
| Extração da disponibilidade para `App\Agenda\Disponibilidade` | `e3b2252`, `8cd4f7d` | **Não** | Sim | Sim | Refatoração interna para reaproveitar código entre o painel e a API, sem mudar comportamento nem estrutura |
| Sentry para rastrear erros | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | **Não** | **Não** | Sim | Ferramenta de operação, substituível sem tocar na arquitetura. Nenhuma fonte registra a escolha como decisão. Aparece no [HLD](../HLD.md) (observabilidade) e no C4 como sistema externo |
| API GraphQL e microsserviço da agenda | `docs/ARQUITETURA.md` (Próximos passos), commit `dd800dc` | Sim | **Não** | **Não** | Intenções de 2019 que nunca foram decididas nem implementadas. Ficaram registradas como divergência nas ADRs [001](ADR-001-monolito-laravel-com-telas-blade.md) e [008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) |
| Janela de deploy fora do horário comercial e congelamento de fim de ano | `docs/postmortems/2022-04-12-deploy-travado.md` (Ações); `contexto/slack/geral.md` (2022-12-15, 2024-12-13) | **Não** | Sim | Sim | Regra de processo de release, não de arquitetura |
| Entrypoint que espera o Postgres e roda migrations; remoção do Mailhog | `eff7ee9`, `9ca4b39` | **Não** | Sim | Sim | Ajustes do ambiente de desenvolvimento, sem efeito na arquitetura do produto |
