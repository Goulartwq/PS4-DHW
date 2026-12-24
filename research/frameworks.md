# Frameworks PS4 — Unity/Mono, IL2CPP e Outros

Documento de referência sobre frameworks encontrados no workspace: Unity/Mono, IL2CPP, e outros frameworks de desenvolvimento para PS4.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Frameworks PS4 — Unity/Mono, IL2CPP e Outros |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/research/frameworks.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `research/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta frameworks encontrados no workspace para desenvolvimento de aplicações PS4: Unity/Mono, IL2CPP, e outros. Baseado no catálogo de pacotes e bibliotecas em `docs/reverse-engineering/04-packages-libraries.md` e na estrutura de `research/`.

---

## 3. Funcionamento documentado

### 3.1 Frameworks identificados

Conforme `docs/reverse-engineering/04-packages-libraries.md`:

| Framework | Propósito | Status | Observação |
|-----------|-----------|--------|------------|
| Unity/Mono | Engine de jogos (possível em PKGs comerciais) | Identificado | Menção no catálogo; não detalhado |
| IL2CPP | Compilador C++ para Unity (possível em PKGs comerciais) | Identificado | Menção no catálogo; não detalhado |

### 3.2 Frameworks nativos do PS4

O workspace foca em desenvolvimento nativo com OpenOrbis toolchain (clang/lld, C/C++), não em frameworks gerenciados como Unity.

### 3.3 Aplicações homebrew vs comerciais

| Tipo | Framework típico | Exemplos no workspace |
|------|-----------------|----------------------|
| Homebrew | C/C++ nativo (OpenOrbis) | PS4TempMonitor, OneFamily, etc. |
| Comercial (retail) | Possível Unity/Mono, IL2CPP | PKGs em `research/pack_doc_extracted/` (criptografados) |

---

## 4. Requisitos

- Para desenvolvimento nativo: OpenOrbis toolchain (clang/lld)
- Para análise de frameworks comerciais: ferramentas de reverse engineering (não detalhadas no acervo)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Frameworks comerciais (Unity/IL2CPP) não analisados em profundidade; PKGs criptografados impedem inspeção |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — menção a Unity/Mono e IL2CPP
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (65 PKGs, incluindo comerciais)
- `PS4-DHW/knowledge/DEVELOPMENT_METHODS.md` — métodos de RE aplicados
- `PS4-DHW/research/official-documentation.md` — documentação oficial e referências

---

## 7. Confiabilidade

**Estado:** `PARCIAL`

**Justificativa:** Unity/Mono e IL2CPP são mencionados em `docs/reverse-engineering/04-packages-libraries.md` como frameworks possíveis em PKGs comerciais, mas não são analisados em profundidade. Nenhuma implementação ou exemplo concreto desses frameworks está no acervo.

---

## 8. Observações

- O workspace foca em desenvolvimento nativo C/C++ com OpenOrbis, não em frameworks gerenciados.
- PKGs comerciais em `research/pack_doc_extracted/` são criptografados, impedindo inspeção de frameworks usados.
- Não há documentação detalhada de Unity/Mono ou IL2CPP no acervo.

---

## 9. Pendências

- [ ] Analisar se algum PKG extraído usa Unity/IL2CPP (se descriptografia estiver disponível)
- [ ] Documentar diferenças entre desenvolvimento nativo e frameworks gerenciados
- [ ] Criar guia de detecção de frameworks em binários PS4

---