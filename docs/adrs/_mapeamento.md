# Mapeamento de decisões (artefato intermediário)

> Rascunho de trabalho. Não é ADR. Serve de base para escrever as ADRs, o índice e o README do processo.
> Commit-base do desafio: `683762f`. Todos os hashes abaixo foram conferidos com `git show`.

## Fontes lidas

| Fonte | Data | O que traz |
|---|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md` | 2019-04-02 | Monólito Laravel + Blade (com motivo e alternativa), Postgres (sem motivo), VPS (sem motivo), schema por clínica (motivo LGPD + alternativa `clinica_id`), lembrete por cron |
| `docs/ARQUITETURA.md` | 2019-06/07 (`fd9a487`, `dd800dc`) | Retrato de 2019: schema por clínica, lembrete síncrono, disco local, sessão em arquivo, VPS. "Próximos passos": GraphQL e microsserviço da agenda (nunca implementados) |
| `contexto/slack/arquitetura.md` | 2019-05 a 2025-03 | Fila Redis (motivo + alternativas), SMS/interface de canal, API v1 + Sanctum (motivo + alternativas), migração AWS (só o fato, sem motivo), S3 + sessão Redis, ajuste de timeouts |
| `docs/postmortems/2022-04-12-deploy-travado.md` | 2022-04-14 | Causa do fim do schema por clínica; infra de 2022 (RDS, ElastiCache, 2 instâncias, worker, Sentry) |
| `contexto/emails/2022-05-03-dpo-criptografia.md` | 2022-05-03/04 | Criptografia de campo + hash do CPF como condição para unificar |
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | 2022-05-20 | Opções (a)–(d), escolha de `tenant_id` + escopo global, motivo = deploy, "economia não foi motivo" |
| `contexto/slack/geral.md` | 2022-01 a 2025-07 | Bug de fuso pós-unificação, Pint, POC Meilisearch revertida, WhatsApp (motivo + alternativas BSP), **Helena/Thiago dizendo que a unificação foi para economizar RDS** |

## ADRs propostas (15)

| # | Data | Decisão | Evidência (commit / arquivo) | Rastro do porquê | Needs Input | Divergência | Relações | Status |
|---|---|---|---|---|---|---|---|---|
| 001 | 2019-04-01 | Monólito Laravel com telas Blade, sem front separado | `c5c258b`, `92b00f0`; `resources/views/`, `composer.json` | Ata kickoff §2 (prazo de 3 meses, domínio do time; Node+React descartado) | — | ARQUITETURA.md previa separar a agenda em microsserviço em 2020: nunca ocorreu (HEAD segue monólito) | — | Accepted |
| 002 | 2019-04-01 | PostgreSQL como banco de dados | `c5c258b` (`.env.example` com `DB_CONNECTION=pgsql`); `config/database.php`, `docker-compose.yml` | Ata kickoff só registra "Postgres (o Rafael já deixou configurado)" | **Por que Postgres e quais alternativas** | — | — | Accepted |
| 003 | 2019-04-02 | Isolamento de clínicas com um schema PostgreSQL por clínica (`search_path`) | `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`; `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php` (ambos removidos em `827b1b7`) | Ata kickoff §3 (orientação do advogado, LGPD; alternativa `clinica_id` descartada); ARQUITETURA.md | — | — | depends on 002; superseded by 014 | Superseded |
| 004 | 2019-04-02 | Produção numa VPS única (nginx, PHP-FPM, Postgres e cron no mesmo servidor) | `48fa4b5`; `scripts/deploy.sh` (removido em `cad4e26`) | Ata kickoff §2 ("uma VPS contratada pelo Rafael") e ARQUITETURA.md, sem motivo | **Por que VPS, alternativas avaliadas** | — | superseded by 010 | Superseded |
| 005 | 2019-06-04 | Lembretes por e-mail enviados de forma síncrona por comando agendado (`lembretes:enviar`) | `2187466`; `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `app/Console/Kernel.php` | Ata kickoff ("comando agendado no cron"), Slack 2019-06-03 ("por enquanto síncrono mesmo, são 3 clínicas"), ARQUITETURA.md | Alternativas não registradas em 2019 | — | superseded by 006 | Superseded |
| 006 | 2020-02-12 | Fila no Redis com worker dedicado; comando vira `lembretes:enfileirar`, um job por lembrete na fila `notificacoes` | `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`; `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php` | Slack #arquitetura 2020-02-11/12 (lembrete duplicado; database e SQS descartados; `withoutOverlapping` só como paliativo) | — | — | supersedes 005 | Accepted |
| 007 | 2020-03-10 | Lembrete por SMS (Twilio) no lugar do e-mail, com o provedor atrás da interface `CanalLembrete` | `850b301`, `8aad430`, `ecca671`; `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php` | Slack #arquitetura 2020-03-10 (faltas de 22%; "melhorar só o e-mail" descartado; interface pensando no WhatsApp) | Outros provedores de SMS além do Twilio não aparecem como avaliados | — | depends on 006; amended by 015 | Accepted |
| 008 | 2021-02-17 | API REST no próprio monólito, versionada na URL (`/api/v1`) para o app do paciente | `4381c6b`, `c1f87bc`, `5d1b376`; `routes/api.php`, `app/Http/Controllers/Api/V1/` | Slack #arquitetura 2021-02-17 (app de loja não força atualização; versão no header descartada) | — | ARQUITETURA.md (2019) previa API **GraphQL**; a fonte de 2021 decide REST. Adotada a fonte de 2021 (decisão efetiva, confirmada pelo código) | relates to 001 | Accepted |
| 009 | 2021-02-17 | Autenticação da API com tokens opacos do Sanctum (um token por dispositivo) | `4381c6b`, `e75f608`, `9356b12`; `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php` | Slack #arquitetura 2021-02-17 (JWT/tymon descartado por revogação) | — | — | depends on 008 | Accepted |
| 010 | 2021-06-07 | Saída da VPS para AWS com serviços gerenciados (RDS, ElastiCache) e aplicação em contêineres atrás de balanceador; scheduler em contêiner próprio | `69b2887`, `cad4e26`, `d93c79b`, `3f8c39d`; `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml` | Slack #arquitetura 2021-06-07 só registra o fato ("migração terminou na sexta") | **Motivo da migração, alternativas, por que AWS** | — | supersedes 004 | Accepted |
| 011 | 2021-08-10 | Anexos no S3 (bucket privado) com download por URL pré-assinada (`temporaryUrl`) | `72295a3`, `1eec607`, `220dd2e`; `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` | Slack #arquitetura 2021-08-10 (anexo 404 com 2 instâncias) | Alternativas (disco compartilhado, sessão fixa no balanceador) não foram discutidas | — | depends on 010 | Accepted |
| 012 | 2021-08-10 | Sessões do painel no Redis (`SESSION_DRIVER=redis`) | `4e96d46`; `config/session.php` | Slack #arquitetura 2021-08-10 (logout aleatório com 2 instâncias) | Alternativas não discutidas | — | depends on 010; relates to 006 | Accepted |
| 013 | 2022-05-04 | Criptografia em nível de campo de `cpf` e `notas_clinicas` (cast `encrypted`) + `cpf_hash` HMAC para busca | `1be1d22`, `98ff77d`, `1896d92`, `0b019de`; `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php` | E-mail DPO 2022-05-03 + resposta de Rafael 2022-05-04; ata 2022-05-20 ("condição") | — | — | — (a 014 depende dela) | Accepted |
| 014 | 2022-05-20 | Schema único com `tenant_id`, trait `BelongsToTenant` com escopo global e middleware `IdentificarTenant` | `396964c`, `e75b0d0`, `08fab1a`, `f61f605`, `827b1b7`, `9356b12`; `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Postmortem 2022-04-12; ata 2022-05-20 (opções a–d); e-mail DPO | — | **Motivo**: ata 2022-05-20 = deploy/migrations ("economia não foi motivo"); Slack #geral 2023-10-17 (Helena e Thiago) = economizar RDS. **Adotada a ata**: contemporânea, escrita na reunião de decisão, com os decisores, e trata do assunto de forma explícita. O Slack é de 17 meses depois e foi escrito para montar um slide | supersedes 003; depends on 013 | Accepted |
| 015 | 2023-09-12 | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS (`CanalComFallback`) e opt-in `aceita_whatsapp` | `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`; `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php` | Slack #geral 2023-09-12 (faltas de 18% para 11% no piloto; BSP descartado; SMS caro) | — | — | amends 007 | Accepted |

### Por que estas datas

A data precisa coincidir com um commit ou rastro citado **e** cair entre o primeiro registro da decisão e o último commit que a implementa.
- 001/002: o commit `c5c258b` (2019-04-01) é **anterior** à ata (2019-04-02). Como o último commit de implementação da 001 também é de 04-01 (`92b00f0`), usar 04-02 ficaria fora da janela. Uso 2019-04-01.
- 010: uso a mensagem do Slack de 2021-06-07. Ela fica dentro da janela de qualquer forma, conte ou não o `69b2887` (2021-05-11) como primeiro registro.

## Candidatos avaliados e descartados (regra dos 3 Es)

| Candidato | Evidência | Por que não é ADR |
|---|---|---|
| POC de busca com Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, reverts `c99efbb`, `307e564`, `a9de541`; Slack #geral 2023-05-09 e 2023-06-06 | Não é **estável**: foi experimento de duas semanas, revertido sem deixar rastro no HEAD. Experimento não vira ADR, nem como Rejected |
| php-cs-fixer trocado pelo Pint | `d179407`, `97ab0bf`; Slack #geral 2023-01-10 | Não é **estrutural**: ferramenta de formatação, não muda a arquitetura |
| Upgrades de Laravel/PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Não é **estrutural**: manutenção de versão dentro da mesma stack (a decisão é a ADR-001) |
| Upgrades de Postgres/Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | Não é **estrutural**: troca de versão, a tecnologia continua a mesma |
| Timeout, tries e backoff dos jobs | `83763e2`; Slack #arquitetura 2024-03-12 | Não é **estrutural**: ajuste de configuração operacional dentro da ADR-006 |
| Remoção do canal de e-mail | `5b4aca3` | Não é **evidente** como decisão: desde `16d93d2` a `FabricaDeCanais` já não instanciava o `EmailCanal`. O commit só apaga código morto |
| Evento `AgendamentoStatusAlterado` + listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é **estrutural**: padrão local do framework (listeners síncronos), sem rastro e sem efeito na topologia |
| Extração de `App\Agenda\Disponibilidade` | `e3b2252`, `8cd4f7d` | Não é **estrutural**: refatoração interna sem mudança de comportamento |
| Sentry para erros | `2bc64ae`; postmortem | Não é **estrutural**: ferramenta de operação, substituível sem mexer na arquitetura. Entra no HLD (observabilidade) e no C4 como sistema externo |
| GraphQL / microsserviço da agenda | `docs/ARQUITETURA.md` (Próximos passos) | Não é **evidente** nem **estável**: intenção de 2019 que nunca foi decidida nem implementada (citada como divergência na ADR-008) |
| Janela de deploy fora do horário / congelamento | Postmortem (ações); Slack #geral 2024-12-13 | É processo, não arquitetura |
| Entrypoint que espera o Postgres, remoção do Mailhog | `eff7ee9`, `9ca4b39` | Ambiente de desenvolvimento; não é **estrutural** para o produto |

## Pontos a refletir no HLD/C4 (estado do HEAD)

- Containers no compose: `nginx`, `app` (PHP-FPM), `worker` (`queue:work redis --queue=notificacoes,default`), `scheduler` (`schedule:work`), `postgres` 16, `redis` 7.2, `s3` (**adobe/s3mock**, não MinIO).
- Produção (pelos rastros): RDS, ElastiCache, S3, 2+ instâncias atrás de balanceador. O repositório não tem IaC, então o HLD deve separar o que vem do código do que vem do rastro.
- Sistemas externos: Twilio (SMS), Meta WhatsApp Cloud API, Sentry, AWS S3, app do paciente (cliente da API).
- Hoje **não existem**: schema por clínica, `tenants:migrate`, e-mail de lembrete, Mailhog, disco local de anexos, sessão em arquivo, VPS, Meilisearch.

## Notas para o README (erros de IA percebidos até aqui)

1. **Fonte errada sobre a tecnologia.** O Slack de 2021-08-10 fala em "minio no compose de dev", e o commit `72295a3` de fato usou MinIO. Mas o HEAD usa `adobe/s3mock:4.7.0`. Quem lesse só o rastro colocaria MinIO no C2. Correção: o HLD/C4 seguem o `docker-compose.yml` do HEAD.
2. **Hipótese do plano desmentida pelo código.** No plano inicial, a remoção do canal de e-mail (`5b4aca3`) aparecia como possível ADR, junto ou separada da ADR do WhatsApp. O diff de `16d93d2` mostra que a `FabricaDeCanais` já não instanciava o `EmailCanal`. Era limpeza de código morto, e foi para os descartes.
3. **Armadilha do motivo plausível.** O Slack de 2023 afirma que a unificação foi "pra economizar no RDS", com confirmação do Thiago. Soa razoável, mas a ata de 2022 diz o contrário de forma explícita. Registrado como divergência na ADR-014.
4. **Lacunas no plano inicial.** O plano listava "contêineres atrás de LB" sem enxergar que a decisão de origem (VPS, ata de 2019) e o Postgres eram decisões próprias. Também não percebia que nenhuma fonte explica *por que* AWS. Resultado: ADR-002 e ADR-004 criadas, e Needs Input na ADR-010.
5. **Plano da ata escrito como fato (Fase 2).** No primeiro rascunho da ADR-014, a IA escreveu "os jobs carregam o `tenant_id` no payload", copiando a ata de 2022-05-20. Ao conferir o código, o `EnviarLembreteAgendamento` recebe só `agendamentoId`, e o `TenantScope` não filtra sem tenant ativo. Correção: a frase virou "a ata previa..." e entrou uma seção de divergência entre ata e código. O risco correspondente vai para o HLD.
6. **Nome de pacote e pasta não versionada citados como caminho.** O validador apontou `tymon/jwt-auth` (pacote) e `storage/app/anexos` (pasta nunca versionada) entre crases. O avaliador poderia tratá-los como caminhos inexistentes. Os dois foram reescritos.
7. **Conclusão tirada só de `routes/api.php` (Fase 3).** No rascunho do HLD, a IA escreveu que o reagendamento (`09c6423`) "não está exposto" porque não há rota própria em `routes/api.php`. O diff de `09c6423` mostra que o reagendamento é o campo opcional `reagendar_de` no `POST /api/v1/agendamentos`, que cancela o anterior na mesma transação. Correção: a nota falsa saiu, e a rota foi descrita corretamente.
8. **Caminhos "resumidos" no HLD.** O HLD usava `app/Tenancy/{TenantContext,TenantScope,...}.php` e `Auth/LoginController.php`. Para quem lê é legível, mas não são caminhos reais do repositório. Foram trocados pelos caminhos completos.
