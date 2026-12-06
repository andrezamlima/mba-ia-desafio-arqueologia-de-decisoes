# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

## Metadados

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - Supersedes: [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)
  - Depends on: [ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)

## Contexto

Em 2022-04-12, a release 2.14 adicionou uma coluna em `agendamentos`. O `tenants:migrate` precisou passar pelos 380 schemas de clínica ([ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)), a uns 50 segundos cada, e levou 5h30. Enquanto isso, as clínicas ainda não migradas tiveram erro 500 no painel, na API e nos lembretes (postmortem de 2022-04-12). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy (responsável: Rafael)".

Na reunião de 2022-05-20, Rafael enumerou os dois problemas que qualquer opção precisava resolver:
1. o tempo de migration cresce com o número de clínicas (380 na época, previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas migradas e parte não.

## Opções consideradas

1. **(a) Manter um schema por clínica e migrar os schemas em paralelo** (protótipo da Juliana: de 5h30 para cerca de 50 min com 8 processos). Descartada: só reduz o tempo, que continua crescendo com o número de clínicas. O estado misto continua, e o paralelismo é limitado pela carga do banco.
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos) e a gestão de conexões, "e o limite de conexões do RDS já é uma preocupação hoje".
3. **(c) Schema único com Row Level Security do PostgreSQL.** Descartada: a variável de sessão por requisição conflita com o pool de conexões, com risco de uma requisição herdar a clínica da anterior, e "ninguém do time domina RLS". Fica registrado que "pode ser revisitada se o time ganhar experiência".
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta de Rafael e Marcos.

## Decisão

Opção (d):
- todas as tabelas de clínica ganham `tenant_id` (`08fab1a`);
- a trait `BelongsToTenant` aplica o escopo global `TenantScope` e preenche o `tenant_id` na criação (`396964c`);
- o middleware `IdentificarTenant` pega a clínica do usuário logado e a guarda no `TenantContext` da requisição (`e75b0d0`). Na API, a clínica vem do dono do token (`9356b12`). A ata previa que os jobs carregariam o `tenant_id` no payload, mas o código não seguiu isso (ver Divergência entre a ata e o código);
- o `tenants:migrate` deixa de existir e volta a ser `php artisan migrate` (`827b1b7`).

Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto" (ata de 2022-05-20).

Condição: a unificação só começaria depois que a criptografia de campos pedida pela DPO estivesse em produção, com os dados convertidos ([ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)). Os dados foram copiados de todos os schemas numa janela num sábado, com contagens conferidas por tabela (Slack #arquitetura, 2022-06-27). O schema por clínica foi removido em `827b1b7` (2022-06-28).

## Consequências

### Positivas

- Migrations rodam uma vez, em tempo que não depende do número de clínicas, e sem estado misto no deploy.
- Fim da manutenção de duas pastas de migration e dos comandos `tenants:migrate` e `tenants:criar`.
- A API passou a identificar a clínica pelo token, sem o header `X-Clinica` (`9356b12`).
- Efeito colateral citado por Thiago, explicitamente **não** usado como motivo: menos conexões e metadados, o que talvez permita uma instância de RDS menor.

### Negativas

- O isolamento passa a depender da aplicação. Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações acordadas: testes de isolamento entre clínicas (`f61f605`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) e revisão obrigatória desses usos (ata de 2022-05-20).
- Sem separação física, os dados sensíveis em texto claro pesam mais. Por isso a dependência da [ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md).
- A reescrita do `lembretes:enfileirar` na unificação introduziu um bug de fuso: o `now()` do Postgres em UTC fez os lembretes saírem 3 horas adiantados, só percebido em 2022-11-08 (Slack #geral; correção em `81c9949`).

## Divergência entre fontes sobre o motivo

| Fonte | O que diz |
|---|---|
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | O motivo é o deploy (tempo de migration e estado misto). Sobre a economia de RDS: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy." |
| `contexto/slack/geral.md`, 2023-10-17 | Helena, montando a apresentação para o conselho: "a unificação do banco foi pra economizar no RDS". Thiago: "sim, a conta caiu bastante depois disso". |

**Fonte adotada: a ata de 2022-05-20.** Ela foi escrita no dia da decisão, por um participante (Marcos), registra a discussão entre os decisores e trata do ponto de forma explícita, antecipando e rejeitando a leitura "economia". A mensagem do Slack veio 17 meses depois, em conversa informal para montar um slide, e confunde efeito com causa: Thiago confirma que a conta caiu, não que esse foi o motivo. O `contexto/LEIA-ME.md` também alerta que as mensagens de chat são "escritas no calor do momento e nem sempre precisas". A redução de custo fica registrada como consequência, não como motivo.

## Divergência entre a ata e o código: tenant nos jobs

A ata de 2022-05-20 diz que "os jobs carregam o `tenant_id` no payload". No HEAD, o `EnviarLembreteAgendamento` recebe só o `agendamentoId` e carrega o agendamento com `tenant` como relacionamento (`app/Jobs/EnviarLembreteAgendamento.php`). Como o `TenantScope` só filtra quando há um tenant ativo no `TenantContext` (`app/Tenancy/TenantScope.php`), o worker consulta sem esse filtro. **Adotei o código** como retrato do que foi implementado. A ata registra a intenção. As fontes não dizem por que a implementação ficou diferente.

## Evidências

- **Commits:** `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove schema por clínica), `9356b12` (tenant identificado pelo dono do token), `81c9949` (correção dos lembretes 3h adiantados).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`).
- **Rastros:** `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
