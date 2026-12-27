# BGFT API — Background File Transfer PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | BGFT API (Background File Transfer) |
| Tipo | API / serviço de sistema |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` (seção 4.3); `tools/openorbis/include/orbis/Bgft.h`; `tools/openorbis/include/orbis/_types/bgft.h` |
| Fonte / autor | Sony (API oficial Orbis OS); headers OpenOrbis |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

A **BGFT (Background File Transfer)** é um serviço de sistema local do PlayStation 4 que gerencia transferências de arquivos em background. Diferente do FTP (protocolo de rede cliente-servidor), o BGFT é um serviço do sistema operacional Orbis que roda localmente no console, acessível através da biblioteca `libSceBgft.sprx`.

---

## 3. Funcionamento documentado

**Structs da API BGFT:**

| Struct | Descrição |
|--------|-----------|
| `_OrbisBgftInitParams` | Parâmetros de inicialização do serviço BGFT |
| `_OrbisBgftDownloadParam` | Parâmetros de uma tarefa de download |
| `_OrbisBgftTaskProgress` | Progresso de uma tarefa de transferência |

**Funções da API:**

| Função | Descrição |
|--------|-----------|
| `sceBgftServiceInit` | Inicializa o serviço BGFT |
| `sceBgftServiceTerm` | Encerra o serviço BGFT |
| `sceBgftDownloadRegisterTask` | Registra uma nova tarefa de download |
| `sceBgftStartTask` | Inicia uma tarefa registrada |
| `sceBgftPauseTask` | Pausa uma tarefa em andamento |
| `sceBgftResumeTask` | Retoma uma tarefa pausada |
| `sceBgftStopTask` | Para/cancela uma tarefa |
| `sceBgftGetProgress` | Obtém o progresso de uma tarefa |
| `sceBgftFindTaskByContentId` | Busca tarefa por Content ID |

**Sub-tipos de tarefa BGFT:**

| Sub-tipo | Descrição |
|----------|-----------|
| UNKNOWN | Tipo desconhecido |
| PHOTO | Transferência de foto |
| MUSIC | Transferência de música |
| VÍDEO | Transferência de vídeo |
| MARLIN_VIDEO | Vídeo Marlin (DRM) |
| UPDATA_ORBIS | Atualização do Orbis |
| GAME | Jogo |
| GAME_AC | Jogo (AC) |
| GAME_PATCH | Patch de jogo |
| GAME_LICENSE | Licença de jogo |
| SAVE_DATA | Dados de save |
| CRASH_REPORT | Relatório de crash |
| PACKAGE | Pacote (PKG) |

**Sysmodule:** `0x8000002A`

---

## 4. Requisitos

- Biblioteca `libSceBgft.sprx` disponível no console.
- Acesso às funções syscall do BGFT (requer privilégios adequados).
- Para download: Content ID, URL de origem, local de destino.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Sistema | Orbis OS (PS4) |
| Console testado | Não testado no workspace (apenas documentação de headers) |
| Limitações conhecidas | Serviço local (não protocolo de rede); requer libSceBgft.sprx |
| Incompatibilidades | Não é protocolo de rede como FTP; não pode ser acessado de outro dispositivo diretamente |

---

## 6. Referências

- `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` — seção 4.3 (API BGFT)
- `tools/openorbis/include/orbis/Bgft.h` — header BGFT local
- `tools/openorbis/include/orbis/_types/bgft.h` — tipos BGFT locais
- `https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain` — OpenOrbis toolchain (headers BGFT)
- `https://github.com/flatz/ps4_stub_lib_maker_v2` — bgft.h original
- `https://github.com/nikolaevich23/PKGi-PS4` — AppInstaller.cpp (uso de BGFT + AppInstUtil)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** As structs e funções da API BGFT são confirmadas pelos headers locais no workspace (`tools/openorbis/include/orbis/Bgft.h` e `_types/bgft.h`) e documentadas pelo Agente 5.

---

## 8. Observações

- O Agente 5 compara FTP vs BGFT: FTP é protocolo de rede (cliente-servidor, sem criptografia); BGFT é serviço de sistema local (background, requer libSceBgft.sprx).
- O BGFT é usado por ferramentas como PKGi-PS4 para instalação de pacotes.

---

## 9. Pendências

- [ ] Documentar exemplo de uso da API BGFT em código homebrew
- [ ] Verificar quais sub-tipos de tarefa são usados por ferramentas do acervo

---