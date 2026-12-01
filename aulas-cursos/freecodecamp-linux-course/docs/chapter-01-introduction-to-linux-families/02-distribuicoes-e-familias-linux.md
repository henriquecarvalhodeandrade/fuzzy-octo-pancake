# 02. Distribuições e Famílias Linux

## O que é uma Distribuição Linux?
Uma **distribuição (distro)** é um sistema operacional completo construído em torno do **kernel Linux**, combinando:
* Utilitários GNU e bibliotecas do sistema (`glibc`).
* Sistema de gerenciamento de pacotes e repositórios de software.
* Gerenciador de inicialização (`systemd`, OpenRC, etc.).
* Ambiente gráfico (opcional em servidores) e aplicativos pré-configurados.

## Principais Famílias de Distribuições

| Família | Distribuições Principais | Formato de Pacote | Gerenciador de Pacotes | Características Principais |
| :--- | :--- | :--- | :--- | :--- |
| **Debian** | Debian, Ubuntu, Linux Mint, Kali Linux, Pop!_OS | `.deb` | `dpkg`, `apt` / `apt-get` | Grande estabilidade, enorme repositório de pacotes, forte presença em desktops, servidores e segurança ofensiva (Kali). |
| **Red Hat (RPM)** | RHEL, Fedora, CentOS Stream, Rocky Linux, AlmaLinux | `.rpm` | `rpm`, `dnf` / `yum` | Padrão corporativo (*enterprise*). O Fedora atua como base de inovação upstream para o Red Hat Enterprise Linux (RHEL). |
| **SUSE** | openSUSE (Leap e Tumbleweed), SUSE Linux Enterprise (SLES) | `.rpm` | `rpm`, `zypper` | Forte presença europeia e corporativa; destaque para a ferramenta administrativa centralizada **YaST** e snapshots com Btrfs. |
| **Arch / Independentes** | Arch Linux, Manjaro, Gentoo, Slackware | `.pkg.tar.zst` (Arch) | `pacman` (Arch) | Modelo *rolling release* (atualizações contínuas), minimalismo e controle granular do sistema. |

## Ciclos de Lançamento (Release Models)
* **Standard / Point Release:** Versões lançadas em intervalos regulares (ex.: Fedora a cada 6 meses).
* **LTS (Long Term Support):** Versões com suporte estendido de segurança por vários anos (ex.: Ubuntu LTS, Debian Stable, RHEL), ideais para servidores e ambientes de produção.
* **Rolling Release:** Atualizações contínuas sem necessidade de reinstalar ou migrar entre grandes versões (ex.: Arch Linux, openSUSE Tumbleweed, Kali Linux).
