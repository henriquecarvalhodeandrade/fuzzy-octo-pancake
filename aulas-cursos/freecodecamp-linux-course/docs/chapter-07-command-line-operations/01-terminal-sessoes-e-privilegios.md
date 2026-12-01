# 01. Terminal, Sessões, Ajuda e Privilégios

## Anatomia de um Comando
A sintaxe padrão no terminal (CLI) segue o padrão:
```bash
~$ [command] [-options] [arguments]
```
* **Opções (flags):** Podem usar hífen simples (`-p`) ou hífen duplo (`--print`).
* **Histórico de comandos:** Use as setas `↑` e `↓` do teclado para navegar entre comandos digitados anteriormente.
* **Exemplo prático:**
```bash
~$ ls -a /home/user
```

## Consultando Documentação Rápida (`man` e `--help`)
* `man <comando>`: Exibe o manual completo do comando, suas flags e exemplos de uso.
* `<comando> --help`: Exibe um resumo rápido das opções mais usadas.
```bash
man ls
ls --help
```

## Privilégios Administrativos (`su` vs. `sudo`)
* `su` (*Switch User*): Troca para outro usuário (por padrão `root`), exigindo a senha do usuário de destino.
* `sudo` (*Superuser Do*): Executa apenas um comando com privilégios de administrador, exigindo a senha do próprio usuário (desde que ele esteja autorizado no arquivo `sudoers`).

### Exemplo prático: acesso restrito ao `/root` e erro de `sudoers`
```bash
# Sem sudo (acesso negado)
~$ ls -la /root
ls: não foi possível abrir o diretório '/root': Permissão negada

# Com sudo (acesso permitido)
~$ sudo ls -la /root
total 56
drwx------ 10 root root 4096 out 29 15:01 .
drwxr-xr-x 20 root root 4096 nov 21 11:10 ..
-rw-------  1 root root 1649 out 29 14:55 .bash_history
-rw-r--r--  1 root root  607 jul 17 14:05 .bashrc
drwx------  2 root root 4096 out  1 05:30 .ssh
drwxr-xr-x  2 root root 4096 out 29 15:01 .zenmap

# Trocando para um usuário comum sem permissão no sudoers
# su rique
rique@kali:/root$ sudo passwd root
[sudo] password for rique:
rique is not in the sudoers file.
```

### Configurando `sudo` manualmente para um usuário
```bash
# 1. Entrar como root
su

# 2. Criar arquivo de configuração em /etc/sudoers.d/
root# echo "student ALL=(ALL) ALL" > /etc/sudoers.d/student

# 3. Ajustar permissões de leitura restrita (obrigatório)
root# chmod 440 /etc/sudoers.d/student
```

## Terminais Virtuais (VTs) e Interface Gráfica
Terminais virtuais são consoles em modo texto puro que utilizam o monitor e o teclado diretamente fora do ambiente gráfico (`Ctrl + Alt + F1` a `F6`).

```bash
# Desligar a interface gráfica (GNOME / systemd ou SysV)
sudo systemctl stop gdm
# ou
sudo telinit 3

# Ligar a interface gráfica novamente
sudo systemctl start gdm
# ou
sudo telinit 5
```

## Acesso Remoto, Desligamento e Reinicialização
```bash
# Login remoto via SSH
ssh user@distribuition

# Desligar o sistema (permite agendar horário, ex: shutdown -h 22:00)
sudo shutdown -h now

# Reiniciar o sistema
sudo shutdown -r now
```

## Personalizando o Prompt (`$PS1`)
A variável de ambiente `PS1` define o texto exibido antes do cursor no terminal:
```bash
$ echo $PS1
\$

# Exibir usuário@hostname seguido de $
$ PS1="\u@\h \$ "
student@c8 $
```
