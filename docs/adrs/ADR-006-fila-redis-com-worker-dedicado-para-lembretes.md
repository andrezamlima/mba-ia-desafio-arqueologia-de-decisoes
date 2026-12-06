# ADR-006: Fila no Redis com worker dedicado para o envio dos lembretes

## Metadados

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - Supersedes: [ADR-005](ADR-005-lembretes-por-email-enviados-de-forma-sincrona.md)

## Contexto

Em 2020-02-11, a Clínica Movimento reclamou de pacientes que recebiam o lembrete duas ou três vezes. O `lembretes:enviar` ([ADR-005](ADR-005-lembretes-por-email-enviados-de-forma-sincrona.md)) tinha levado 14 minutos para rodar e, com o cron a cada 10 minutos, duas execuções pegaram os mesmos agendamentos. A causa era o envio síncrono, com uma conexão SMTP por e-mail e um SMTP lento à tarde (Slack #arquitetura, 2020-02-11).

## Opções consideradas

1. **Só `withoutOverlapping()` no schedule.** Resolve a duplicação, mas "a execução seguinte só pula e os lembretes atrasam. Resolve a duplicação, não o tempo" (Juliana). Ficou como complemento, não como solução.
2. **Fila com driver `database`.** É o mais fácil, sem nada novo para subir. Descartada por Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando num Postgres "que já fica apertado na VPS de tarde". Havia ainda a dúvida de em qual schema a tabela ficaria (ver [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)).
3. **Fila no Amazon SQS.** Descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).
4. **Fila no Redis com worker em contêiner separado.** Leve, sobe ao lado da aplicação na VPS.

## Decisão

Opção 4, com o `withoutOverlapping()` junto. O comando passa a ser `lembretes:enfileirar` e só seleciona o que precisa sair. Para cada lembrete, ele despacha um job `EnviarLembreteAgendamento` na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". Um worker dedicado consome a fila, e uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes (Slack #arquitetura, 2020-02-12; `2fb26b9`, `d79772d`, `8142e75`).

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos, e as reclamações de duplicado pararam (Slack #arquitetura, 2020-02-17 e 2020-02-18).
- Jobs que falham ficam guardados e podem ser reprocessados. No incidente de 2022-04-12, os lembretes foram reenviados com `queue:retry` (postmortem de 2022-04-12; tabela `failed_jobs`, `6252025`).
- A fila separou o "o que enviar" do "como enviar", o que permitiu trocar e combinar canais depois ([ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md), [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).

### Negativas

- Dois componentes novos para operar: o Redis e o contêiner do worker (na VPS, sob supervisor: `scripts/supervisor/horalis-worker.conf`).
- O ajuste de timeouts virou ponto de atenção. Em 2024-03, com o Twilio instável, o worker matava jobs antes do timeout do próprio job, e alguns SMS saíram repetidos. Foi preciso alinhar `timeout`, `tries`, `backoff` e `retry_after` (Slack #arquitetura, 2024-03-12; `83763e2`).

## Evidências

- **Commits:** `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (ajuste de timeout, tries e backoff).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
