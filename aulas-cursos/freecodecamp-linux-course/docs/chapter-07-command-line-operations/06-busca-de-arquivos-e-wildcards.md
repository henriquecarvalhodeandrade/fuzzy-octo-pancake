# 06. Busca de Arquivos e Wildcards

## Busca Rápida via Banco de Dados (`locate` e `updatedb`)
* `locate <termo>`: Pesquisa caminhos de arquivos em um índice pré-construído (instantâneo).
* `updatedb`: Atualiza o banco de dados do sistema. Arquivos recém-criados não aparecem no `locate` até que `sudo updatedb` seja executado.

```bash
locate bash
locate LFS3000

# Criando arquivo e atualizando o índice para que o locate o encontre
echo > LFS3000
sudo updatedb
locate LFS3000
```

## Wildcards (Curingas no Shell)
* `*` → Corresponde a qualquer sequência de caracteres (zero ou mais).
* `?` → Corresponde a exatamente **um** único caractere.
* `[set]` → Corresponde a qualquer caractere dentro do conjunto (ex.: `[adf]` ou intervalo `[p-z]`).
* `[!set]` → Corresponde a qualquer caractere **fora** do conjunto.

```bash
ls ba?.out              # Ex: ba1.out, bar.out
ls *.out                # Todos os arquivos terminados em .out
du -sh a*               # Tamanho de itens iniciados com "a"
du -sh a*log*           # Itens iniciados com "a" que contêm "log"
du -sh a[p-z]*          # Itens iniciados com "a" seguidos de letra entre p e z
du *.?.*                # Arquivos com extensão de 1 caractere entre pontos
```

## Busca Recursiva em Tempo Real (`find`)
O `find` percorre diretórios em tempo real filtrando por nome, tipo (`f` = arquivo, `d` = diretório, `l` = link simbólico), tamanho ou tempo:

```bash
# Busca por nome e tipo
sudo find /usr -name gcc
sudo find /usr -type d -name gcc        # Apenas diretórios
sudo find /usr -type f -name gcc        # Apenas arquivos comuns
sudo find . -type d -maxdepth 1         # Limita a profundidade da busca

# Busca por tempo e tamanho
find / -ctime 3                         # Alterados há 3 dias (-cmin, -amin, -mmin para minutos)
find / -size 0                          # Arquivos vazios (0 bytes)
find lin* -size +10M -exec ls -shF {} ';' # Maiores que 10 MB, exibindo tamanho

# Executando ação nos arquivos encontrados (-exec)
find . -name "*.swp" -exec rm {} ';'
```
