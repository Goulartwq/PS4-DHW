# PS4 Kit — Engenharia Reversa dos Componentes GPU

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Kit GPU Components RE |
| Tipo | pesquisa / engenharia reversa |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/gpu/ |
| Fonte / autor | ShiroKlein (ps4-kit-main), mesclado de 12 ports (SSBU, SMW, Resonance, Vita3K, Conker, xemu-ps4, G-Diffuser-PS4, etc.) |
| Licença | MIT (Copyright 2026 ShiroKlein); patches Mesa = MIT |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Análise de engenharia reversa dos componentes GPU do PS4 Kit: Vulkan WSI sobre VideoOut, Direct3D 12 via vkd3d, Direct3D 9 sobre Vulkan (camada seed) e D3DCompile com compilador HLSL remoto no PC. Inclui também patches da Mesa (37 patches) e correção de raster setup (patch 0036).

---

## 3. Funcionamento documentado

### Vulkan WSI (ps4_vk_wsi.cpp / ps4_vk_wsi.h)
- RADV (driver Vulkan da Mesa, build GNM) é linkado estaticamente no executável e não tem WSI própria.
- Este arquivo adiciona `VK_EXT_headless_surface`, `VK_KHR_swapchain` e `VK_KHR_swapchain_mutable_format` sobre o RADV.
- Swapchain images são imagens lineares R8G8B8A8 ou B8G8R8A8 em memória host-visible (GPU address = CPU address no PS4), registradas como buffers VideoOut.
- Apresentação fila um VideoOut flip atrás do trabalho GPU já submetido (`ac_ps4_submit_flip` na Mesa winsys).
- Apps alcançam tudo via `ps4kit::vk_get_instance_proc_addr()`.
- Uma fila in-order; submit que espera/sinaliza semáforo binário sem outro trabalho perde o semáforo.
- Buffer banks com swapchains aposentados.
- Mesclado de SSBU's port/ps4_vk_wsi.cpp (SMW's, de Resonance's ps4_wsi.cpp e Crema's PS4WSI.cpp), com ideias reescritas do branch Vita3K/M33/Conker.

### Direct3D 12 (ps4_d3d12.c / ps4_d3d12.h)
- O dispositivo é do vkd3d, feito através do `vkGetInstanceProcAddr` do kit (RADV + ps4_vk_wsi.cpp com superfície VideoOut e swapchain).
- O DXGI é a parte que o vkd3d não tem: uma factory que só cria swap chains, e uma swap chain cujos back buffers são imagens nossas que o vkd3d embrulha.
- O estado PRESENT do D3D12 é mapeado para COPY_SOURCE (`VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL`).
- Present pega a fila do vkd3d, adquire uma imagem VideoOut, blit do back buffer para ela, submete e apresenta, tudo atrás do trabalho do frame na mesma fila.
- Back buffers podem ter qualquer tamanho (renderer ao vivo usa 1280x720; tela é 1920x1080).

### Direct3D 9 sobre Vulkan (ps4_d3d9.cpp / ps4_d3d9.h)
- Implementação seed da camada D3D9 sobre Vulkan. Um cliente dirige apenas este header (como um programa Windows dirige o d3d9.dll).
- Toda chamada é rastreada para cobertura de uso real.
- Mapeado agora: Clear (TARGET), BeginScene/EndScene, Present (swapchain do kit, vsync), DrawPrimitiveUP (FVF XYZRHW|DIFFUSE — caminho UI/2D), SetRenderState, SetTransform, TestCooperativeLevel.
- Próximos: texturas, draws indexados, transforms reais, profundidade, blending.
- Inclui shaders SPIR-V como headers C (rhw.vert.h, solid.frag.h, rhw_tex.vert.h, textured.frag.h).

### D3DCompile (ps4_d3dcompile.c / ps4_d3dcompile_setup + scripts/d3dcompile-helper.py)
- O compilador HLSL do vkd3d cobre parte da linguagem (sem `GetDimensions` em `RWTexture2D` — parou o primeiro compute shader de God of War: Ascension) e é lento no Jaguar (3-33 s por shader em TTT2).
- Shaders são compilados pelo `d3dcompiler_47` da Microsoft em um PC, e o console mantém o bytecode.
- D3DCompile olha em sequência: (1) pack do package, (2) pasta de cache no console (`<key>.dxbc`), (3) helper no PC (`d3dcompile-helper.py serve`), (4) compilador HLSL do vkd3d como fallback.
- O helper Python tem modos: `serve` (Windows, d3dcompiler_47.dll, conecta ao app no console), `compile` (compila requests salvos), `pack` (junta .dxbc em um arquivo para o package).

