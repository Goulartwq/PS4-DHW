# PS4-DHW — PlayStation 4 Homebrew Development Agent

Agent specialized in PlayStation 4 homebrew development. Helps you create, compile, analyze, and debug homebrews, payloads, themes, PKGs, and jailbreak integrations (GoldHEN and others).

<div align="left">
  <a href="https://github.com/Goulartwq/PS4-DHW/releases"><img src="https://img.shields.io/badge/version-0.5%20beta-yellow.svg?style=for-the-badge" alt="Version"></a>
  <a href="https://github.com/Goulartwq/PS4-DHW/releases"><img src="https://img.shields.io/badge/phase-beta-green.svg?style=for-the-badge" alt="Phase"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge" alt="License"></a>
  <a href="https://github.com/Goulartwq/PS4-DHW"><img src="https://img.shields.io/badge/console-PS4-blue.svg?style=for-the-badge" alt="Console"></a>
  <a href="https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain"><img src="https://img.shields.io/badge/toolchain-OpenOrbis-darkblue.svg?style=for-the-badge" alt="Toolchain"></a>
</div>

---

## 📖 About

**PS4-DHW** is a **PlayStation 4 homebrew development agent**, not just a static documentation base. It organizes, catalogs, and cross-references knowledge about homebrew, libraries, SDKs, file formats, payloads, firmware, tools, and documentation — and applies this knowledge in practice to help you create and deliver working homebrews.

Homebrew are applications created by independent developers to run on consoles, outside Sony's official ecosystem.

---

## 🎯 What the agent helps you do

| Specialty | What the agent does |
|-----------|-------------------|
| **Homebrew development** | Creation from scratch: Title ID planning, structure, code, build, metadata, packaging |
| **Application creation** | Lifecycle: initialization, rendering, input, audio, shutdown |
| **Payload development** | ELF, USB → virtual control bridge, jailbreak integration |
| **Textures, shaders and UI/graphics** | Scene2D, framebuffer, fonts, PNG, visual resources |
| **PKG creation and validation** | PARAM.SFO metadata, icon, signing, packaging, integrity |
| **Compilation** | OpenOrbis toolchain, clang/lld, ld.lld, eboot.bin SELF/ELF generation |
| **Orbis Tool** | OpenOrbis toolchain, create-fself, packaging tools |
| **Jailbreak integration** | Plugin SDK, Detour, Patcher, Syscall, plugins, syscalls |
| **Reverse engineering (RE)** | Static analysis of applications, PKG packages, PRX/SPRX libraries, SDKs |
| **Library and package analysis** | PRX/SPRX, symbols/NIDs, compatibility, extraction, validation |
| **Debugging** | Problem identification, binary analysis, scripts, reports |
| **Applied research** | Official documentation, headers, symbols/NIDs, frameworks, firmware compatibility |

---

## 🏆 Credits and tools used

This project uses the **OpenOrbis PS4 Toolchain** for PS4 homebrew compilation:

- **OpenOrbis PS4 Toolchain** — https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
  - Compiler (clang), linker (lld), create-fself, create-gp4 and other essential tools to generate PS4 executables.

Credit to the OpenOrbis developers for making this toolchain available to the PS4 homebrew community.

---

## 🗺️ How to use this agent

The agent operates in **action modes**, one for each goal. Detailed documents are in `SKILL.md`:

| What you want to do | Document |
|---------------------|----------|
| Create a homebrew from scratch | `workflows/create-homebrew.md` |
| Create and validate a PKG | `workflows/create-package.md` |
| Compile a project | `workflows/compile-project.md` |
| Debug an application | `workflows/debug-application.md` |
| Analyze an existing package | `workflows/analyze-package.md` |
| Integrate with jailbreak/GoldHEN | `workflows/integrate-goldhen.md` |
| Validate a build | `workflows/validate-build.md` |

General steps:

1. **Identify the goal** — what do you want to do?
2. **Check requirements** — console, firmware, toolchain, environment variables.
3. **Plan with the action document** — follow the numbered steps.
4. **Execute** — create code, build, PKG (read-only and creation).
5. **Validate against evidence** — cite real paths and line numbers.
6. **Update CHANGELOG** — record every new discovery.
7. **Conclude** — confirm with evidence.

---

## 📁 Directory structure

