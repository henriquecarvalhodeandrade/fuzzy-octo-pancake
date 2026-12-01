# 07. Gerenciamento de Pacotes

Os sistemas Linux dividem o gerenciamento de pacotes em dois níveis:
1. **Baixo nível (`dpkg`, `rpm`):** Instalam, consultam e removem arquivos de pacotes individuais localmente, mas **não** resolvem dependências automaticamente.
2. **Alto nível (`apt`/`apt-get`, `dnf`/`yum`, `zypper`):** Baixam pacotes de repositórios remotos e resolvem todas as dependências automaticamente.

## Tabela Comparativa: Família Red Hat (RPM) vs. Família Debian (DEB)

| Operação | Família Red Hat (`rpm` / `dnf`) | Família Debian (`dpkg` / `apt-get`) |
| :--- | :--- | :--- |
| **Instalar pacote local** | `rpm -i foo.rpm` | `dpkg --install foo.deb` |
| **Instalar pacote + dependências** | `dnf install foo` | `apt-get install foo` |
| **Remover pacote** | `rpm -e foo.rpm` | `dpkg --remove foo.deb` |
| **Remover pacote + dependências** | `dnf remove foo` | `apt-get autoremove foo` |
| **Atualizar pacote local** | `rpm -U foo.rpm` | `dpkg --install foo.deb` |
| **Atualizar pacote + dependências** | `dnf update foo` | `apt-get install foo` |
| **Atualizar todo o sistema** | `dnf update` | `apt-get dist-upgrade` |
| **Listar pacotes instalados** | `rpm -qa` ou `dnf list installed` | `dpkg --list` |
| **Ver informações/arquivos do pacote** | `rpm -qil foo` | `dpkg --listfiles foo` |
| **Buscar pacote por nome** | `dnf list "foo"` | `apt-cache search foo` |
| **Listar pacotes disponíveis** | `dnf list` | `apt-cache dumpavail foo` |
| **Descobrir a qual pacote pertence um arquivo** | `rpm -qf file` | `dpkg --search file` |

> **Nota para família SUSE / openSUSE:** Também utiliza pacotes `.rpm` em baixo nível, mas emprega o **`zypper`** como gerenciador de alto nível (ex.: `zypper search foo`, `zypper install foo`, `zypper remove foo`).
