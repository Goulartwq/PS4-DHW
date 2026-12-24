# Análise de Aplicações Homebrew

Documento de referência sobre as aplicações homebrew encontradas no workspace, com dependências, confiabilidade e evidências.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Análise de Aplicações Homebrew (PS4) |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `docs/reverse-engineering/03-applications.md`, `apps/` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de `docs/reverse-engineering/03-applications.md` e `apps/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Cataloga e analisa as aplicações homebrew encontradas no workspace: PS4TempMonitor, OneFamily, PS4 Cheats Manager, Apollo Save Tool, e outras identificadas no inventário. Para cada uma, documenta identificação, dependências, formato de saída, metadados, firmware alvo e estado de confiabilidade.

---

## 3. Funcionamento documentado

### 3.1 Aplicações identificadas

Conforme `docs/reverse-engineering/03-applications.md` e o inventário (`01-workspace-inventory.md`), o workspace contém 8 aplicações documentadas com selos de confiabilidade:

| Aplicação | Caminho | Tipo | Confiabilidade |
|-----------|---------|------|----------------|
| PS4 Temp Monitor | `apps/PS4TempMonitor/` | Monitor de temperatura | PARCIAL |
| OneFamily v1.2.3 | `knowledge/homebrew/onefamily.md` | Daemon C + companion C++ | CONFIRMADO |
| PS4 Cheats Manager | `knowledge/homebrew/ps4-cheats-manager.md` | Gerenciador de trapas (PKG criptografado) | PARCIAL |
| Apollo Save Tool | `knowledge/homebrew/apollo-save-tool.md` | Backup/save (PKG) | PARCIAL |

### 3.2 PS4 Temp Monitor (aplicação primária)

**Identificação:**
- Nome: PS4 Temp Monitor
- Tipo: Homebrew de monitor de temperatura
- Título ID: `BREW00083` (em `param.sfo`, `README`, `build.sh`, `main.cpp`) — conflito com Makefile (`BREW99999`)
- Content ID: `IV0000-BREW99999...` (em `param.sfo`)
- Caminho: `apps/PS4TempMonitor/`

**Funcionamento:**
- Entry point: `main.cpp` (220 linhas)
- UI 2D: 1920x1080 via Scene2D (`apps/_common/`)
- APIs nativas: `libkernel` (temperatura, controle, vídeo)
- Saída de build: `eboot.bin` (SELF/ELF)
- Metadados: `PARAM_SFO` com `TITLE_ID=BREW00083`
- Empacotamento: `PkgTool.Core` gera `.pkg`
- Firmware alvo: FW 14.00

**Conflitos conhecidos:**
- C1: Makefile `BREW99999` vs `param.sfo`/`README`/`build.sh`/`main.cpp` `BREW00083` (`03-applications.md:46-57`, `06-consolidated-report.md:4.1`)
- C3: `eboot.bin` duplicado (raiz vs `dist`) (`01-workspace-inventory.md:53-54`)

### 3.3 Outras aplicações

- **OneFamily v1.2.3**: Homebrew duplo (daemon C + companion C++), CONFIRMADO
- **PS4 Cheats Manager**: PKG criptografado, apenas metadados, PARCIAL
- **Apollo Save Tool**: PKG dissectado, PARCIAL

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Dependências de runtime: `libc.prx`, `libSceFios2.prx` (LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes), `right.sprx`
- Toolchain: OpenOrbis para build

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Title ID inconsistente entre Makefile e param.sfo |
| Incompatibilidades | PKGs criptografados (Cheats Manager) não extraíveis sem passcode |

---

## 6. Referências

- `docs/reverse-engineering/03-applications.md` — análise detalhada de 8 aplicações
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário recursivo
- `docs/reverse-engineering/06-consolidated-report.md` — matriz cruzada e conflitos
- `apps/PS4TempMonitor/src/main.cpp` — código fonte da aplicação primária
- `PS4-DHW/knowledge/homebrew/` — documentos individuais de cada homebrew

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todas as aplicações são verificadas diretamente nos arquivos de `docs/reverse-engineering/03-applications.md` (com números de linha citados) e nos artefatos de `apps/`. Estados de confiabilidade por entidade conforme definidos em `metadata/reliability-states.md`.

---

## 8. Observações

- Conflito C1 (Title ID) não resolvido; usar `BREW00083` (param.sfo) como referência até correção.
- `extracted/uroot/` é LAPY20006 (PS4 Temperature), não Apollo (conflito C2).
- Múltiplos temas com `TITLE_ID` `CUSA17416` (Persona 5 Royal) — duplicata C4.

---

## 9. Pendências

- [ ] Resolver conflito de Title ID (Makefile vs param.sfo)
- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)
- [ ] Documentar aplicações adicionais além das 8 já identificadas

---