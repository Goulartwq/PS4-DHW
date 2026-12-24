# Metadados do Pacote PKG PS4

Documento de referência sobre os metadados de pacotes PKG: PARAM.SFO, Content ID, Title ID, e como são usados no empacotamento.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Metadados do Pacote PKG PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/packages/package-metadata.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/formats/param-sfo.md`, `apps/PS4TempMonitor/sce_sys/param.sfo`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta os metadados de pacotes PKG do PlayStation 4: formato PARAM.SFO, campos Title ID e Content ID, e como são usados no processo de empacotamento com PkgTool.Core.

---

## 3. Funcionamento documentado

### 3.1 Formato PARAM.SFO

Conforme `PS4-DHW/knowledge/formats/param-sfo.md` e `apps/PS4TempMonitor/sce_sys/param.sfo`:

- Formato de metadados do título (TITLE, TITLE_ID, CONTENT_ID, etc.)
- 10 entradas no caso do PS4TempMonitor
- TITLE_ID=BREW00083 (em `param.sfo`, README, build.sh, main.cpp)
- CONTENT_ID=IV0000-BREW99999... (em `param.sfo`)

### 3.2 Campos de metadados

| Campo | Descrição | Exemplo (PS4TempMonitor) |
|-------|-----------|--------------------------|
| TITLE | Nome do título | PS4 Temp Monitor |
| TITLE_ID | Identificador único (9 chars) | BREW00083 (param.sfo) / BREW99999 (Makefile — conflito C1) |
| CONTENT_ID | Identificador de conteúdo | IV0000-BREW99999... |
| CATEGORY | Categoria do título | Não especificado no acervo |
| ATTRIBUTE | Atributos do título | Não especificado no acervo |
| BOOTABLE | Se é bootável | Não especificado no acervo |

### 3.3 Conflitos de metadados

| Conflito | Descrição | Onde documentado |
|----------|-----------|------------------|
| C1 | Makefile `BREW99999` vs `param.sfo` `BREW00083` | `03-applications.md:46-57`, `06-consolidated-report.md:4.1` |
| C3 | `eboot.bin` duplicado (raiz vs dist) | `01-workspace-inventory.md:53-54` |

### 3.4 Uso no empacotamento

Os metadados de PARAM.SFO são lidos pelo PkgTool.Core durante a geração do .pkg:
- TITLE_ID identifica o título no console
- CONTENT_ID vincula o conteúdo ao título
- ICON0.PNG é usado como ícone na interface do console

---

## 4. Requisitos

- `sce_sys/param.sfo` com TITLE_ID válido
- `sce_sys/icon0.png` para o ícone do título
- Title ID consistente entre Makefile, param.sfo, e código

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 (Title ID inconsistente entre fontes) |
| Incompatibilidades | PKGs criptografados (retail) não têm metadados acessíveis sem descriptografia |

---

## 6. Referências

- `apps/PS4TempMonitor/sce_sys/param.sfo` — metadados reais (10 entradas, TITLE_ID=BREW00083)
- `apps/PS4TempMonitor/Makefile` — TITLE_ID=BREW99999 (conflito C1)
- `PS4-DHW/knowledge/formats/param-sfo.md` — formato PARAM.SFO detalhado
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos documentados

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Metadados verificados diretamente em `apps/PS4TempMonitor/sce_sys/param.sfo` (10 entradas) e conflitos documentados em `docs/reverse-engineering/06-consolidated-report.md`.

---

## 8. Observações

- Conflito C1: Title ID inconsistente entre Makefile (`BREW99999`) e param.sfo/README/build.sh/main.cpp (`BREW00083`).
- CONTENT_ID `IV0000-BREW99999...` em param.sfo usa BREW99999, não BREW00083 — possível inconsistência adicional.
- Nenhuma documentação oficial da Sony sobre PARAM.SFO no acervo.

---

## 9. Pendências

- [ ] Documentar todos os 10 campos do PARAM.SFO do PS4TempMonitor
- [ ] Documentar formato binário detalhado do PARAM.SFO
- [ ] Resolver conflito C1 (documentar, não corrigir originais)
- [ ] Adicionar exemplo de PARAM.SFO para novo homebrew

---