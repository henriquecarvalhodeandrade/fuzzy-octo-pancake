# 02. Gerenciadores de Inicialização (systemd e Runlevels)

## Evolução dos Sistemas de Init
* **SysVinit (Legado):** Executava scripts sequenciais em `/etc/init.d/` baseados em *runlevels* numéricos (0 a 6). Lento por iniciar serviços um após o outro.
* **Upstart:** Sistema orientado a eventos criado pela Canonical (substituído pelo `systemd`).
* **systemd (Padrão atual):** Adotado por Debian, Ubuntu, Fedora, RHEL, openSUSE e Arch. Inicia serviços em paralelo usando *sockets* e *D-Bus*, acelerando drasticamente o boot.

## Equivalência entre Runlevels (SysVinit) e Targets (systemd)

| Runlevel SysV | Target systemd | Descrição |
| :---: | :--- | :--- |
| `0` | `poweroff.target` | Desliga o sistema (*halt*). |
| `1` | `rescue.target` | Modo monousuário (*single-user*), usado para manutenção e recuperação. |
| `2`, `3`, `4` | `multi-user.target` | Modo multiusuário completo em linha de comando (sem interface gráfica). |
| `5` | `graphical.target` | Modo multiusuário completo com interface gráfica (GUI). |
| `6` | `reboot.target` | Reinicia o sistema. |

## Comandos Essenciais do `systemctl`
```bash
# Verificar o target padrão atual
systemctl get-default

# Alternar temporariamente para modo texto ou gráfico
sudo systemctl isolate multi-user.target
sudo systemctl isolate graphical.target

# Gerenciar serviços (ex: ssh, apache2, gdm)
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh     # Habilita inicialização automática no boot
sudo systemctl disable ssh    # Desabilita inicialização automática no boot
```
