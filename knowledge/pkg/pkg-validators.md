# Validadores de PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Validadores de PKG PS4 |
| Tipo | tool / validação |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-04-pkg-package-research.md` (seção 5) |
| Fonte / autor | Vários (LibOrbisPkg, Orbis, ps4-pkg-validator, PkgToolBox, PS4 PKG Tool) |
| Licença | Varia por ferramenta |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Os **validadores de PKG** são ferramentas que verificam a integridade e a estrutura de arquivos PKG do PlayStation 4. Eles verificam o magic, o header, a tabela de entradas, os digests e, quando aplicável, a assinatura/criptografia. São essenciais para garantir que um PKG não está corrompido antes de tentar instalá-lo no console.

---

## 3. Funcionamento documentado

**Validadores catalogados:**

| Ferramenta | Linguagem | Função | Confiança |
|------------|-----------|--------|-----------|
| LibOrbisPkg pkg_validate | C++ | Validação de PKG/SFO/PFS | ALTA |
| Orbis verify | Rust | Verificação de integridade PKG | ALTA |
| ps4-pkg-validator | Python | Parser SFO, PKG_MAGIC 0x7F434E54 | MÉDIA |
| PkgToolBox | multiplataforma | Toolbox PSP/PS3/PS4/PS5 | MÉDIA-ALTA |
| PS4 PKG Tool | .NET 10 | Gerenciamento de PKG Windows | ALTA |

**O que os validadores verificam:**
- Magic `0x7FCNT` (0x7F434E54) no início do arquivo.
- Estrutura do header PKG (0x5A0 bytes).
- Tabela de entradas e IDs válidos.
- Digests/hashes dos arquivos internos.
- Estrutura PFS (quando presente).
- PARAM.SFO válido (magic `\x00PSF`).

---

## 4. Requisitos

- Arquivo PKG para validar.
- Dependências da ferramenta (ex.: .NET runtime para PS4 PKG Tool, Java para ps4-pkg-manager, Python para ps4-pkg-validator).
- Para PKGs criptografados: a validação de integridade pode ser limitada sem a chave de descriptografia.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato | PKG PS4 |
| Console testado | PS4 Slim, FW 14.00 (validação feita no host, não no console) |
| Limitações conhecidas | Validação de PKGs criptografados requer chave; PkgTool.Core requer .NET + libssl 1.1 |
| Incompatibilidades | Validadores específicos de PS3/PS5 não funcionam com PKG PS4 |

---

## 6. Referências

- `research-lab/reports/agente-04-pkg-package-research.md` — seção 5 (validadores)
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg (pkg_validate)
- `https://github.com/Antti/orbis` — Orbis (verify)
- `https://github.com/Nigel1992/ps4-pkg-validator` — ps4-pkg-validator (Python)
- `https://github.com/seregonwar/PkgToolBox` — PkgToolBox
- `https://github.com/pearlxcore/PS4PKGTool` — PS4 PKG Tool

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Os validadores e suas funções são confirmados pelos repositórios oficiais no GitHub. LibOrbisPkg e Orbis são ferramentas amplamente usadas na cena PS4 com documentação pública.

---

## 8. Observações

- O PS4-DHW já tem `packages/validation.md` (tarefa 39 do ledger) que cobre validação de pacotes. Este documento expande com o catálogo específico de validadores de PKG do Agente 4.
- Não há contradição entre os documentos.

---

## 9. Pendências

- [ ] Testar validadores contra PKGs do acervo do workspace
- [ ] Documentar quais validadores funcionam com PKGs criptografados vs não criptografados

---