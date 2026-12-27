# Funcionalidades do GoldHEN

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN — Funcionalidades |
| Tipo | referência / funcionalidades |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-03-goldhen-specialist.md` (seção 4) |
| Fonte / autor | GoldHEN (siSTRo) — repositório `GoldHEN/GoldHEN`, README oficial |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **GoldHEN** é um payload Homebrew Enabler (HEN) para PlayStation 4 que aplica patches no sistema para habilitar execução de homebrew, instalação de pacotes (PKG/fPKG), depuração, servidores de rede e diversos recursos. Este documento cataloga as 26 funcionalidades documentadas pelo Agente 3, diferenciando recursos nativos do PS4, recursos do GoldHEN e recursos de aplicações externas.

---

## 3. Funcionamento documentado

**26 funcionalidades do GoldHEN:**

1. **Homebrew Enabler** — habilita execução de homebrew não assinado.
2. **Debug Settings** — ativa menu de debug do sistema.
3. **FTP Server (porta 2121)** — servidor FTP para transferência de arquivos.
4. **BinLoader (porta 9090)** — carrega payloads ELF/bin via rede.
5. **Klog (porta 3232)** — servidor de log de kernel.
6. **Remote Package Install (porta 12800)** — instalação remota de PKGs.
7. **Plugins** — suporte a plugins PRX via `/data/GoldHEN/plugins/`.
8. **Cheat Menu** — menu de trapaças em tempo de execução.
9. **FPS Counter** — contador de quadros por segundo.
10. **Bloqueio de atualização de firmware** — impede atualizações automáticas.
11. **Bypass de assinatura PKG** — permite instalar fpkgs (passcode zerado).
12. **Bypass de licença/NPDRM** — remove verificações de licença.
13. **Notificações do sistema** — envia notificações via `sceKernelSendNotificationRequest`.
14. **Captura de tela** — integração com `sceScreenShot*`.
15. **Gravação de vídeo** — controle via `sceVideoRecordingSetInfo`.
16. **Proibição de Remote Play** — controle via `sceRemoteplayProhibit*`.
17. **Injeção de PRX** — carrega PRX em processos via `sys_dynlib_load_prx`.
18. **Leitura/escrita de processo** — comando SDK PROCESS_RW.
19. **Informações de processo** — comando SDK PROCESS_INFO.
20. **Carregamento/descarga de PRX** — comandos SDK PROCESS_PRX_LOAD/UNLOAD.
21. **Detour de funções** — redirecionamento de APIs do sistema via Detour.h.
22. **Patcher de memória** — aplicação de patches via Patcher.h.
23. **Syscalls Orbis** — interface para syscalls via Syscall.h.
24. **Configuração via config.ini** — parâmetros de inicialização.
25. **Plugins via plugins.ini** — gerenciamento de plugins PRX.
26. **Payloads via payloads.ini** — gerenciamento de payloads.

---

## 4. Requisitos

- Exploit de entrada já executado (WebKit, Afterglow, PPPwn, etc.).
- GoldHEN carregado na memória do console.
- Para plugins: arquivos PRX em `/data/GoldHEN/plugins/` e entrada em `plugins.ini`.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 5.05 até 14.04 (varia por release) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN v2.4b18.13) |
| Limitações conhecidas | Não persistente; servidor FTP sem criptografia; código-fonte do payload privado |
| Incompatibilidades | Alguns recursos exigem firmware específico (ex.: 14.00 requer v2.4b18.13+) |

---

## 6. Referências

- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 4 (funcionalidades)
- `https://github.com/GoldHEN/GoldHEN/blob/master/README.md` — README oficial com funcionalidades
- `https://gamebrew.org/wiki/GoldHEN_PS4` — wiki com funcionalidades detalhadas
- `https://consolemods.org/wiki/PS4:GoldHEN` — wiki ConsoleMods

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** As 26 funcionalidades são documentadas no README oficial do GoldHEN e confirmadas pelo Agente 3 em seu relatório especializado, com base em fontes oficiais do GitHub.

---

## 8. Observações

- O Agente 3 diferencia claramente: recursos nativos do PS4 (syscalls, APIs Orbis) × recursos do GoldHEN (patches, FTP, BinLoader) × recursos de aplicações externas (plugins, cheats).
- O servidor FTP do GoldHEN é plain (sem criptografia), o que é uma limitação de segurança.

---

## 9. Pendências

- [ ] Documentar quais funcionalidades estão disponíveis em cada versão específica do GoldHEN
- [ ] Verificar se todas as 26 funcionalidades estão presentes na v2.4b18.13 (FW 14.00)

---