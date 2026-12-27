# nexHEN — Homebrew Enabler PS4/PS5

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | nexHEN |
| Tipo | Homebrew Enabler (HEN) / Jailbreak payload + toolbox nativa |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/nexhen.md` |
| Fonte / autor | ItsJokerZz (github.com/ItsJokerZz/nexHEN) |
| Licença | GPL-3.0 or later |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, README e docs verificados) |

## 2. Descrição

nexHEN é um Homebrew Enabler (HEN) nativo para PS4 e PS5, construído do zero com base em projetos de código aberto da cena PS4. Permite executar homebrews, carregar plugins instantaneamente, gerenciar cheats, instalar pacotes e acessar ferramentas de sistema — tudo a partir de uma toolbox nativa nas Configurações e no menu rápido do console.

## 3. Funcionamento documentado

### 3.1 Arquitetura de carregamento

nexHEN é carregado após o exploit de entrada (WebKit ou similar) e executa como daemon em background. Sua toolbox fica acessível via `Settings > ★ nexHEN Toolbox` ou pelo menu rápido.

Fluxo:
1. Execute o exploit para seu console e firmware.
2. Carregue nexHEN (`payload.bin` via exploit host/USB, ou `nexHEN-PS4.elf` enviado a um ELF loader na porta 9021).
3. Abra a Toolbox nas Configurações ou no menu rápido.

### 3.2 Funcionalidades principais

| Funcionalidade | Detalhe |
|----------------|---------|
| Suporte multiplataforma | PS4 (FW 4.74–14.04) e PS5 (com kernel exploit compatível) |
| Plugins instantâneos | Carregados antes do jogo iniciar seu próprio código; suporte a PRX/SPRX assinados ou não, e ELF plugins |
| Cheats | Download de cheats do jogo em execução ou de todos de uma vez; fontes compatíveis com etaHEN, GoldHEN e OnionHEN |
| Instalador de pacotes | Instala PKGs do armazenamento interno, drives conectados, URL ou upload web |
| Atualizador integrado | Verifica novas versões a cada boot e baixa da toolbox |

### 3.3 Serviços de rede

| Serviço | Porta |
|---------|-------|
| ELF Loader (elfldr) | 9021 |
| BIN Loader (binldr), PS4 | 9090 |
| FTP Server (ftpsrv) | 2121 |
| Kernel Log Server (klogsrv) | 3232 |
| Web Server (websrv) | 8080 |
| Shell Server (shsrv) | 2323 |
| Debug Server (gdbsrv) | 2159 |
| Discord RPC Server (rpcsrv) | 8000 |

### 3.4 Locais de arquivos

nexHEN procura automaticamente pastas `payloads`, `plugins` e `pkgs` em `/data` e em drives conectados, incluindo pastas deixadas por outros HENs (ex.: `/data/GoldHEN/plugins`, `/data/etaHEN/payloads`).

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 (FW 4.74–14.04) ou PS5 (com kernel exploit compatível) |
| Jailbreak | Exploit de entrada funcional (WebKit ou similar) |
| Armazenamento | Drive USB (FAT32/exFAT) ou armazenamento interno para payloads, plugins e pacotes |
| Rede | Para download de atualizações e cheats via toolbox |

## 5. Compatibilidade

| Console | Firmware | Status |
|---------|----------|--------|
| PS4 | 4.74 – 14.04 | Suportado |
| PS5 | Com kernel exploit | Suportado |

**Nota:** Recursos core de fake PKG dependem de kstuff em ambos os consoles.

## 6. Referências

- `[[knowledge/tools/nexhen.md]]` ← este documento
- https://github.com/ItsJokerZz/nexHEN (código-fonte, README, documentação)
- https://github.com/ItsJokerZz/nexHEN/releases (releases)
- https://github.com/ItsJokerZz/nexHEN/tree/release/docs (documentação: toolbox, configuration, building)
- https://discord.gg/RjG4Whf (comunidade, não servidor de suporte)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público no GitHub, README e documentação verificados diretamente. Todas as portas, funcionalidades e caminhos de arquivo foram lidos na documentação oficial do projeto.

## 8. Observações

- Licença GPL-3.0 ou posterior.
- Construído sobre referências de etaHEN, PS4-HEN, Orbis Toolbox, PS4/PS5 Payload SDKs, OpenOrbis, elfldr, NineS, kstuff-ng, MinHook, nlohmann/json, TinyXML-2, tiny-AES-c, XZ Embedded, psdevwiki.

## 9. Pendências

- Verificar comportamento em FW 14.04 especificamente (último firmware suportado declarado)
- Testar integração com plugins existentes do GoldHEN
- Documentar diferenças de comportamento entre PS4 e PS5 para funcionalidades compartilhadas
