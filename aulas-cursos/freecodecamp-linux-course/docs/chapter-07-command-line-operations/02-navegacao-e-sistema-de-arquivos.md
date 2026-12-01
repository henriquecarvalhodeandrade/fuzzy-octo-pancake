# 02. Navegação e Sistema de Arquivos

## Regras Essenciais do Terminal Linux
* **Case-sensitive:** O Linux diferencia letras maiúsculas de minúsculas (`Home` é diferente de `home`).
* **Autocompletar (`Tab`):** Pressione `Tab` uma vez para completar nomes únicos, ou **duas vezes** para listar todas as opções correspondentes:
```bash
@kali:/home/henrique$ cd D # (pressione Tab 2x)
Desktop/    Documents/  Downloads/
```

## Localizando Executáveis no Sistema
Programas e binários ficam geralmente em `/bin`, `/usr/bin`, `/sbin`, `/usr/sbin`, `/opt`, `/usr/local/bin` ou `~/bin`.
```bash
which diff
# /usr/bin/diff

which firefox
# /usr/bin/firefox

whereis firefox
# firefox: /usr/bin/firefox /usr/lib/firefox /etc/firefox /usr/share/man/man1/firefox.1.gz
```

## Caminhos Absolutos vs. Relativos
* **Caminho absoluto:** Começa sempre na raiz `/` (ex.: `/home/fred/.bashrc`). Múltiplas barras seguidas (`/////usr`) são interpretadas como uma única barra (`/usr`).
* **Caminho relativo:** Parte do diretório atual usando atalhos:
  * `.` → Diretório atual
  * `..` → Diretório pai (um nível acima)
  * `~` → Diretório home do usuário (`$HOME`)

```bash
# Exemplo com caminho absoluto
gedit /home/fred/.bashrc

# Exemplo com caminho relativo
ls ../sue/Music
```

## Comandos de Navegação e Histórico de Diretórios
```bash
echo $HOME          # Exibe o caminho da pasta pessoal (/home/henrique)
pwd                 # Print Working Directory: mostra o diretório atual
cd ~                # Vai para o diretório home do usuário
cd /tmp             # Vai para /tmp
cd ..               # Sobe um nível na hierarquia
cd -                # Retorna ao último diretório visitado

# Pilha de diretórios (navegação entre múltiplos caminhos)
pushd /tmp          # Salva o diretório atual na pilha e entra em /tmp
dirs                # Mostra os diretórios na pilha
popd                # Volta ao diretório anterior da pilha
```

## Listagem e Exploração em Árvore (`ls` e `tree`)
```bash
ls                  # Lista arquivos e pastas do diretório atual
ls /etc/            # Lista o conteúdo de outro diretório sem sair do atual
ls -a               # Mostra arquivos ocultos (iniciados com ".")
ls -la              # Lista detalhada (permissões, dono, tamanho) incluindo ocultos

# Visualização em árvore (pode exigir instalação: sudo apt install tree)
tree                # Exibe arquivos e diretórios em árvore
tree -d             # Exibe apenas diretórios
```

### Exemplo prático (Debian / Kali)
```bash
root@debian:/home/henrique# cd /usr/local/lib
root@debian:/usr/local/lib# cd /usr
root@debian:/usr# cd local/lib
root@debian:/usr/local/lib# cd /
root@debian:/# ls
bin   initrd.img      media  run   tmp
boot  initrd.img.old  mnt    sbin  usr
dev   lib             opt    snap  var
etc   lib64           proc   srv   vmlinuz
home  lost+found      root   sys   vmlinuz.old

# Entrando em diretórios ocultos
@kali:/home/henrique$ cd .cache/
@kali:/home/henrique/.cache$ ls -la
```
