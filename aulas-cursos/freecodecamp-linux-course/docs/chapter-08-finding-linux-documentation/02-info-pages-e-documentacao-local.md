# 02. GNU Info Pages e Documentação Local (`/usr/share/doc`)

## GNU Info Pages (`info`)
Desenvolvido pelo Projeto GNU, o sistema **`info`** oferece manuais mais extensos e estruturados em formato de árvore (com nós e hiperlinks internos), sendo frequentemente mais completos que as *man pages* para ferramentas GNU (como `coreutils`, `bash`, `gcc` e `tar`).

```bash
info ls
info coreutils
info tar
```

### Atalhos Principais no `info`
* `Enter`: Segue um link destacado (geralmente indicado por `*`).
* `n` (*Next*): Vai para o próximo nó no mesmo nível.
* `p` (*Previous*): Volta para o nó anterior.
* `u` (*Up*): Sobe um nível na hierarquia do manual.
* `l` (*Last*): Retorna à última página visualizada.
* `q`: Sai do leitor `info`.

> **Nota:** No Debian e no Kali Linux, o pacote `info` pode não vir instalado por padrão em instalações mínimas (`sudo apt install info`). Caso não esteja disponível, `pinfo` é uma alternativa amigável com navegação por setas.

## Documentação Local dos Pacotes (`/usr/share/doc`)
Quase todo pacote instalado no sistema cria um subdiretório em `/usr/share/doc/<nome-do-pacote>/` contendo:
* `README` / `README.Debian`: Notas específicas da distribuição e instruções iniciais.
* `changelog.gz` / `NEWS.gz`: Histórico de alterações e novidades de versão.
* `copyright`: Informações de licença do software.
* `examples/`: Arquivos de exemplo prontos para copiar e adaptar.

```bash
# Listando documentações disponíveis no sistema
ls /usr/share/doc

# Inspecionando a documentação e exemplos do OpenSSH Server
ls -la /usr/share/doc/openssh-server/

# Lendo arquivos compactados (.gz) diretamente sem descompactar
zcat /usr/share/doc/bash/changelog.Debian.gz | head -20
zless /usr/share/doc/apt/NEWS.Debian.gz
```

## Resumo do Capítulo
* Use `--help` ou `help` (para *built-ins*) quando precisar lembrar rapidamente uma flag.
* Use `man <seção> <nome>` para consultar sintaxe formal, códigos de saída e formatos de arquivos em `/etc` (seção 5).
* Use `apropos <palavra-chave>` ou `man -k` quando souber o que deseja fazer, mas não lembrar o nome do comando.
* Explore `/usr/share/doc/` para encontrar arquivos de configuração de exemplo e notas específicas do Debian/Kali.
