# Arqueologia de Decisões: Horalis

Reconstrução, a partir do código, do histórico do git e dos rastros incompletos, das decisões arquiteturais da Horalis (2019 a 2025) e do retrato da arquitetura atual. Tudo foi feito sem inventar o que as fontes não dizem.

> Enunciado original do desafio: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md) (no histórico deste fork, commit `683762f`).

## Como navegar a entrega

| O quê | Onde | Para quê |
|---|---|---|
| Índice das decisões | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo, grafo de relações (Mermaid), resumo de Needs Input e divergências, e candidatos descartados pela regra dos 3 Es |
| 15 ADRs (MADR) | [docs/adrs/](docs/adrs/), arquivos `ADR-001` a `ADR-015` | Uma decisão por arquivo, com status, data, relações, opções, consequências e evidências (commits, arquivos, rastros) |
| HLD do estado atual | [docs/HLD.md](docs/HLD.md) | A Horalis no HEAD: objetivo técnico, arquitetura, componentes, fluxos, modelo de dados, interfaces, escalabilidade, segurança, observabilidade e riscos |
| C4 do estado atual | [docs/c4/horalis-c1.puml](docs/c4/horalis-c1.puml), [horalis-c2.puml](docs/c4/horalis-c2.puml), [horalis-c3.puml](docs/c4/horalis-c3.puml) | Contexto, containers e componentes da aplicação Laravel, em C4-PlantUML |
| Mapeamento (rascunho) | [docs/adrs/_mapeamento.md](docs/adrs/_mapeamento.md) | Artefato intermediário: fontes lidas, tabela de decisões candidatas, justificativa das datas e diário de erros da IA |

