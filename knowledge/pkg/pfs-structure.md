# Estrutura do PFS no PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PKG PS4 — Estrutura PFS |
| Tipo | formato |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-04-pkg-package-research.md` (seção 3.7) |
| Fonte / autor | Sony (formato oficial); cena PS4 (fpkg) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **PFS (PlayStation File System)** é o sistema de arquivos interno contido dentro de um PKG PS4. Ele organiza os arquivos do conteúdo (eboot.bin, SPRX, assets, etc.) de forma hierárquica, permitindo que o sistema do PS4 monte e acesse os arquivos após a instalação.

---

## 3. Funcionamento documentado

**Campos do PFS no header PKG:**
- `pfs_image_offset` — offset onde começa a imagem PFS dentro do PKG.
- `pfs_image_size` — tamanho da imagem PFS.
- `pfs_flags` — flags do sistema de arquivos PFS.

**Funcionamento:**
1. O header PKG aponta para o offset e tamanho da imagem PFS.
2. A imagem PFS é extraída e montada como sistema de arquivos.
3. Arquivos dentro do PFS (eboot.bin, SPRX, assets) são acessíveis para execução ou instalação.

**Diferença entre PKG e PKG instalado:**
- No PKG, o PFS está embarcado como uma seção do arquivo.
- Após instalação no console, o PFS é extraído para a partição do sistema/aplicação.

---

## 4. Requisitos

- Header PKG com informações de PFS válidas (offset, tamanho, flags).
- Ferramenta capaz de extrair e montar PFS (LibOrbisPkg, Orbis, etc.).
- Para PFS criptografado: chave de descriptografia (não disponível no workspace).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato | PKG PS4 (todos os tipos que contenham PFS) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | PFS de PKGs oficiais criptografados não acessível sem chave |
| Incompatibilidades | PFS é específico do formato PKG PS4 |

---

## 6. Referências

- `research-lab/reports/agente-04-pkg-package-research.md` — seção 3.7 (estrutura PFS)
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg (suporte a PFS)
- `https://github.com/Antti/orbis` — Orbis (extração de PFS)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** A existência e os campos do PFS (pfs_image_offset, pfs_image_size, pfs_flags) são documentados pelo Agente 4 com base em LibOrbisPkg e Orbis, fontes públicas verificáveis.

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/formats/pkg.md` menciona PFS brevemente. Este documento expande com detalhes dos campos e fluxo de funcionamento.
- Não há contradição entre os documentos.

---

## 9. Pendências

- [ ] Documentar estrutura interna do PFS (diretórios, arquivos, metadados)
- [ ] Verificar extração de PFS em PKGs do acervo (se não criptografados)

---