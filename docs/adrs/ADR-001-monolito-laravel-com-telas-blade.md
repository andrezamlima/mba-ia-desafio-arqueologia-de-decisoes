# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

## Metadados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - Relates to: [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) (a API do app foi criada dentro deste mesmo monólito)

## Contexto

Em abril de 2019 a Horalis era um MVP com prazo de **três meses** para três clínicas parceiras. O prazo era inegociável porque a primeira mensalidade das parceiras começava em julho. As telas do MVP eram formulários e listagens: agenda, cadastro de pacientes, marcação e cancelamento (ata do kickoff, §1 e §2).

O projeto Laravel foi criado em 2019-04-01 (`c5c258b`), um dia antes do kickoff. No mesmo dia, o front-end do skeleton foi removido com a mensagem "vamos de blade puro" (`92b00f0`). Na reunião de 2019-04-02, a escolha foi registrada como decisão, com motivos e alternativa.

## Opções consideradas

1. **Monólito PHP/Laravel com telas em Blade, sem front-end separado.**
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Um único projeto Laravel (5.8 na época) renderiza as telas no servidor com Blade. Não há build de JavaScript nem front-end separado: o `package.json`, o `webpack.mix.js` e os componentes Vue do skeleton foram removidos em `92b00f0`.

Motivos registrados na ata do kickoff:
- o time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API + front);
- as telas do MVP não pediam interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado. Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo (Slack #arquitetura, 2019-07-01).
- Um só projeto e um só deploy. A API do app, criada em 2021, entrou no mesmo código (`routes/api.php`) em vez de virar um serviço novo ([ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)).
- O monólito continua em uso no HEAD, hoje em Laravel 10 / PHP 8.2, e passou por upgrades sucessivos (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

### Negativas

- Toda a aplicação compartilha o mesmo ciclo de deploy. Uma migration lenta afeta o painel, a API e os lembretes ao mesmo tempo (postmortem de 2022-04-12).
- O front fica limitado ao que Blade e CSS simples entregam (`public/css/painel.css`). A própria ata deixa a revisão em aberto para o caso de um front mais rico.

## Divergência entre fontes

O `docs/ARQUITETURA.md` (2019) lista como próximo passo "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Nenhum commit nem rastro posterior mostra essa separação, e o HEAD segue monolítico (`app/Agenda/Disponibilidade.php` é uma classe interna, criada em `e3b2252`). Adotei o código e o histórico: a intenção de 2019 não se tornou decisão. A ADR registra o monólito como vigente.

## Evidências

- **Commits:** `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove frontend do skeleton, "vamos de blade puro"), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2).
- **Arquivos:** `composer.json`, `webpack.mix.js` (removido em `92b00f0`), `resources/views/layouts/painel.blade.php`, `routes/web.php`, `public/css/painel.css`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2), `docs/ARQUITETURA.md` (Visão geral e Próximos passos), `contexto/slack/arquitetura.md` (2019-07-01 e 2021-02-17).
