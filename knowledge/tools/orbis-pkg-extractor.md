# orbis (Antti/orbis) — Extrator e Instalador de PKG PS4 (CLI)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | orbis |
| Tipo | Ferramenta de linha de comando (CLI) para extração e instalação de PKG PS4 |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/orbis-pkg-extractor.md` |
| Fonte / autor | Antti (github.com/Antti/orbis) |
| Licença | Open source (Rust) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público Rust, README e orbis-cli verificados) |

## 2. Descrição

orbis é um extrator de PKG e instalador de atualizações para PS4, disponível para Windows, Linux e macOS. É uma CLI e biblioteca em Rust que inspeciona parâmetros (PARAM.SFO), verifica integridade de pacotes e exporta jogos mesclados (base + update) — útil para emuladores como shadPS4.

## 3. Funcionamento documentado

### 3.1 Funcionalidades principais

| Funcionalidade | Detalhe |
|----------------|---------|
| Extrair PKG | Descompacta arquivos PKG PS4 |
| Inspecionar PARAM.SFO | Lê metadados do título, versão, região |
| Verificar integridade | Confirma que o pacote não está corrompido |
| Instalar atualização completa (full-file update) | Para uso em emulador shadPS4 |
| Exportar base + update mesclado | Gera pasta única com jogo + atualização |
| Interface | CLI (`orbis` command) + desktop app |

### 3.2 Formatos suportados

| Formato | Detalhe |
|---------|---------|
| Entrada | .pkg (PKG PS4) |
| Saída | Pasta de arquivos extraídos / jogo mesclado |
| Metadados | PARAM.SFO (inspeção) |

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Host | Windows, Linux ou macOS |
| Rust | Para compilar a partir do código-fonte (cargo) |
| Arquivo PKG | PKG PS4 para extrair/instalar |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| SO | Windows / Linux / macOS | Suportado |
| Linguagem | Rust | Implementação |
| Uso | Extração offline de PKG (PC side) | Suportado |

## 6. Referências

- `[[knowledge/tools/orbis-pkg-extractor.md]]` ← este documento
- https://github.com/Antti/orbis (código-fonte, README, orbis-cli)
- https://github.com/Antti/orbis/tree/master/orbis-cli (CLI específica)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público em Rust, orbis-cli verificado. Funcionalidades de extração, inspeção de PARAM.SFO e exportação confirmadas.

## 8. Observações

- Ferramenta PC-side (não roda no PS4)
- Útil para preparação de jogos para emulador shadPS4
- Alternativa a LibOrbisPkg e outras ferramentas de extração PKG

## 9. Pendências

- Verificar versão mais recente do orbis
- Documentar comandos CLI específicos (orbis extract, orbis install, etc.)
- Testar com PKGs de diferentes regiões e versões
