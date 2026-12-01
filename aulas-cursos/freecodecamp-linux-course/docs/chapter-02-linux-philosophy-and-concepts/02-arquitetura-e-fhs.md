# 02. Arquitetura do Sistema e FHS

## Camadas da Arquitetura Linux
1. **Hardware:** CPU, memória RAM, discos de armazenamento e periféricos.
2. **Kernel Linux:** Gerencia memória, escalonamento de processos, drivers de dispositivos, rede e chamadas de sistema (*syscalls*). Opera em **Kernel Space** (modo privilegiado).
3. **Shell e Bibliotecas do Sistema:** Interface entre o usuário/aplicações e o kernel (ex.: `bash`, `zsh`, `glibc`). Opera em **User Space**.
4. **Aplicações e Ambiente Gráfico:** Servidores web, compiladores, navegadores e ambientes de desktop.

## FHS — Filesystem Hierarchy Standard
No Linux não existem letras de unidade (`C:\`, `D:\`). Todos os discos e partições são montados em uma única árvore invertida que começa na raiz **`/`**.

| Diretório | Finalidade |
| :--- | :--- |
| **`/`** | Diretório raiz (*root directory*), ponto de partida de toda a hierarquia. |
| **`/bin`** | Binários essenciais de comandos básicos (`ls`, `cp`, `bash`) — em distros modernas é um link simbólico para `/usr/bin`. |
| **`/sbin`** | Binários essenciais de administração do sistema (`fdisk`, `reboot`, `iptables`) — link para `/usr/sbin`. |
| **`/boot`** | Arquivos necessários para a inicialização: imagem do kernel (`vmlinuz`), `initrd` e arquivos do bootloader (`GRUB`). |
| **`/dev`** | Arquivos especiais de dispositivos de hardware (discos `/dev/sda`, terminais `/dev/tty`, `/dev/null`). |
| **`/etc`** | Arquivos de configuração global do sistema e de serviços (em texto plano). |
| **`/home`** | Diretórios pessoais dos usuários comuns (ex.: `/home/henrique`). |
| **`/root`** | Diretório pessoal exclusivo do superusuário (`root`). |
| **`/lib` e `/lib64`** | Bibliotecas compartilhadas essenciais e módulos do kernel. |
| **`/media` e `/mnt`** | Pontos de montagem para mídias removíveis (`/media`) e montagens temporárias (`/mnt`). |
| **`/opt`** | Softwares adicionais de terceiros instalados fora do gerenciador padrão. |
| **`/proc` e `/sys`** | Sistemas de arquivos virtuais em memória que expõem informações do kernel, processos e hardware em tempo real. |
| **`/tmp`** | Arquivos temporários (geralmente limpos a cada reinicialização). |
| **`/usr`** | Programas, bibliotecas e documentações de usuário (*Unix System Resources*). |
| **`/var`** | Dados variáveis que crescem durante a operação: logs (`/var/log`), bancos de dados, filas de impressão e cache. |
