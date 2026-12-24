# AnyController.elf

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | AnyController.elf |
| Tipo | payload |
| Caminho no workspace | `research/pack_doc_extracted/Payloads/AnyController.elf` |
| Fonte / autor | Categoria Payloads do GOLDHEN PACK V1 |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Payload ELF x86-64, não stripado. Funciona como bridge USB → controle virtual PS4. Faz parte da categoria Payloads do GOLDHEN PACK V1 (1 item: AnyController.elf).

## 3. Funcionamento documentado

- Formato: ELF x86-64, não stripado (facilita engenharia reversa).
- Função: ponte entre controle USB e controle virtual do PS4.
- Não há documentação detalhada de funcionamento interno no acervo (não foi dissecado).

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Análise | Ferramentas de RE (disassembler, decompilador) |
| Contexto | Categoria Payloads do GOLDHEN PACK V1 |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Não especificado |
| Console testado | Não especificado |
| Limitações conhecidas | Não foi dissecado; funcionamento interno não documentado |
| Incompatibilidades | ELF x86-64 pode não executar nativamente no PS4 sem adaptação |

## 6. Referências

- `research/pack_doc_extracted/Payloads/AnyController.elf` — arquivo ELF
- `research/pack_doc_extracted/00_PLANEJAMENTO.md` — menciona categoria Payloads (1 item: AnyController.elf)
- `research/pack_doc_extracted/DOSSEI_PACK_DOC.md` — dossiê do pack (seção de Payloads)

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** O arquivo `AnyController.elf` existe na categoria Payloads do pack e é identificado como ELF x86-64 não stripado. Porém, não há dissecção ou documentação de seu funcionamento interno no acervo.

## 8. Observações

- Ser não stripado o torna candidato a engenharia reversa.
- A arquitetura x86-64 é próxima ao host Linux, mas o PS4 usa AMD Jaguar — pode requerer adaptação para executar no console.

## 9. Pendências

- [ ] Calcular hash SHA-256 do `AnyController.elf`
- [ ] Realizar dissecção estática (strings, símbolos) para confirmar a função de bridge USB→controle
- [ ] Verificar se executa no PS4 ou só no host
