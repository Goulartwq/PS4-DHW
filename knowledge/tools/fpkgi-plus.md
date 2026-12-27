# FPKGi+ — Navegador, Downloader e Instalador de Pacotes PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | FPKGi+ |
| Tipo | Aplicativo homebrew PS4 (navegador/instalador de pacotes .pkg) |
| Título ID | FPKP00001 (app), FPKP00002 (background downloader) |
| Content ID | IV0000-FPKP00001_00-FPKGIPLUS0000000 |
| Caminho no skill | `knowledge/tools/fpkgi-plus.md` |
| Fonte / autor | jw-notes (github.com/jw-notes/FPKGiPLUS-PS4) |
| Licença | GNU GPL v3 |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, README e documentação detalhada verificados) |

## 2. Descrição

FPKGi+ é um aplicativo homebrew autônomo para PS4 que funciona como navegador, downloader e instalador de pacotes (.pkg). Permite apontar para listas de conteúdo próprias, navegar com capa e detalhes, baixar PKGs para o console ou drive USB, e instalar, lançar, atualizar ou excluir títulos sem sair do aplicativo. É inspirado no PKGi (bucanero) e suporta o mesmo formato de lista de conteúdo FPKGi.

## 3. Funcionamento documentado

### 3.1 Abas e navegação

| Aba | Conteúdo |
|-----|----------|
| Games, Updates, DLC, Apps, Homebrew, Emulators, Themes, Demos, PS1, PS2, PSP | Aparece apenas se a lista de conteúdo da categoria tiver entradas |
| Installed | Todos os jogos e apps das listas que estão instalados no console |

### 3.2 Lista de homebrew integrada

17 aplicativos, jogos e emuladores de código aberto prontos para download e atualização (ex.: Apollo Save Tool, RetroArch, DolphinPS4, Librarian). Cada entrada mostra capa, região, versão, tamanho e firmware mínimo necessário.

### 3.3 Downloads

- Downloads resumíveis com até 16 conexões cada
- Destino: console (`/data/pkg/`) ou drive USB
- Fila sobrevive ao fechamento do app
- Verificação de espaço livre antes de cada download
- Downloads em background (serviço `FPKP00002`, título ID `FPKP00002`, instalado em `/system/vsh/app/FPKP00002`)
- Pausa em modo de descanso, retoma ao despertar
- Notificação ao terminar ou falhar

### 3.4 Formato de lista de conteúdo (JSON)

```json
{
  "DATA": {
    "https://exemplo.com/files/MeuHomebrew.pkg": {
      "title_id": "ABCD12345",
      "name": "Meu Homebrew",
      "size": 12345678,
      "region": "USA",
      "version": "01.00",
      "min_fw": "5.05",
      "release": "2026-01-01",
      "cover_url": "https://exemplo.com/covers/ABCD12345.png"
    }
  }
}
```

Campos obrigatórios: `title_id`, `name`, `size`. Campos opcionais: `description`, `developer`, `publisher`, `genres`, `players`, `languages`, `rating`, `release_date`, `homebrew_category` (`Utilities`, `Media`, `Emulators`, `Games`).

URLs de release do GitHub permitem verificação de atualização automática.

### 3.5 Bloqueio de atualizações PSN

Desde v1.03, FPKGi+ observa a fila de downloads do console e remove atualizações do PlayStation Network para jogos instalados como pacotes falsos (que não executam sem licença). Funciona em background.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 jailbreakado com GoldHEN |
| GoldHEN | 2.3 ou posterior (para drives USB; sem GoldHEN SDK, usa credential helper do Itemzflow) |
| Rede | Para listas de conteúdo, downloads, capas e detalhes de jogos |
| Armazenamento | Armazenamento interno ou drive USB (exFAT/FAT32) |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| GoldHEN | 2.3+ | Necessário para USB drives |
| PS4 | Qualquer firmware com GoldHEN | Suportado |
| Formato de lista | FPKGi JSON | Suportado (mesmo formato do FPKGi) |

## 6. Referências

- `[[knowledge/tools/fpkgi-plus.md]]` ← este documento
- https://github.com/jw-notes/FPKGiPLUS-PS4 (código-fonte, README, documentação detalhada)
- https://github.com/jw-notes/FPKGiPLUS-PS4/releases (releases, PKG)
- https://github.com/bucanero/pkgi-ps3 (inspiração, formato FPKGi)
- https://github.com/LightningMods/Itemzflow (credential helper)
- https://store.brewology.com/ps4/fpkgi (listagem na Brewology)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público, README completo e documentação detalhada (docs/DETAILS.md) verificados. Todas as funcionalidades, formato JSON, caminhos de arquivo e requisitos confirmados.

## 8. Observações

- Não inclui jogos ou PKGs; apenas lista de homebrew integrada (17 apps de código aberto)
- O usuário é responsável por ter direito a baixar e instalar qualquer conteúdo das listas que adicionar
- Logs nunca contêm senhas, cookies ou emails
- Arquivos em `/data/FPKGiPlus/`: config.json, ContentJSONs/, metadata.json, store-metadata.json, Screenshots/, OpenMedia/, download-queue.json, service/, logs

## 9. Pendências

- Verificar release v01.07 (Dez 2026) — OrbisCast entra na lista de homebrew integrada
- Documentar exemplos de listas de conteúdo públicas existentes
- Testar integração com GoldHEN 2.4b18+
