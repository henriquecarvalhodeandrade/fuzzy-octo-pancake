# 01. Ajuda Interna e Man Pages

O Linux oferece múltiplas fontes de documentação integradas diretamente no sistema, eliminando a necessidade de acesso constante à internet para consultar sintaxe, opções e arquivos de configuração.

## Fontes de Documentação no Linux
1. **`--help` e `-h`:** Resumo rápido embutido no próprio binário.
2. **`man` (Manual Pages):** Documentação técnica padrão do Unix/Linux.
3. **`info` (GNU Info Pages):** Documentação hipertextual detalhada (comum em utilitários GNU).
4. **`/usr/share/doc`:** Arquivos README, exemplos de configuração e changelogs dos pacotes instalados.
5. **Documentação Online:** Wikis oficiais (Arch Wiki, Debian Wiki), manuais das distribuições e The Linux Documentation Project (TLDP).

## Ajuda Rápida (`--help` / `-h`) e `help` (Built-ins)
* Para programas externos, `--help` (ou `-h`) imprime a sintaxe básica e as flags principais:
```bash
ls --help
grep --help
```
* Para comandos internos do próprio shell (*shell built-ins*, como `cd`, `echo`, `alias`, `export`), o `--help` pode não funcionar; nesses casos, utiliza-se o comando `help`:
```bash
type cd        # Confirma que "cd" é um shell builtin
help cd        # Exibe a ajuda interna do comando cd
```

## Páginas de Manual (`man`)
O comando `man` exibe manuais formatados utilizando um paginador (geralmente `less`).

### Navegação dentro do `man`
* `Espaço` ou `Page Down`: Avança uma página.
* `b` ou `Page Up`: Volta uma página.
* `/termo`: Pesquisa pelo termo para frente (`n` para próxima ocorrência, `N` para anterior).
* `?termo`: Pesquisa pelo termo para trás.
* `q`: Sai do manual.

### Seções das Man Pages (1 a 9)
Os manuais são divididos em **9 seções numeradas**. Um mesmo nome pode existir em mais de uma seção (por exemplo, `passwd` é tanto um comando quanto um arquivo de configuração):

| Seção | Conteúdo | Exemplo |
| :---: | :--- | :--- |
| **1** | Comandos de usuário executáveis no shell | `man 1 passwd` |
| **2** | Chamadas de sistema (*System Calls* do kernel) | `man 2 open` |
| **3** | Funções de bibliotecas (linguagem C / `glibc`) | `man 3 printf` |
| **4** | Arquivos especiais e dispositivos (`/dev`) | `man 4 null` |
| **5** | Formatos de arquivos e convenções (`/etc`) | `man 5 passwd` |
| **6** | Jogos e protetores de tela | `man 6 intro` |
| **7** | Miscelânea (protocolos, padrões, regex, FHS) | `man 7 regex` |
| **8** | Comandos de administração do sistema (`root`) | `man 8 mount` |
| **9** | Rotinas internas do kernel Linux | `man 9 intro` |

### Pesquisando Man Pages (`whatis`, `apropos` e `man -k`)
```bash
# Exibe uma descrição de uma linha sobre o comando
whatis ls
whatis passwd

# Busca por palavra-chave nas descrições de todas as man pages
apropos network
man -k "copy files"

# Atualiza o índice de busca das man pages (exige sudo)
sudo mandb
```
