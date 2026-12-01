# 01. Arquitetura Gráfica (X11, Wayland e Display Managers)

## Como Funciona a Interface Gráfica no Linux
Ao contrário de sistemas onde a interface gráfica é acoplada ao kernel, no Linux o ambiente gráfico é modular e roda em **User Space**:

1. **Servidor Gráfico (Display Server):** Desenha janelas na tela e captura eventos de teclado e mouse.
   * **X Window System (X11 / X.Org):** Arquitetura clássica cliente-servidor criada nos anos 1980. Permite encaminhamento gráfico via rede (`ssh -X`), mas possui código legado complexo e limitações de segurança/isolamento entre janelas.
   * **Wayland:** Protocolo moderno que substitui o X11 na maioria das distros atuais (Debian, Fedora, Ubuntu). Simplifica o pipeline gráfico, melhora o desempenho e isola janelas por segurança.
2. **Display Manager (Gerenciador de Login):** Tela gráfica onde o usuário digita login e senha e escolhe a sessão desejada (ex.: **GDM** no GNOME, **SDDM** no KDE Plasma, **LightDM** no XFCE/Linux Mint).
3. **Window Manager (Gerenciador de Janelas):** Controla bordas, posicionamento, redimensionamento e foco das janelas (ex.: Mutter, KWin, Xfwm, i3).
4. **Desktop Environment (Ambiente de Desktop):** Conjunto integrado de gerenciador de janelas, painéis, menus, gerenciador de arquivos e aplicativos padrão.

## Atalhos Úteis de Sessão Gráfica
* `Ctrl + Alt + F1` ou `F2`: Retorna à sessão gráfica (varia conforme a distro).
* `Ctrl + Alt + F3` até `F6`: Alterna para terminais virtuais em modo texto (TTY).
* `Alt + F2`: Abre a caixa de execução rápida de comandos no GNOME/KDE.