**Ordem sugerida de leitura**
1. Este README, para entender o método.
2. [docs/adrs/README.md](docs/adrs/README.md), para ver a história em uma página.
3. As ADRs na ordem numérica. Se o tempo for curto, comece pelas que têm divergência ou Needs Input: [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (divergência sobre o motivo), [ADR-010](docs/adrs/ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md) (Needs Input) e [ADR-008](docs/adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) (GraphQL × REST).
4. O [HLD](docs/HLD.md), com os diagramas C1 → C2 → C3 ao lado.

Para compilar os diagramas: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` (os três usam `!include <C4/...>` da biblioteca padrão do PlantUML).

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Agente principal. Leu os rastros e o código, rodou `git log`, `git show` e `grep` no terminal, montou o mapeamento de decisões, redigiu ADRs, índice, HLD e C4, e escreveu os scripts de verificação. Trabalhou numa branch própria (`docs/arqueologia-decisoes`), com checkpoint de aprovação humana depois do mapeamento |
| **Script de validação em Python** (gerado pelo Claude Code, rodado localmente) | Reproduz os critérios do avaliador: padrão de nome e numeração, ordem das datas, status do curso, seções obrigatórias, `git cat-file -e` em todo hash, `git log main -- <caminho>` em todo caminho citado, simetria de supersedes/amends e coerência entre o Mermaid e os metadados. Foi ele que pegou parte dos erros listados abaixo |
| **PlantUML 1.2026.10** + JRE 21 portátil | `-checkonly` dos três diagramas, como o avaliador faz, e renderização em PNG para conferir a legibilidade |

**Não usados:** os plugins de ADR e C4 do marketplace do curso. Pelo próprio enunciado, o gerador de ADRs traduz os status e o "Needs Input", usa outro formato de data e não cita commits. O gerador de C4 parte de um FDD que este repositório não tem. Preferi escrever direto no formato exigido, usando os conceitos do curso (MADR, 3 Es, Needs Input, linkagem) como especificação no prompt.

## Como o trabalho foi organizado

O princípio foi **separar o que está provado do que só parece plausível**. O histórico prova *o que* mudou e *quando*. Os rastros dizem *por quê*, mas são incompletos e às vezes se contradizem. Toda afirmação de motivo nas ADRs aponta para uma linha de rastro. Quando nenhum rastro responde, a afirmação vira Needs Input.

**Fase 0: entender a régua.** Leitura do enunciado com foco nos critérios de aceite e no fluxo do avaliador, transformados num plano de 4 fases aprovado antes de começar. Ficou definido que tudo seria commitado numa branch própria, sem push nem merge pelo agente.

**Fase 1: investigação e mapeamento (checkpoint humano).**
1. `contexto/LEIA-ME.md` primeiro, para saber o que se perdeu.
2. `git log --reverse` completo (163 commits) para ter a linha do tempo dos fatos.
3. Todos os rastros: `docs/ARQUITETURA.md`, o postmortem de 2022, as duas atas, o e-mail da DPO e os dois canais do Slack.
4. Cruzamento de cada decisão candidata com os commits que a implementam (`git show --stat` e diffs) e com o código do HEAD.
5. Resultado no [mapeamento](docs/adrs/_mapeamento.md): para cada candidata, a janela de datas, as evidências, o porquê e de qual fonte ele vem, as lacunas (que viram Needs Input), as divergências, as relações e o veredito "ADR ou descarte pelos 3 Es". O mapeamento foi revisado e aprovado antes de qualquer ADR ser escrita.

**Fase 2: ADRs e índice.** Quinze ADRs escritas a partir do mapeamento. Depois, o validador rodou até zerar os erros e os trechos factuais foram conferidos de novo no código. Por fim, o índice com a linha do tempo, o grafo e os descartes.

**Fase 3: HLD e C4.** Levantamento do HEAD direto no código: rotas, middlewares, models, migrations, jobs, configs, `docker-compose.yml`, Dockerfile e nginx. O HLD separa o que vem do código do que vem de rastro, já que o repositório não tem IaC de produção. Os C4 foram escritos a partir do HLD, e o `-checkonly` rodou logo depois do primeiro nível, como o enunciado recomenda.

**Fase 4: este README e a verificação final** com os dois comandos de restrição do avaliador.

### Decisões de método que valem registro

- **Data da ADR dentro da janela.** A data tem que coincidir com um commit ou rastro citado *e* cair entre o primeiro registro da decisão e o último commit que a implementa. Exemplo: o monólito ([ADR-001](docs/adrs/ADR-001-monolito-laravel-com-telas-blade.md)) está em 2019-04-01, não em 2019-04-02, data da ata do kickoff. Os commits `c5c258b` e `92b00f0` são de 04-01, e a ata do dia seguinte ficaria fora da janela.
- **Divergência resolvida com critério explícito.** Sobre o motivo da unificação do banco, a ata de 2022 (deploy) foi preferida ao Slack de 2023 (economia de RDS): é contemporânea, foi escrita pelos decisores e rejeita explicitamente a leitura "economia". Ver [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).
- **Experimento não vira ADR.** A POC do Meilisearch, revertida em três commits, ficou nos descartes por não ser *estável*, e não como ADR Rejected.
- **Riscos fora das ADRs.** Problemas que eu enxerguei, como tokens sem expiração ou papéis sem autorização, foram para a seção de riscos do HLD. As ADRs registram só o que foi decidido.

## Prompts

Os dois primeiros prompts abaixo foram escritos por mim e são os que conduziram o trabalho. O terceiro é a orientação de verificação que adaptei a partir das "Dicas finais" do enunciado e apliquei em todas as fases.

**1. Entendimento e plano** (início da sessão, antes de qualquer arquivo):

```text
Claude estamos no meu fork de um repositorio do professor, e iremos fazer um trabalho da aula de
design docs, o trabalho "Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA".

Quero que leia o @README.md e entenda exatamente o que precisa ser feito. Foque em seções como
Requisitos, Critérios de aceite e Fluxo do avaliador.
Após análise, retorne pra mim o plano de execução para aprovação.
```

**2. Escolhas de condução e controle do git** (resposta ao plano):

```text
1. pode fazer direto
2. vamos manter sim

Aprovado e pode iniciar.

Sugiro que crie uma branch aqui no meu git pra fazer o que precisa ser feito, e na hora de fazer
PR e Merge na main eu mesma faço
```

Aqui, "1" decidiu escrever as ADRs direto no formato exigido, sem os plugins do curso. "2" manteve o checkpoint de aprovação do mapeamento antes de escrever qualquer ADR.

**3. Regra de verificação** (adaptada das "Dicas finais" do enunciado e aplicada em cada fase):

```text
Para cada afirmação de "por quê", alternativa ou consequência numa ADR:
- aponte a linha do rastro (arquivo + data) ou o commit de onde ela saiu;
- se a resposta for um palpite, não escreva a resposta: marque "Needs Input" e diga o que falta saber;
- se duas fontes discordam, registre as duas, diga qual foi adotada e por quê.
Para cada hash e caminho citado: confira com `git cat-file -e` e `git log main -- <caminho>`.
Para cada afirmação sobre o estado atual: confira no código do HEAD, não no rastro.
```

## Erros da IA percebidos e corrigidos

Erros concretos do agente durante o trabalho, com a evidência que os denunciou. O registro completo está no [mapeamento](docs/adrs/_mapeamento.md#notas-para-o-readme-erros-de-ia-percebidos-até-aqui).

| # | Erro | Evidência que denunciou | Correção |
|---|---|---|---|
| 1 | **Intenção registrada em ata escrita como fato.** No rascunho da ADR-014, a IA afirmou que "os jobs carregam o `tenant_id` no payload", copiando a ata de 2022-05-20 | `app/Jobs/EnviarLembreteAgendamento.php`: o construtor recebe só `int $agendamentoId`. `app/Tenancy/TenantScope.php` só filtra quando há tenant ativo | A frase virou "a ata previa...", entrou uma seção "Divergência entre a ata e o código" na [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), e o risco R1 foi para o [HLD](docs/HLD.md#10-riscos) |
| 2 | **Conclusão tirada só da tabela de rotas.** No rascunho do HLD, a IA escreveu que o reagendamento do app (`09c6423`) "não está exposto", porque `routes/api.php` não tem rota própria para ele | O diff de `09c6423` mostra o campo opcional `reagendar_de` no `POST /api/v1/agendamentos`, que cancela o agendamento anterior na mesma transação | A nota falsa saiu, e a rota foi descrita corretamente no HLD (seção 6.1) |
| 3 | **Hipótese do plano tratada como decisão.** O plano inicial cogitava uma ADR para a "remoção do canal de e-mail" (`5b4aca3`) | O diff de `16d93d2` (três meses antes) mostra que a `FabricaDeCanais` já não instanciava o `EmailCanal`. O commit `5b4aca3` só apagou código morto | Foi para os descartes, com a evidência, no [índice](docs/adrs/README.md#candidatos-avaliados-que-não-viraram-adr) |
| 4 | **Decisões invisíveis no plano.** O plano inicial não listava o PostgreSQL nem a VPS como decisões, e propunha a migração para AWS sem perceber que nenhuma fonte explica o motivo | A ata do kickoff registra "Postgres (o Rafael já deixou configurado)" e "uma VPS contratada pelo Rafael", sem motivo. O Slack de 2021-06-07 só anuncia que a migração terminou | Criadas a [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) e a [ADR-004](docs/adrs/ADR-004-producao-em-vps-unica.md), com Needs Input. A 004 é substituída pela [ADR-010](docs/adrs/ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md), que também ganhou Needs Input |
| 5 | **Nomes que parecem caminhos.** A IA citou, entre crases, `tymon/jwt-auth` (pacote), `storage/app/anexos` (pasta nunca versionada) e caminhos "resumidos" com chaves, como `app/Tenancy/{A,B}.php` | O validador rodou `git log main -- <caminho>` e voltou vazio para cada um. O avaliador reprovaria a ADR por "caminho inventado" | Os nomes de pacote e de pasta foram reescritos sem crases, e os caminhos foram expandidos para os arquivos reais |

**Armadilhas das fontes que a verificação evitou.** Não chegaram a virar erro no texto, mas uma IA sem conferência cairia nelas:
- o Slack de 2021-08-10 diz "minio no compose de dev", mas o `docker-compose.yml` do HEAD usa `adobe/s3mock`. O C2 segue o código;
- o Slack de 2023-10-17 diz que a unificação "foi pra economizar no RDS", e a ata de 2022 diz explicitamente o contrário. Ficou registrado como divergência;
- o `docs/ARQUITETURA.md` anuncia GraphQL e um microsserviço da agenda, mas nenhum dos dois existe no código. Ficaram registrados como intenção, não como decisão.

## Restrições respeitadas

- Só foram alterados `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/`. Código, configuração, testes e rastros estão intactos.
- O histórico do repositório base está preservado: os commits deste trabalho entram por cima de `683762f`, sem rebase, squash ou force push.
- Todo hash citado existe no repositório, conferido com `git cat-file -e`.
