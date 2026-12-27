# ps4-kit dlmalloc — Heap Allocator

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | ps4-kit dlmalloc |
| Tipo | lib |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/runtime/ps4_dlmalloc.c |
| Fonte / autor | Doug Lea (dlmalloc 2.8.6), adaptado por ShiroKlein (ps4-kit-main) |
| Licença | Aviso de Doug Lea (dlmalloc), MIT para o restante do ps4-kit |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Implementação do dlmalloc 2.8.6 com API mspace, utilizada como substituição do alocador de memória do PS4 (`sceLibcMspace` da Sony). Bloqueia com locking (não spin locks) e substitui o heap do sistema libc (~12.7 MiB de limite) por um heap gerenciado pelo kit.

---

## 3. Funcionamento documentado

- Implementa dlmalloc 2.8.6 com API mspace (espaços de memória gerenciados).
- Usa **blocking locks** (não spin locks) para sincronização de alocação.
- A tabela `SceLibcMallocReplace` em `ps4_crt1.S` encaminha todas as chamadas de `malloc` do libc do sistema para o heap do kit.
- O libc do sistema (musl do OpenOrbis) encaminha todas as alocações para o heap do kit via esta tabela.
- Funciona em conjunto com `ps4_malloc.c` (toolchain/runtime/) que substitui o malloc do OpenOrbis e falha limpo (NULL + ENOMEM) em vez de travar.

---

## 4. Requisitos

- Executar no console PS4 (via eboot.bin empacotado)
- `ps4_crt1.S` com a tabela `SceLibcMallocReplace` vinculada
- Heap dimensionado com base na memória disponível no pool do processo

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Alvo | PS4 (Orbis OS, x86_64-pc-freebsd12-elf) |
| Substitui | sceLibcMspace da Sony (~12.7 MiB de limite) |
| Mecanismo de substituição | Tabela SceLibcMallocReplace em ps4_crt1.S |
| Locking | Blocking locks (não spin locks) |
| Incompatibilidades | Nenhuma conhecida documentada |

---

## 6. Referências

- `ps4-kit-main/runtime/ps4_dlmalloc.c` — implementação dlmalloc 2.8.6 com API mspace
- `ps4-kit-main/runtime/ps4_crt1.S` — substituição do crt1.o com tabela SceLibcMallocReplace
- `ps4-kit-main/runtime/ps4_kit.h` — API pública com opções de heap
- `ps4-kit-main/toolchain/runtime/ps4_malloc.c` — substituição do malloc do OpenOrbis

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta de `ps4_dlmalloc.c` (dlmalloc 2.8.6 com API mspace, blocking locks), `ps4_crt1.S` (tabela SceLibcMallocReplace) e `ps4_kit.h` (opções de heap na API pública).

---

## 8. Observações

- O limite de ~12.7 MiB do sceLibcMspace da Sony é mencionado como contexto no código, não verificado diretamente contra artefatos da Sony.
- O dlmalloc substitui o alocador do sistema para todo o executável, incluindo Mesa (que é linkada estaticamente).
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Verificar o limite exato de ~12.7 MiB do sceLibcMspace da Sony contra artefatos oficiais
- [ ] Medir impacto de performance do dlmalloc vs sceLibcMspace em cenários reais
- [ ] Documentar integração com ps4_malloc.c (toolchain/runtime/) para falha limpa de alocação

---

*Fim do template. Não remover as seções acima.*