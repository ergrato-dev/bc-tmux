<p align="center">
  <img src="assets/bootcamp-header.svg" alt="tmux Bootcamp — Zero to Advanced" width="800">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey.svg" alt="License CC BY-NC-SA 4.0"></a>
  <a href="#"><img src="https://img.shields.io/badge/weeks-13-yellow.svg" alt="13 Weeks"></a>
  <a href="#"><img src="https://img.shields.io/badge/hours-130-orange.svg" alt="130 Hours"></a>
  <a href="#"><img src="https://img.shields.io/badge/tmux-≥3.4-1BB91F?logo=tmux&logoColor=white" alt="tmux ≥ 3.4"></a>
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/🇪🇸_Español-C60B1E?style=for-the-badge&logoColor=white" alt="Versión en Español"></a>
</p>

---

## 📋 Description

A **13-week (~3 months) Zero to Advanced** bootcamp on **tmux**, the terminal multiplexer. Self-paced, **10 h/week**, 100% hands-on: you start without ever having opened tmux and finish with your own configured, scriptable, reproducible work environment that runs locally, over SSH and in pair programming sessions.

> The course content is written in Spanish. This page is an English summary.

### 🎯 Goals

By the end of the bootcamp you will be able to:

- ✅ Explain the tmux server/client model and never lose work to a closed terminal or a dropped SSH connection
- ✅ Move fluently between sessions, windows and panes, and use `session:window.pane` targets
- ✅ Copy through copy-mode and buffers to the system clipboard, locally and over SSH (OSC 52)
- ✅ Write a modular configuration and understand server/session/window/pane option scopes
- ✅ Design your own key bindings and key tables, with prefix-less navigation that respects any full-screen program
- ✅ Build your own status line with formats, conditionals and styles, without plugins
- ✅ Troubleshoot `TERM`, 24-bit color, undercurl and extended keys
- ✅ Automate project environments with idempotent scripts, hooks, popups and menus
- ✅ Use plugins with judgment and write your own
- ✅ Work with remote and nested tmux, and share sessions securely

---

<!-- uso-ia:inicio -->
## 🤖 AI Use and Academic Integrity

> [!IMPORTANT]
> **You may use AI, but you must disclose and cite it.** Every submission includes a `USO-IA.md` file,
> even if you did not use AI. Submissions without it are not graded. Concealing AI use is treated as
> plagiarism.

- 📜 [AI use policy](docs/uso-de-ia.md) (in Spanish): what to disclose, how to cite it and how it affects grading.
- 📝 [`USO-IA.md` template](docs/plantillas/USO-IA.md) (in Spanish): copy it into every submission.

This material was developed with the assistance of generative AI. The commit history records the participation of Claude (Anthropic). The bootcamp author is responsible for its content.
<!-- uso-ia:fin -->

---

## 🗓️ Structure

|        Phase           | Weeks | Hours | Main topics                                                   |
| :--------------------: | :---: | :---: | ------------------------------------------------------------- |
| **Fundamentals**       |  1-4  |  40h  | Server/client, windows, panes, sessions, copy mode            |
| **Configuration**      |  5-8  |  40h  | Options, key bindings, formats, status line, terminal & color |
| **Automation**         | 9-11  |  30h  | Scripting, hooks, popups, menus, plugins                      |
| **Advanced**           | 12-13 |  20h  | Remote, collaboration, control mode, capstone                 |

**Total: 13 weeks** | **130 hours** | Week index with status: [bootcamp/README.md](bootcamp/README.md)

### 🗺️ 13-Week Plan

| Week | Topic | Weekly project (`tmux-kit`) |
|------|-------|-----------------|
| [01 — First steps and the client-server model](bootcamp/week-01-primeros_pasos_y_modelo_cliente_servidor/README.md) | `tmux-kit` with `bin/check-version` and `bin/kit-tree` |
| [02 — Windows and panes](bootcamp/week-02-ventanas_y_paneles/README.md) | Reproducible 3-pane work layout |
| [03 — Sessions, targets and sockets](bootcamp/week-03-sesiones_targets_y_sockets/README.md) | Script to list and jump between sessions |
| [04 — Copy mode, buffers and clipboard](bootcamp/week-04-copy_mode_buffers_y_portapapeles/README.md) | Clipboard working locally and over SSH |
| [05 — Configuration and option scopes](bootcamp/week-05-configuracion_y_alcance_de_opciones/README.md) | Modular `tmux.conf` + `conf.d/` with hot reload |
| [06 — Key bindings, key tables and navigation](bootcamp/week-06-key_bindings_tablas_y_navegacion/README.md) | Custom resize mode + editor-agnostic `C-h/j/k/l` navigation |
| [07 — Formats and the status line](bootcamp/week-07-formats_y_status_line/README.md) | Custom status line, no plugins |
| [08 — Terminal, color and debugging](bootcamp/week-08-terminal_color_y_depuracion/README.md) | Color/keys test suite + troubleshooting guide |
| [09 — Scripting tmux from the shell](bootcamp/week-09-scripting_de_tmux_desde_shell/README.md) | Idempotent `bin/dev-up` |
| [10 — Hooks, popups and menus](bootcamp/week-10-hooks_popups_y_menus/README.md) | Project picker popup + action menu + hooks |
| [11 — Plugins and ecosystem](bootcamp/week-11-plugins_y_ecosistema/README.md) | Own plugin `plugin/tmux-kit.tmux`, tag-pinned plugins and `bin/kit-plugins` |
| [12 — Remote, collaboration and control mode](bootcamp/week-12-remoto_colaboracion_y_control_mode/README.md) | Nested-tmux toggle, remote status bar and `bin/kit-pair` to share a session |
| [13 — Capstone project](bootcamp/week-13-proyecto_integrador/README.md) | Final `tmux-kit` with `install.sh` and its own checks in `tests/` |

Each week: minimal theory (≤ 45 min), 10 knowledge questions (15 min), 6 hands-on labs (6 h) and a weekly project (3 h). Assessment: Knowledge 30% / Performance 40% / Product 30%, with **at least 70% in each**.

---

## 🛠️ Tools

| Tool | Version | Use |
|------|---------|-----|
| Ubuntu | **24.04 LTS** (native or WSL2) or macOS | Minimum system |
| tmux | **≥ 3.4** | Core tool |
| Docker | Engine 27+ with Compose v2 | Lab and autograding |
| bash, jq, shellcheck, git | Ubuntu 24.04 versions | Scripts and autograding |
| fzf / uv | ≥ 0.44 / 0.12.x | Weeks 10 / 11 (Python always via uv) |

Exact versions: [docs/stack-versions.md](docs/stack-versions.md).

## 🚀 Quick Start

```bash
git clone https://github.com/ergrato-dev/bc-tmux.git
cd bc-tmux
docker compose build
./scripts/verificar-semana.sh --doctor
```

---

## 📄 License

Licensed under **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**. See [LICENSE](LICENSE).

<p align="center">
  Made with ❤️ for the developer community
</p>
