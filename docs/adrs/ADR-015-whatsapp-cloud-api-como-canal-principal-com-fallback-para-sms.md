# ADR-015: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

## Metadados

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - Amends: [ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md)

## Contexto

Desde 2020, os lembretes saíam por um único canal, configurado no `.env`: o SMS via Twilio ([ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md)). As clínicas pediam WhatsApp desde 2020 ("eu peço isso desde 2020", Helena). Na época ele foi adiado por ser "bem burocrático" (Slack #arquitetura, 2020-03-10). Um piloto com 40 clínicas em julho e agosto de 2023 mostrou faltas caindo de 18%, com SMS, para 11%, com WhatsApp (Slack #geral, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS**, que já funcionava. Descartada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP (Business Solution Provider)**, "o caminho mais comum" segundo Thiago. Descartada: os dois BSPs avaliados "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp direto pela Cloud API da Meta**: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Decisão

Opção 3, com o WhatsApp como **canal principal** e o **SMS como fallback** em todas as clínicas:
- o WhatsApp só vai para paciente com `aceita_whatsapp` marcado (opt-in no cadastro do painel, `e1dc55f`). Sem aceite, ou se o envio falhar, sai SMS "como antes" (Rafael);
- implementado como mais uma implementação do `CanalLembrete` (`WhatsAppCloud`, `174d1ba`), mais a cadeia `CanalComFallback`, montada pela `FabricaDeCanais` a partir de `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`) (`16d93d2`).

**O que esta ADR emenda na [ADR-007](ADR-007-lembretes-por-sms-via-twilio-com-interface-de-canal.md):** o canal único escolhido no `.env` (`LEMBRETES_CANAL`) foi substituído por uma cadeia ordenada de canais. O SMS via Twilio e a interface `CanalLembrete` continuam valendo. Desde esta mudança, o canal de e-mail deixou de ser instanciado pela fábrica, e o código morto foi removido depois (`5b4aca3`).

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto (Slack #geral, 2023-09-12).
- Mudança pequena no job, graças à interface de 2020: "quase não mexemos no job" (Marcos).
- Sem intermediário extra: nenhum outro terceiro guarda dados de paciente, e não há sobretaxa por mensagem.
- O fallback garante que pacientes sem opt-in ou com falha no WhatsApp continuem recebendo o lembrete.

### Negativas

- Dependência direta da Meta: as mensagens precisam de template aprovado no gerenciador da Meta, e a versão da API fica configurada (`WHATSAPP_API_VERSION`, `config/lembretes.php`).
- O opt-in precisa ser coletado. No lançamento, só no painel; no app, "entra na próxima versão" (Beatriz).
- Agora são dois provedores externos a manter (Meta e Twilio), e o SMS continua sendo cobrado nos casos de fallback.

## Evidências

- **Commits:** `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback), `5b4aca3` (remoção do canal de e-mail, já sem uso).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- **Rastros:** `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
