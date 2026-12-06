# ADR-008: API REST no monólito, versionada na URL (`/api/v1`), para o app do paciente

## Metadados

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - Relates to: [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)

## Contexto

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os próprios agendamentos e cancelar. Até então todo o sistema era Blade ([ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)), sem API (Slack #arquitetura, 2021-02-17).

Ponto levantado por Beatriz: o app é distribuído por loja e "não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada". Por isso o contrato da API não pode quebrar.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`).** Se o contrato mudar muito, nasce uma `/api/v2` e a v1 continua viva.
2. **REST com a versão no header.** Levantada por Marcos como mais "correta". Descartada: "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz); "vai de URL. simples" (Rafael).
3. **GraphQL.** Aparece só no `docs/ARQUITETURA.md` de 2019, como próximo passo. Não foi discutida em 2021 (ver Divergência).

Onde hospedar a API: "a api mora no mesmo monolito, em routes/api.php" (Rafael). As fontes não registram a hipótese de um serviço separado.

## Decisão

Opção 1. A API REST fica no próprio monólito, em `routes/api.php`, sob o prefixo `v1`, com os controllers em `app/Http/Controllers/Api/V1/`. Os endpoints iniciais foram horários livres, agendamentos do paciente, marcação e cancelamento (`c1f87bc`, `5d1b376`, `b267361`). Entrou em produção em 2021-03-24 (Slack #arquitetura). A autenticação é tratada na [ADR-009](ADR-009-autenticacao-da-api-com-tokens-do-sanctum.md).

## Consequências

### Positivas

- O contrato se manteve: o app 3.0 "continua usando /api/v1, não precisou de v2" (Slack #arquitetura, 2023-08-01). O upgrade para Laravel 10 "não mudou nada pra fora" (2023-07-05).
- Regras de agenda, tenancy e lembretes são reaproveitadas pela API sem duplicar código, como o serviço `App\Agenda\Disponibilidade` usado pelo painel e pela API (`8cd4f7d`).

### Negativas

- Compromisso de manter a v1 enquanto houver app antigo instalado. Uma mudança incompatível exige criar a v2 e manter as duas.
- A API herdou o modelo de tenancy da época: com schema por clínica, o app precisava mandar o slug da clínica no header `X-Clinica` antes de autenticar (Slack #arquitetura, 2021-02-18). Isso só foi resolvido depois da unificação, com o tenant identificado pelo dono do token (`9356b12`).

## Divergência entre fontes

O `docs/ARQUITETURA.md` (julho de 2019) diz que o app do paciente consumiria "uma API GraphQL". A discussão de 2021 no Slack decide por REST, e o código confirma (`routes/api.php`, recursos REST em `app/Http/Resources/AgendamentoResource.php`). **Adotei o Slack de 2021 e o código**: são a fonte contemporânea da decisão efetiva. O documento de 2019 registrava uma intenção. Não há registro de por que o GraphQL foi abandonado. Como essa troca de intenção não fez parte da decisão de 2021, ela fica anotada aqui, sem Needs Input.

## Evidências

- **Commits:** `4381c6b` (instala Sanctum e prepara `routes/api.php`), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `1cd87ff` (paginação), `09c6423` (reagendamento).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-18, 2021-03-24, 2023-07-05, 2023-08-01), `docs/ARQUITETURA.md` (Próximos passos).
