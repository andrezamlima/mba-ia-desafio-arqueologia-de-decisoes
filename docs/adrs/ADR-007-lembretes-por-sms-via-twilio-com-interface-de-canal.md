# ADR-007: Lembretes por SMS via Twilio, com o provedor atrás da interface `CanalLembrete`

## Metadados

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - Depends on: [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
  - Amended by: [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Em março de 2020, Helena relatou que as seis clínicas com quem tinha falado diziam a mesma coisa: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp (Slack #arquitetura, 2020-03-10). Desde a [ADR-005](ADR-005-lembretes-por-email-enviados-de-forma-sincrona.md), o lembrete saía só por e-mail, e desde a [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) era enviado por um job.

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24h e 2h antes), proposta do Marcos. Descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).
2. **WhatsApp.** Pedido pelas clínicas, mas "whatsapp oficial hoje é bem burocrático" (Juliana). Adiado; a interface abaixo foi pensada para recebê-lo depois.
3. **SMS por provedor externo (Twilio).** "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (Rafael).

## Decisão

Opção 3, com uma regra de desenho: o job não chama o Twilio direto. Foi criada a interface `CanalLembrete` com `enviar($paciente, $mensagem)`. O e-mail virou uma implementação (`EmailCanal`) e o SMS outra (`SmsTwilio`), e "quando vier whatsapp é só mais uma" (Rafael). Na época, um único canal valia para todas as clínicas, escolhido pelo `.env` (`LEMBRETES_CANAL`, `config/lembretes.php`). O SMS entrou em produção primeiro nas três parceiras, em 2020-03-16.

## Consequências

### Positivas

- A interface tornou barato adicionar o WhatsApp em 2023: "entrou como mais uma implementação do `CanalLembrete` [...] quase não mexemos no job"; "a interface de 2020 se pagou" (Slack #geral, 2023-09-12). Ver [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md).
- Canais de teste ficaram simples, como o `LogCanal` para desenvolvimento (`8e6ba6a`) e os testes dos canais (`4c4d6a8`).

### Negativas

- Custo por mensagem enviada (Slack #arquitetura, 2020-03-11). Em 2023, o SMS é descrito como "caro por mensagem e paciente lê muito menos que whatsapp" (Slack #geral, 2023-09-12).
- Dependência de um provedor externo: a instabilidade do Twilio em 2024-03 deixou jobs presos e SMS repetidos (Slack #arquitetura, 2024-03-12).
- Os números de telefone precisam de normalização, como mostrou a correção do telefone sem DDD (`13eb367`).

## Needs Input

Rafael olhou o Twilio, mas as fontes não registram se outros provedores de SMS foram comparados nem por que foram deixados de lado. Falta saber quais alternativas de provedor existiram.

## Emenda

Emendada pela [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) (2023-09-12): o canal único vindo do `.env` deu lugar a uma cadeia, com WhatsApp principal e SMS como fallback. O SMS via Twilio e a interface `CanalLembrete` continuam vigentes.

## Evidências

- **Commits:** `850b301` (interface de canal para os lembretes), `8aad430` (canal de SMS Twilio), `ecca671` (config dos lembretes no env), `8e6ba6a` (canal de log em dev), `4c4d6a8` (testes dos canais).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`), `config/lembretes.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
