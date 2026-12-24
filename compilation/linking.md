# Linkagem PS4

Documento de referência sobre linkagem de executáveis PS4: linker ld.lld, segmentos PT_SCE_*, eboot.bin (SELF/ELF), e flags de linkagem.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Linkagem PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/linking.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/02-workspace-architecture.mmd`, `PS4-DHW/knowledge/formats/self-elf.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o processo de linkagem de executáveis PS4: uso do linker ld.lld, segmentos PT_SCE_* do formato SELF/ELF, geração de eboot.bin, e considerações de linkagem para homebrews.

---

## 3. Funcionamento documentado

### 3.1 Linker ld.lld

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd`:

- Linker usado: `ld.lld` (parte do LLVM/OpenOrbis)
- Entrada: arquivos objeto (.o) da compilação com clang
- Saída: `eboot.bin` (formato SELF/ELF)

### 3.2 Formato SELF/ELF

Conforme `PS4-DHW/knowledge/formats/self-elf.md`:

- Executável assinado do PS4
- Formato baseado em ELF com segmentos específicos do PS4
- Segmentos PT_SCE_* (específicos do SCE/Sony)

### 3.3 Segmentos PT_SCE_*

Segmentos específicos do formato SELF do PS4. Não detalhados no acervo além da menção ao formato.

### 3.4 Saída de linkagem

| Arquivo | Local | Descrição |
|---------|-------|-----------|
| `eboot.bin` | `dist/eboot.bin` | Executável SELF/ELF principal |

---

## 4. Requisitos

- Arquivos objeto (.o) gerados pela compilação com clang
- Linker ld.lld disponível na toolchain OpenOrbis
- Script de link ou Makefile com comandos de linkagem

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Segmentos PT_SCE_* não detalhados no acervo |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build (clang → ld.lld → eboot.bin)
- `PS4-DHW/knowledge/formats/self-elf.md` — formato SELF/ELF
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain (inclui ld.lld)
- `apps/PS4TempMonitor/dist/eboot.bin` — saída de linkagem (exemplo)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Linker ld.lld e formato SELF/ELF verificados em `docs/reverse-engineering/02-workspace-architecture.mmd` e `PS4-DHW/knowledge/formats/self-elf.md`. Saída `eboot.bin` confirmada em `apps/PS4TempMonitor/dist/`.

---

## 8. Observações

- Segmentos PT_SCE_* mencionados mas não detalhados no acervo (lacuna de documentação).
- `eboot.bin` duplicado (raiz vs dist) — conflito C3 documentado em `01-workspace-inventory.md:53-54`.
- Nenhuma documentação oficial da Sony sobre segmentos PT_SCE_* no acervo.

---

## 9. Pendências

- [ ] Documentar segmentos PT_SCE_* em detalhe
- [ ] Documentar flags exatas de ld.lld para linkagem PS4
- [ ] Criar exemplo de script de linkagem
- [ ] Documentar diferença entre SELF e ELF no contexto PS4

---