# elfldr (ps-payload-dev) — ELF Loader para PS4/PS5

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | elfldr |
| Tipo | ELF loader para PS4 e PS5 jailbreakados |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/elfldr.md` |
| Fonte / autor | ps-payload-dev (github.com/ps-payload-dev/elfldr) |
| Licença | Open source |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, releases verificados) |

## 2. Descrição

elfldr é um ELF loader para PS4 e PS5 que aceita payloads na porta 9021. Permite carregar arquivos ELF (e binários .bin rudimentares) enviados de um computador para o console via rede, após execução de um kernel exploit. É usado como infraestrutura base para outras ferramentas (ex.: nexHEN carrega via elfldr na porta 9021).

## 3. Funcionamento documentado

### 3.1 Arquitetura

```
Computador → TCP porta 9021 → elfldr no PS4/PS5 → carrega ELF/payload na memória
```

### 3.2 Produtos de build

| Plataforma | Arquivos gerados |
|------------|-----------------|
| PS4 | `elfldr-ps4.elf`, `elfldr-ps4.bin`, `lib-elfldr.a` |
| PS5 | `elfldr-ps5.elf`, `lib-elfldr.a` |

### 3.3 Fluxo de uso

1. Execute o kernel exploit para seu firmware
2. Envie `bin_loader.lua` (suporta ELF rudimentar) via exploit host ou USB
3. Envie o payload ELF para a porta 9021 do console
4. Existe um script bash que automatiza esse processo

### 3.4 Porta de rede

| Serviço | Porta |
|---------|-------|
| elfldr | 9021 (TCP) |

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 ou PS5 jailbreakado (kernel exploit executado) |
| Rede | LAN local entre computador e console |
| Ferramenta de envio | Payload sender (ex.: PlayStation Payload Center, Blobs Payload Sender) |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| Console | PS4 / PS5 | Suportado |
| Porta | 9021 | Padrão do elfldr |
| Formato | ELF (PIE) + .bin rudimentar | Suportado |

## 6. Referências

- `[[knowledge/tools/elfldr.md]]` ← este documento
- https://github.com/ps-payload-dev/elfldr (código-fonte, releases)
- https://github.com/ItsJokerZz/nexHEN (usa elfldr na porta 9021)
- https://store.brewology.com/ps4/elfldr/ (listagem Brewology, elfldr v0.7)
- https://github.com/TheMagicalBlob/Blobs-Payload-Sender (payload sender compatível)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público, objetos de build e porta 9021 confirmados na documentação.

## 8. Observações

- Requer kernel exploit prévio (não é um jailwalk por si só)
- Objetos compilados separados para PS4 e PS5
- Biblioteca estática `lib-elfldr.a` disponível para integração em outros projetos

## 9. Pendências

- Verificar versão mais recente (v0.7 mencionada na Brewology)
- Documentar protocolo exato de envio na porta 9021
- Testar integração com diferentes payload senders