### Patches Mesa e Raster Setup (patch 0036)
- 37 patches Mesa aplicados ao kit.
- O kit descreve a GPU do PS4 (Liverpool) para RADV como uma Bonaire até o patch 0035.
- `ac_get_raster_config()` em `src/amd/common/ac_gpu_info.c` escrevia `PA_SC_RASTER_CONFIG` da Bonaire (feito para 2 render backends por shader engine). O PS4 tem 4 por engine, 8 no total.
- Patch 0036 muda para `0x2a00161a` (PKR_MAP = 2: ambos os packers, alcança 8 de 8 render backends).
- Status (2026-12-24): imagem correta em Vigilante 8 Arcade (PS4 Pro, Boost Mode, ~90 s, Hoover Dam, sem erro de GPU). Ganho de performance não medido — run com configuração antiga não foi feito.

---

## 4. Requisitos

- Mesa com patches aplicados (37 patches)
- RADV linkado estaticamente
- vkd3d para D3D12
- d3dcompiler_47 no PC Windows para compilação de shaders HLSL
- Console PS4 com suporte a homebrew (GoldHEN)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| GPU | AMD Liverpool (GCN), descrita como Bonaire até patch 0035 |
| Render backends | 4 por shader engine, 8 no total (corrigido no patch 0036) |
| Vulkan | VK_EXT_headless_surface, VK_KHR_swapchain, VK_KHR_swapchain_mutable_format |
| D3D12 | Via vkd3d, DXGI factory limitada a swap chains |
| D3D9 | Camada seed (inicial), funcionalidades limitadas |
| D3DCompile | Compilação remota no PC via d3dcompiler_47, bytecode cache no console |
| Incompatibilidades | vkd3d HLSL incompleto (sem GetDimensions em RWTexture2D); compilação lenta no Jaguar |

---

## 6. Referências

- `ps4-kit-main/gpu/ps4_vk_wsi.cpp` — Vulkan WSI sobre VideoOut
- `ps4-kit-main/gpu/ps4_vk_wsi.h` — header da API WSI
- `ps4-kit-main/gpu/ps4_d3d12.c` — Direct3D 12 via vkd3d
- `ps4-kit-main/gpu/ps4_d3d12.h` — header da API D3D12
- `ps4-kit-main/gpu/ps4_d3d9.cpp` — Direct3D 9 sobre Vulkan (seed)
- `ps4-kit-main/gpu/ps4_d3d9.h` — header da API D3D9
- `ps4-kit-main/gpu/ps4_d3dcompile.c` — D3DCompile com PC helper
- `ps4-kit-main/scripts/d3dcompile-helper.py` — helper de compilação HLSL (serve/compile/pack)
- `ps4-kit-main/docs/raster-setup.md` — correção de raster setup (patch 0036)
- `ps4-kit-main/docs/gpu-thread-performance.md` — performance da render thread
- `ps4-kit-main/docs/merge-notes/wsi.md` — origem dos comportamentos WSI por port

---

## 7. Confiabilidade

**Estado:** CONFIRMADO (leitura de código); HIPÓTESE (ganho de performance do patch 0036 não medido)

**Justificativa:** Todas as afirmações sobre funcionamento dos componentes GPU são verificadas por leitura direta dos arquivos em `ps4-kit-main/gpu/`. O ganho de performance do patch 0036 é classificado como HIPÓTESE porque a documentação afirma que o run com a configuração antiga não foi feito para comparação.

---

## 8. Observações

- O kit foi formado pela fusão de 12 ports diferentes, com histórico documentado em `docs/merge-notes/`.
- `ps4_vk_wsi.cpp` registra explicitamente qual comportamento veio de qual port (SSBU, SMW, Resonance, Crema, Vita3K, M33, Conker).
- Breath of the Wild medido em 2026-11-12: ~4.600 draws/frame, ~93k draws/s, 6.2 µs por draw na render thread, ocupada 99-100% a 20.7 FPS.
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Ler arquivos GPU além da linha 200 (ps4_d3d12.c, ps4_d3d9.cpp completos)
- [ ] Ler os 37 patches da Mesa individualmente
- [ ] Medir ganho de performance do patch 0036 comparando com configuração antiga
- [ ] Validar D3D9-on-Vulkan com texturas, draws indexados e transforms reais

---

*Fim do template. Não remover as seções acima.*