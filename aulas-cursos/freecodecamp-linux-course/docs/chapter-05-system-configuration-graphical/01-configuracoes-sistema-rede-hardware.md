# 01. Configurações de Sistema, Rede e Hardware via GUI

## Painéis de Controle das Distribuições
Cada ambiente gráfico centraliza as configurações administrativas em uma interface dedicada:
* **GNOME:** *Settings* (`gnome-control-center`).
* **KDE Plasma:** *System Settings* (`systemsettings`).
* **XFCE / Linux Mint:** *Settings Manager* (`xfce4-settings-manager`).
* **openSUSE / SUSE:** *YaST* (*Yet another Setup Tool*) — ferramenta completa tanto em modo gráfico quanto em modo texto (`ncurses`).

## Principais Áreas de Configuração via GUI

### 1. Rede e Internet (NetworkManager)
* Gerenciamento de conexões cabeadas (Ethernet), Wi-Fi, VPNs (OpenVPN, WireGuard) e proxy.
* Configuração de endereçamento IPv4/IPv6 (automático via **DHCP** ou **Manual/Estático**), máscara de sub-rede, gateway e servidores DNS.
* O applet gráfico comunica-se diretamente com o daemon `NetworkManager` (que também pode ser controlado via terminal com `nmcli` ou `nmtui`).

### 2. Monitores, Energia e Periféricos
* **Displays:** Ajuste de resolução, taxa de atualização (Hz), escala fracionária e disposição de múltiplos monitores (espelhado ou estendido).
* **Power Management:** Perfis de energia (Economia, Balanceado, Desempenho), suspensão automática e comportamento ao fechar a tampa do notebook.
* **Teclado e Idioma:** Adição de layouts (ex.: Português Brasil ABNT2 / Inglês Internacional) e atalhos de teclado personalizados.

### 3. Data, Hora e Fuso Horário
* Sincronização automática via protocolo **NTP** (*Network Time Protocol*, gerenciado pelo `systemd-timesyncd` ou `chrony`) e seleção de fuso horário (ex.: `America/Sao_Paulo`).

### 4. Usuários e Atualizações Gráficas
* Criação de contas padrão ou administrador (`sudo`), alteração de senha e login automático.
* Atualização de pacotes e firmware via lojas gráficas (**GNOME Software**, **KDE Discover** ou **Mint Update Manager**).