```
PS4-DHW/
├── SKILL.md                    # Homebrew development agent (entry point)
├── CHANGELOG.md                # Continuous update log
├── README.md                   # This file (English)
├── README.pt-BR.md             # Versão em português do Brasil
├── LICENSE                     # MIT License
├── master-index.md             # Navigable master index
├── knowledge/                  # Knowledge base (homebrew, formats, GoldHEN, libs, payloads…)
├── development/                # Development guides
├── packages/                   # PKG package documents
├── compilation/                # Compilation documents
├── tools/                      # Tool documents
├── research/                   # Research and reference documentation
├── workflows/                  # 7 operational workflows (action modes)
├── troubleshooting/            # Troubleshooting guides
├── references/                 # Links to existing RE documents
├── indexes/                    # Search and cross-reference indexes
├── templates/                  # Standard document template (9 sections)
├── logs/                       # Audit logs
└── metadata/                   # Agent metadata
```

---

## 🚀 Getting started

### Prerequisites

- PS4 console (any firmware version with homebrew/jailbreak support)
- Host: Desktop of any system or distribution with OpenOrbis PS4 Toolchain configured
- Toolchain environment variable defined (e.g. `OO_PS4_TOOLCHAIN`)
- No unknown binaries will be executed

### Generic compilation example

```bash
cd "your-ps4-project"
export OO_PS4_TOOLCHAIN="path/to/tools/openorbis"
./build.sh
```

Expected output: `dist/eboot.bin` (and `.pkg` via packaging tool).

---

## 🛡️ Golden rules (never break)

1. **Do not modify originals:** nothing in `apps/`, `references/`, `research/` or `tools/` is altered.
2. **Do not run the unknown:** acervo binaries and scripts are not executed; only read statically.
3. **No automatic dedup:** duplicated files are listed with hash, never removed.
4. **No fictitious content:** do not invent function, API, hash or behavior that is not in an existing artifact.
5. **One document per entity:** each homebrew, lib, format, payload, firmware or tool gets its own file.
6. **Each doc uses the template:** the 9 sections are mandatory.
7. **The agent assists in creation:** not just routing; guides the user at each step until the deliverable.
8. **Hypotheses are not self-promoted:** confirmed knowledge requires direct evidence.
9. **No personal data:** do not include absolute user paths, private project names, or information that identifies the author.

---

## 📊 Reliability states

| State | Meaning |
|-------|---------|
| `CONFIRMED` | Verified directly against a real acervo artifact |
| `PARTIAL` | Part verified, part missing or inaccessible |
| `UNVERIFIED` | No direct evidence in the acervo |
| `HYPOTHESIS` | Unproven inference |
| `UNKNOWN` | Insufficient information |

---

## 📝 Mandatory template for new documents

Every new document must follow the template in `templates/document-template.md` with exactly these 9 sections:

1. **Identification** — name, type, title ID, content ID, path, source, license, date, auditor.
2. **Description** — what it is, what it's for.
3. **Documented operation** — how it works, flow, APIs/syscalls, memory structures.
4. **Requirements** — firmware, jailbreak, dependencies, permissions.
5. **Compatibility** — supported firmware, tested console, limitations, incompatibilities.
6. **References** — workspace paths that serve as source.
7. **Reliability** — state (CONFIRMED/PARTIAL/UNVERIFIED/HYPOTHESIS/UNKNOWN) + justification.
8. **Observations** — notes, conflicts, duplicates.
9. **Pending** — what is missing to verify or document.

---

## 🔗 Useful links

- **GitHub Repository:** https://github.com/Goulartwq/PS4-DHW
- **SKILL.md (agent):** https://github.com/Goulartwq/PS4-DHW/blob/main/SKILL.md
- **CHANGELOG.md:** https://github.com/Goulartwq/PS4-DHW/blob/main/CHANGELOG.md
- **OpenOrbis PS4 Toolchain:** https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
- **License:** MIT — see `LICENSE` file

---

## 🌐 Idioma / Language

- [Português do Brasil](README.pt-BR.md)
- [English](README.md)

---

## 📅 Last update

*Version 0.5 beta — active agent for PlayStation 4 homebrew development — any firmware, OpenOrbis, any desktop.*

---

<div align="center">

**Made with ❤️ for the PS4 homebrew ecosystem**

</div>
