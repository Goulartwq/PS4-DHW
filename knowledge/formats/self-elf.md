# Formato SELF / ELF PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | SELF / ELF PS4 |
| Tipo | formato |
| Caminho no workspace | `apps/PS4TempMonitor/dist/eboot.bin`, `research/pack_doc_extracted/Payloads/AnyController.elf` |
| Fonte / autor | Sony (formato de executável assinado PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Formato de executável do PlayStation 4. O `eboot.bin` é o ponto de entrada de todo homebrew/jogo PS4. Pode ser SELF (assinado, para console) ou ELF (não assinado, para desenvolvimento/RE). O workspace contém `eboot.bin` (build do PS4TempMonitor) e `AnyController.elf` (payload x86-64, não stripado).

## 3. Funcionamento documentado

**eboot.bin (PS4TempMonitor):**
- Gerado pelo build OpenOrbis via `create-fself`.
- Executável do homebrew de monitor de temperatura.
- Existe duplicata entre `apps/PS4TempMonitor/eboot.bin` e `apps/PS4TempMonitor/dist/eboot.bin` (artefato de build).

**AnyController.elf (payload):**
- Payload ELF x86-64, não stripado.
- Função: bridge USB → controle virtual PS4.
- Local: `research/pack_doc_extracted/Payloads/AnyController.elf`.

Ferramentas de inspeção disponíveis: `readoelf` (OpenOrbis), `fix_elf_for_ps4.py` (script do workspace).

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Ferramenta de build | `create-fself` (OpenOrbis) para gerar eboot assinado |
| Ferramenta de inspeção | `readoelf`, `fix_elf_for_ps4.py` |
| Para execução no console | GoldHEN com patches de assinatura ativos (se SELF não assinado oficialmente) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Depende do eboot; homebrews da cena rodam em FW com GoldHEN |
| Console testado | PS4 Slim, FW 14.00 (eboot do PS4TempMonitor) |
| Limitações conhecidas | ELF não stripado (AnyController) facilita RE; SELF assinado requer ferramentas de assinatura |
| Incompatibilidades | ELF x86-64 (AnyController) não executa nativamente no PS4 (arquitetura do console é x86-64 AMD Jaguar; pode requerer adaptação) |

## 6. Referências

- `apps/PS4TempMonitor/dist/eboot.bin` — executável do PS4TempMonitor
- `apps/PS4TempMonitor/eboot.bin` — duplicata de build
- `research/pack_doc_extracted/Payloads/AnyController.elf` — payload ELF
- `scripts/fix_elf_for_ps4.py` — script de correção de ELF
- `DOSSIER_PS4_HOMEBREW.md` seção 7 — OpenOrbis: ferramentas, estrutura e fluxo de build

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** O `eboot.bin` é gerado e validado pelo build do PS4TempMonitor (`build.sh` OK); o `AnyController.elf` está presente em `research/pack_doc_extracted/Payloads/`; ferramentas `readoelf` e `create-fself` confirmadas funcionais (`--help` OK).

## 8. Observações

- O payload `AnyController.elf` é x86-64 e não stripado, o que o torna candidato a engenharia reversa.
- A arquitetura do PS4 (AMD Jaguar x86-64) é próxima ao x86-64 do host, mas não idêntica — o ELF pode não executar diretamente no console sem adaptação.

## 9. Pendências

- [ ] Calcular hash SHA-256 do `eboot.bin` e do `AnyController.elf`
- [ ] Documentar se o `AnyController.elf` executa no PS4 ou só no host
