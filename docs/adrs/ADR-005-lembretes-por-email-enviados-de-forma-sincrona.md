# ADR-005: Lembretes por e-mail enviados de forma síncrona por um comando agendado

## Metadados

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima (CTO), Juliana Prado
- **Relações:**
  - Superseded by: [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail". A ata do kickoff já definia o mecanismo: "comando agendado no cron". Os pacientes não acessavam o sistema e só recebiam os lembretes (`docs/ARQUITETURA.md`).

## Opções consideradas

**Needs Input:** as fontes não registram alternativas ao envio síncrono em 2019 (uma fila, por exemplo). O único registro é a ressalva "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack #arquitetura, 2019-06-03), que mostra que o assincronismo foi lembrado mas adiado, sem discussão registrada.

## Decisão

O comando `php artisan lembretes:enviar` roda a cada 10 minutos pelo scheduler (`app/Console/Kernel.php`), chamado pelo cron da VPS a cada minuto. Ele passa por todas as clínicas, busca os agendamentos das próximas 24 horas ainda sem lembrete, **envia o e-mail na hora, de forma síncrona**, pelo SMTP do `.env`, e grava `lembrete_enviado_em` (`2187466`; `docs/ARQUITETURA.md`, Lembretes).

O motivo registrado para o envio síncrono é a escala da época: três clínicas (Slack #arquitetura, 2019-06-03).

## Consequências

### Positivas

- Simples. Com três clínicas, o comando rodava em cerca de 20 segundos (Juliana, Slack #arquitetura, 2020-02-11).

### Negativas

- O tempo de execução cresce com o número de clínicas e com a lentidão do SMTP (uma conexão por e-mail). Em 2020-02-10, o comando levou 14 minutos. Como o cron dispara a cada 10, duas execuções se sobrepuseram e pacientes receberam o lembrete duas ou três vezes (Slack #arquitetura, 2020-02-11).
- O e-mail se mostrou pouco eficaz para reduzir faltas, o que levou à troca de canal na [ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md).

## Substituição

Substituída pela [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md): o envio saiu do comando e foi para uma fila, e o `lembretes:enviar` virou `lembretes:enfileirar` (`d79772d`).

## Evidências

- **Commits:** `2187466` (lembrete de consulta por e-mail), `4115d91` (não mandar lembrete para agendamento cancelado), `d79772d` (substituição por `lembretes:enfileirar`).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§1 e §2), `docs/ARQUITETURA.md` (Lembretes), `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11).
