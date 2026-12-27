# PS4 Kit — Ferramentas de Transferência de Arquivos (FTP)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Kit FTP Tools |
| Tipo | tool |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/scripts/ |
| Fonte / autor | ShiroKlein (ps4-kit-main) |
| Licença | MIT (Copyright 2026 ShiroKlein) |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Conjunto de scripts Bash e Python para transferência de arquivos entre o PC host e o console PS4 via FTP (porta 2121, GoldHEN). Inclui envio de pacotes .pkg, download de logs de diagnóstico (crash, trace, profile) e captura ao vivo do kernel log do GoldHEN.

---

## 3. Funcionamento documentado

- `upload.sh`: envia um pacote `.pkg` para `/data/pkg` no console via FTP, remove versões anteriores do mesmo pacote. Usa `curl` com protocolo FTP. Porta padrão 2121. Console via argumento ou variável `PS4_HOST`. **Deve rodar no Windows (Git Bash), não no WSL** — uploads do WSL são desfeitos pelo console um minuto depois.
- `crashlog.sh`: baixa arquivos de diagnóstico do console (`boot-trace.log`, `crash.log`, `hang.log`, logs do app, arquivos de falha do driver GPU) e simboliza endereços de crash contra o ELF da build que rodou.
- `profile.sh`: baixa arquivos dos profilers do console (`samples.log` do sampler de 1 kHz, `profile.log` do hot-spot profiler, `profile_<n>.txt` do burst profiler) e simboliza contra a build.
- `diag-env.sh`: compartilhado por `crashlog.sh` e `profile.sh` — carrega configurações (arquivo, ambiente, linha de comando) e fornece helpers de FTP e symbolizer.
- `diag.conf.example`: arquivo de exemplo de configuração com chaves `PS4_HOST`, `PS4_FTP_PORT`, `PS4_DATA_DIR`, `PS4_TITLE_ID`, `PS4_APP_NAME`, `PS4_BUILD_ROOT`, `PS4_ELF_DIR`, `PS4_LOGS_DIR`.
- `klog-capture.py`: captura ao vivo do kernel log do GoldHEN via TCP porta 3232, reconecta se o console derruba o link, para após core dump do título ou limite de tempo.

---

## 4. Requisitos

- Console PS4 com GoldHEN ativo (FTP na porta 2121, kernel log na porta 3232)
- PC host com `curl`, `python3`, `llvm-symbolizer-21` (para simbolização)
- Variáveis de ambiente: `PS4_HOST`, `PS4_FTP_PORT` (ou arquivo `kit.conf`)
- Acesso de rede ao console (mesma LAN)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Porta FTP | 2121 (padrão do GoldHEN) |
| Porta kernel log GoldHEN | 3232 (TCP) |
| Console alvo | 192.168.0.90 ou 192.168.0.212 (configurável) |
| Host recomendado | Windows (Git Bash) — WSL não é suportado para upload |
| Simbolização | `llvm-symbolizer-21` em WSL |
| Incompatibilidades | Uploads enviados de dentro do WSL são desfeitos pelo console após ~1 minuto |

---

## 6. Referências

- `ps4-kit-main/scripts/upload.sh` — envio de pacote .pkg via FTP para /data/pkg
- `ps4-kit-main/scripts/crashlog.sh` — download de logs de diagnóstico e simbolização
- `ps4-kit-main/scripts/profile.sh` — download de arquivos de profiler
- `ps4-kit-main/scripts/diag-env.sh` — configurações compartilhadas e helpers FTP
- `ps4-kit-main/scripts/diag.conf.example` — exemplo de configuração kit.conf
- `ps4-kit-main/scripts/klog-capture.py` — captura ao vivo do kernel log GoldHEN (TCP 3232)

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta dos scripts em `ps4-kit-main/scripts/`, incluindo `upload.sh` (nota sobre WSL vs Windows), `crashlog.sh`, `profile.sh`, `diag-env.sh`, `diag.conf.example` e `klog-capture.py`.

---

## 8. Observações

- O console alvo não tem valor padrão — deve ser especificado via argumento ou `PS4_HOST`, pois diferentes ports usam consoles diferentes (192.168.0.90 e 192.168.0.212).
- O `upload.sh` remove automaticamente versões antigas do mesmo pacote no console (`<Nome>-vXX.YY.pkg` substitui versões anteriores).
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Documentar fluxo completo de diagnóstico (crash → download → simbolização → análise)
- [ ] Validar comportamento de `klog-capture.py` em captura prolongada (>4 horas)
- [ ] Documentar integração com `profile.py` para agregação de amostras por função

---

*Fim do template. Não remover as seções acima.*