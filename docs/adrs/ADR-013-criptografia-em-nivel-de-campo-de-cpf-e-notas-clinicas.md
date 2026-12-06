# ADR-013: Criptografia em nível de campo de CPF e notas clínicas, com hash do CPF para busca

## Metadados

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), com orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:**
  - Relates to: [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (esta decisão é pré-requisito da unificação; a relação está declarada na ADR-014 como depends on)

## Contexto

Depois do incidente de 2022-04-12, a equipe começou a avaliar a troca do schema por clínica por uma base unificada ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). Rafael e Helena consultaram a DPO. A resposta, por escrito em 2022-05-03, diz que a unificação não é proibida pela LGPD, "mas muda o nível de proteção que hoje vem 'de graça' pela separação". Com tudo numa base só, uma consulta mal escrita ou qualquer acesso direto ao banco enxergaria dados sensíveis em texto claro (e-mail da DPO, 2022-05-03).

## Opções consideradas

1. **Contar só com a criptografia em repouso do banco gerenciado**, já ativa no RDS. Descartada pela DPO: "protege contra outro tipo de risco (alguém levar o disco ou um backup). Não protege contra acesso pela aplicação nem contra consultas".
2. **Criptografar campo a campo na aplicação**, com um hash com chave para manter a busca por CPF.
3. **Unificar primeiro e "criptografar depois"**, ou fazer as duas coisas ao mesmo tempo. Desaconselhada pela DPO: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".

## Decisão

Opção 2, aceita por Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu".

- `cpf` (paciente) e `notas_clinicas` (agendamento) gravados com o cast `encrypted` do Laravel (`1be1d22`);
- coluna `cpf_hash` com HMAC-SHA256 dos dígitos do CPF, usando uma chave própria (`CPF_HASH_KEY`, separada do banco), para a busca exata por CPF (`98ff77d`, `app/Criptografia/HashCpf.php`);
- conversão dos dados existentes em todos os schemas por um comando dedicado (`1896d92`).

A ata de 2022-05-20 tornou essa entrega **condição** para começar a unificação.

## Consequências

### Positivas

- Quem consulta a tabela diretamente vê só texto cifrado. Com a chave, só a aplicação lê CPF e notas clínicas.
- A busca por CPF, muito usada pela recepção, continuou funcionando via `cpf_hash`.
- Permitiu que a unificação ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) seguisse com o aval da DPO.

### Negativas

- O CPF só pode ser buscado por igualdade exata do hash. Busca parcial ou por prefixo deixou de ser possível.
- Duas chaves a proteger e a não perder: a chave da aplicação, que cifra os campos, e a `CPF_HASH_KEY`. Perder uma delas torna os dados ilegíveis ou a busca inutilizável.
- A coluna `cpf` precisou virar `text` (`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`), e foi preciso uma conversão em massa dos dados existentes.

## Evidências

- **Commits:** `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes de criptografia e busca por CPF).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail de 2022-05-03 e resposta de 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração).
