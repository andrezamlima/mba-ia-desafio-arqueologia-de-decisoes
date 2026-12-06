# ADR-011: Anexos no S3, com download por URL pré-assinada

## Metadados

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - Depends on: [ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)

## Contexto

Desde 2019, os exames e documentos anexados aos agendamentos ficavam no disco local do servidor (disco `anexos` do `config/filesystems.php`), e o download passava pelo Laravel (`docs/ARQUITETURA.md`, Anexos). Em 2021-08-09, já na AWS ([ADR-010](ADR-010-migracao-da-vps-para-aws-com-servicos-gerenciados.md)), uma segunda instância da aplicação entrou no balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame enviado de manhã dava 404, uma vez sim, outra não. "upload caiu numa instância e o download na outra" (Juliana, Slack #arquitetura, 2021-08-10). A segunda instância foi retirada até a solução.

## Opções consideradas

1. **Armazenar os anexos no S3**, com o download por URL pré-assinada e de validade curta.

**Needs Input:** só essa opção aparece nas fontes. Não há registro de que tenham sido avaliadas alternativas como disco compartilhado entre instâncias (EFS/NFS) ou afinidade de sessão no balanceador, nem do motivo para descartá-las.

## Decisão

Os anexos vão para o S3. O download é feito por URL pré-assinada (`temporaryUrl`) "expirando em poucos minutos. o arquivo nunca fica público" (Rafael, Slack #arquitetura, 2021-08-10). O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role com permissão só de put/get nele (Thiago). No HEAD, a validade da URL é de 10 minutos e os arquivos ficam em `tenants/{tenant_id}/agendamentos/{id}/` (`app/Anexos/ArmazenamentoAnexos.php`). Os ~41 mil arquivos existentes foram copiados pelo comando `anexos:migrar-para-s3` e depois apagados do disco local (Slack #arquitetura, 2021-08-18 e 2021-08-19).

## Consequências

### Positivas

- A aplicação não guarda mais arquivos no disco local, e as instâncias passaram a ser intercambiáveis. As duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando instância.
- O arquivo nunca é público: o acesso depende de uma URL assinada e temporária.

### Negativas

- O desenvolvimento local passou a precisar de um emulador de S3 no compose (`72295a3`; hoje o serviço `s3` do `docker-compose.yml`, com criação do bucket na subida em `23ac85a`).
- O download deixou de passar pelo Laravel. Quem tem a URL pode baixar o arquivo enquanto ela vale, sem nova verificação de login.
- A migração exigiu ajustes, como a correção do content-type dos anexos (`6ac7756`).

## Evidências

- **Commits:** `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (content-type dos anexos), `d7a7363` (remove o comando de migração já executado).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (Anexos).
