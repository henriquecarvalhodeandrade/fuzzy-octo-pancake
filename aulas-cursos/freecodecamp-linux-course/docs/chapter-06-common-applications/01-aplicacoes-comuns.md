# 01. Aplicações de Produtividade, Internet e Multimídia

## Ecossistema de Softwares no Desktop Linux

| Categoria | Aplicações Populares no Linux | Equivalentes Proprietários |
| :--- | :--- | :--- |
| **Navegadores Web** | Mozilla Firefox, Chromium, Google Chrome, Brave | Chrome, Edge, Safari |
| **Suíte de Escritório** | LibreOffice (Writer, Calc, Impress), OnlyOffice | Microsoft Office (Word, Excel, PowerPoint) |
| **Clientes de E-mail** | Mozilla Thunderbird, Evolution, Geary | Microsoft Outlook |
| **Edição de Imagem** | GIMP (raster), Inkscape (vetorial), Krita (ilustração) | Photoshop, Illustrator |
| **Áudio e Vídeo** | VLC Media Player, MPV, Audacity, OBS Studio, Kdenlive | Windows Media Player, Premiere, Camtasia |
| **Desenvolvimento** | VS Code, Vim/Neovim, Git, Docker, GCC/Python | Visual Studio, IDEs proprietárias |

## Formatos Universais de Distribuição de Apps
Além dos repositórios tradicionais (`apt`, `dnf`, `pacman`), o desktop Linux utiliza formatos empacotados com suas próprias dependências (*sandboxing*):
* **Flatpak:** Amplamente adotado pelo Fedora, Linux Mint e Debian (via repositório **Flathub**).
* **Snap:** Mantido pela Canonical e integrado nativamente ao Ubuntu.
* **AppImage:** Arquivo executável único e portável (`chmod +x app.AppImage && ./app.AppImage`) que roda sem necessidade de instalação.
