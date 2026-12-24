# PS4 Temp Monitor

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Temp Monitor |
| Tipo | homebrew |
| Título ID | BREW00083 |
| Content ID | IV0000-BREW00083_00-PS4TEMP000000000 |
| Caminho no workspace | `apps/PS4TempMonitor/src/main.cpp` |
| Fonte / autor | workspace interno (PS4 Development) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Homebrew para PlayStation 4 que monitora a temperatura do console (CPU e SoC) e exibe na tela via framebuffer. Roda no firmware 14.00 com desbloqueio GoldHEN, é compilado com a toolchain OpenOrbis e empacotado como PKG para instalação via FTP no console.

## 3. Funcionamento documentado

O fluxo principal de `main()`:

1. Desativa buffer de stdout (`setvbuf` com `_IONBF`) e inicia log.
2. Abre saída de vídeo: `sceVideoOutOpen(ORBIS_VIDEO_USER_MAIN, ORBIS_VIDEO_OUT_BUS_MAIN, 0, 0)`.
3. Cria fila de flip (`sceKernelCreateEqueue`) e registra evento de flip (`sceVideoOutAddFlipEvent`).
4. Calcula memória direta: `directMemSize = sceKernelGetDirectMemorySize() - 1`; aloca `0xC000000` alinhado a `0x200000` (tipo 3); mapeia com `sceKernelMapDirectMemory`.
5. Desenha interface no framebuffer (32bpp, acesso direto `framebuffer[py*width+px]`) com `draw_char` (pixel a pixel) e `draw_text` (string com escala).
6. Lê temperatura com `read_temp_safe(path, out_temp_c)` (abre arquivo com `fopen/fscanf`, converte m°C -> °C se > 1000).
7. Obtém temperatura via `get_soc_temperature()` (tenta `thermal_zone0/temp`, depois `hwmon0/temp1_input`) e `get_cpu_temperature()` (tenta `thermal_zone1/temp`, fallback para SoC).
8. Loop principal: lê temperatura, desenha na tela, aguarda flip de vídeo.

**Limitação real documentada:** a leitura de temperatura usa sysfs do Linux (`/sys/class/thermal/...`, `/sys/class/hwmon/...`). No PS4 nativo deveria usar APIs `sceKernelGetCpuTemperature` / `sceKernelGetSocSensorTemperature` da libkernel, com protótipos `extern "C"` se necessário.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Firmware mínimo | FW 14.00 |
| Desbloqueio | GoldHEN ativo no console |
| Dependências de build | OpenOrbis PS4 Toolchain (clang, lld, cmake, ninja, create-fself, create-gp4, pkg_build), PkgTool.Core com libssl 1.1 |
| Dependências de runtime | `libc.prx`, `libSceFios2.prx`, `right.sprx` (módulos do sistema compartilhados) |
| Instalação no console | Via FTP em `/data/pkg/` (Package Installer do GoldHEN) |
| Ferramentas de verificação | `readoelf` para inspecionar o eboot |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (GoldHEN) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Leitura de temperatura via sysfs Linux (não nativa do PS4); crash CE-34878-0 documentado; ícone `?` no XMB |
| Incompatibilidades | Não testado em outros modelos de PS4 nem em outros firmwares |

## 6. Referências

- `apps/PS4TempMonitor/src/main.cpp` — código-fonte C++ do app
- `apps/PS4TempMonitor/build.sh` — script de build
- `apps/PS4TempMonitor/Makefile` — Makefile do projeto
- `apps/PS4TempMonitor/dist/eboot.bin` — executável gerado
- `apps/PS4TempMonitor/dist/IV0000-BREW00083_00-PS4TEMP000000000.pkg` — PKG gerado
- `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` — relatório de erros de build/execução
- `DOSSIER_PS4_HOMEBREW.md` seções 6 e 8 — documentação consolidada do app e mapeamento de APIs PS4

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** O código-fonte e o build estão disponíveis e funcionando (`build.sh` gera `eboot.bin` e `.pkg` com sucesso), mas a leitura de temperatura via sysfs não foi verificada no hardware PS4 real (é limitação conhecida documentada). O crash CE-34878-0 e o ícone `?` no XMB são problemas relatados no log de erros, não resolvidos.

## 8. Observações

- Título ID `BREW00083` é convenção de homebrew da cena (prefixo `IV0000`).
- Build end-to-end validado: `cmake`, `ninja`, `create-fself`, `create-gp4`, `PkgTool.Core` e `pkg_build` todos OK.
- `build.sh` já exporta `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` e `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib` quando a pasta existe.
- Existe duplicata de `eboot.bin` entre `apps/PS4TempMonitor/eboot.bin` e `apps/PS4TempMonitor/dist/eboot.bin` (artefato de build, esperado).

## 9. Pendências

- [ ] Verificar leitura de temperatura via APIs nativas do PS4 (`sceKernelGetCpuTemperature` / `sceKernelGetSocSensorTemperature`)
- [ ] Resolver crash CE-34878-0
- [ ] Corrigir ícone `?` no XMB
- [ ] Confirmar uso de `libSceFios2.prx` (LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes, conforme log de erros 20261223.txt seção 1C)
- [ ] Calcular hash SHA-256 do `eboot.bin` e do `.pkg`
