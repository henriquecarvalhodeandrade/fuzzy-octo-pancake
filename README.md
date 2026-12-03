# Linux Fundamentals — Course Notes & Automation Scripts (LFS101)

Structured Markdown study notes and incremental Bash setup scripts created while following the **Introduction to Linux (LFS101)** curriculum (Linux Foundation / freeCodeCamp).

> **Looking for the practical exercises?** All hands-on terminal labs, answered workbooks, and real system screenshots for these chapters are maintained in the companion lab repository: **[rique-decoder/lab-linux](https://github.com/rique-decoder/lab-linux)**.

## Repository Structure

```text
fuzzy-octo-pancake/
├── docs/
│   ├── chapter-01-the-linux-foundation/
│   ├── chapter-02-linux-philosophy-and-concepts/
│   ├── chapter-03-linux-basics-and-system-startup/
│   ├── chapter-04-graphical-interface/
│   ├── chapter-05-system-configuration-from-the-graphical-interface/
│   ├── chapter-06-common-applications/
│   ├── chapter-07-command-line-operations/
│   └── chapter-08-finding-linux-documentation/
│       ├── 01-ajuda-interna-e-man-pages.md
│       └── 02-info-pages-e-documentacao-local.md
├── add-chapter-08.sh
├── LICENSE
└── README.md
```

## Course Progress & Topics Covered

* [x] **Chapter 01 — The Linux Foundation** (Open-source ecosystem, kernel history, distributions)
* [x] **Chapter 02 — Linux Philosophy and Concepts** (Unix philosophy, kernel vs. user space, FHS directory hierarchy)
* [x] **Chapter 03 — Linux Basics and System Startup** (Boot process, UEFI/BIOS, GRUB2, `systemd` targets vs. SysVinit runlevels)
* [x] **Chapter 04 — Graphical Interface** (Display servers: X11 vs. Wayland, desktop environments, display managers)
* [x] **Chapter 05 — System Configuration from the Graphical Interface** (Network settings, display, storage, and hardware tools)
* [x] **Chapter 06 — Common Applications** (Package formats `.deb`/`.rpm`, Snap, Flatpak, AppImage, and daily utilities)
* [x] **Chapter 07 — Command Line Operations** (Navigation, `ls` permissions, hard vs. soft links/inodes, `chmod`, `/etc/passwd` vs. `/etc/shadow`, I/O redirection, `find`/`locate`, `dpkg`/`apt`)
* [x] **Chapter 08 — Finding Linux Documentation**
  * [01. Ajuda Interna e Man Pages](docs/chapter-08-finding-linux-documentation/01-ajuda-interna-e-man-pages.md)
  * [02. GNU Info Pages e Documentação Local](docs/chapter-08-finding-linux-documentation/02-info-pages-e-documentacao-local.md)

## Related Repository

| Repository | Focus | Content |
| :--- | :--- | :--- |
| **[henriquecarvalhodeandrade/fuzzy-octo-pancake](https://github.com/henriquecarvalhodeandrade/fuzzy-octo-pancake)** *(this repo)* | Theoretical & Reference Notes | Chapter-by-chapter Markdown summaries and Bash scaffolding scripts |
| **[rique-decoder/lab-linux](https://github.com/rique-decoder/lab-linux)** | Hands-on Security & Sysadmin Labs | Practical terminal exercises, output analyses, and real Debian/VirtualBox screenshots |

## License & Attribution

* **Study Notes & Documentation:** Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). You are free to share and adapt this material for study or reference, provided you give appropriate credit to **Henrique Carvalho de Andrade**, link back to this repository, and distribute any derivative work under the same license.
* **Automation Scripts (`.sh`):** Licensed under the [MIT License](LICENSE).

## Acknowledgments & Transparency

* **Curriculum Reference:** Structured around the topics of the *Introduction to Linux* course offered by The Linux Foundation via freeCodeCamp.
* **AI Assistance Disclosure:** An AI assistant (Gemini) was used as a study tutor to help structure chapter outlines and automate Markdown file generation scripts.