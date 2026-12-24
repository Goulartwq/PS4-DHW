# PS4 Cheats Manager (CHTM00777)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Cheats Manager |
| Tipo | homebrew |
| Título ID | CHTM00777 |
| Content ID | IV0000-CHTM00777_00-PS4CHEATSMANAGER |
| Caminho no workspace | `pkg_extracts/PS4_Cheat_Manager/IV0000-CHTM00777_00-PS4CHEATSMANAGER.pkg` |
| Fonte / autor | Projeto PS4 Cheats Manager (cena PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Homebrew de gerenciamento de trapaças (cheats) para PS4. Distribuído como PKG encriptado/assinado (tipo 1 - Application, Scenario #0). Não é possível extrair o código-fonte diretamente; a análise foi feita por header e strings do binário.

## 3. Funcionamento documentado

- Formato: PKG PS4 (container, magic `0x7F 'CNT'`).
- Versão do formato: PKG com Scenario #0 (chunked, single scenario).
- Status: PKG encriptado/assinado — não é possível extrair código-fonte diretamente.
- Análise realizada por leitura de header e strings do binário (não dissecção de código).

O funcionamento interno (lógica de cheats, interface, syscalls) não está documentado no acervo devido à encriptação do PKG.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Firmware | Não especificado no acervo |
| Desbloqueio | GoldHEN (necessário para instalar fpkg via Package Installer) |
| Arquivo | PKG de ~18,31 MB (19.202.048 bytes) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Não especificado no acervo |
| Console testado | Não especificado no acervo |
| Limitações conhecidas | PKG encriptado, código-fonte inacessível |
| Incompatibilidades | Não documentadas no acervo |

## 6. Referências

- `pkg_extracts/PS4_Cheat_Manager/IV0000-CHTM00777_00-PS4CHEATSMANAGER.pkg` — arquivo PKG (criptografado)
- `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` — dissecção por header e strings
- `DOSSIER_PS4_HOMEBREW.md` — inventário de PKGs do workspace

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** O PKG existe e seu header/magic (`CNT`) foi confirmado; metadados (Content ID, Título ID, tamanho, tipo de PKG) foram extraídos. Porém, o conteúdo é encriptado, então o funcionamento interno não pôde ser verificado — apenas análise estática de header e strings.

## 8. Observações

- Compartilha assets similares com o Apollo Save Tool (`circle_loading`, `trp_gold`, `leon_luna.jpg`) — possível mesma base de assets, não confirmada.
- O relatório de dissecção do Cheat Manager foi usado como referência para identificar o conflito de `extracted/uroot/` (documentado no DOSSIER como pertencente ao LAPY20006/PS4 Temperature, não ao Apollo).

## 9. Pendências

- [ ] Calcular hash SHA-256 do PKG
- [ ] Verificar se há strings úteis que indiquem funções de cheat específicas
- [ ] Comparar assets com Apollo Save Tool para confirmar ou descartar mesma base
