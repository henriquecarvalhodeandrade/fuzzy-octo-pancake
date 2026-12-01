# 03. Manipulação de Arquivos e Links

## Leitura e Inspeção de Arquivos
```bash
wc ready-for.sh         # Conta linhas, palavras e bytes do arquivo
cat ready-for.sh        # Exibe todo o conteúdo do arquivo (ou concatena arquivos)
cat -n ready-for.sh     # Exibe o conteúdo com numeração de linhas
tac ready-for.sh        # Exibe o conteúdo invertido (de baixo para cima)
less ready-for.sh       # Abre o arquivo paginado (use 'q' para sair)
less -N ready-for.sh    # Abre paginado com numeração de linhas
head ready-for.sh       # Mostra as primeiras 10 linhas
head -20 ready-for.sh   # Mostra as primeiras 20 linhas
tail ready-for.sh       # Mostra as últimas 10 linhas
tail -20 ready-for.sh   # Mostra as últimas 20 linhas
```

## Criação, Cópia, Movimentação e Remoção
```bash
# Criar arquivos vazios ou atualizar data/hora de modificação
touch arquivo_exemplo.txt

# Criar e remover diretórios vazios
mkdir Fotos_da_familia
rmdir Fotos_da_familia/

# Copiar arquivos (equivalente a Ctrl+C / Ctrl+V)
cp arquivo_exemplo.txt Downloads/

# Mover ou renomear arquivos e diretórios (equivalente a Ctrl+X / Ctrl+V)
mv arquivo_exemplo.txt Downloads/
mv nome_antigo.txt nome_novo.txt

# Remover arquivos e diretórios
rm Downloads/arquivo_exemplo.txt    # Remove arquivo
rm -i arquivo.txt                   # Pede confirmação antes de remover
rm -f arquivo.txt                   # Remove forçadamente sem avisos
rm -rf diretorio_nao_vazio/         # Remove diretório e todo seu conteúdo recursivamente
```

## Links Físicos (Hard Links) vs. Simbólicos (Soft Links)

| Tipo | Comando | Comportamento |
| :--- | :--- | :--- |
| **Hard Link** | `ln file1 file2` | Aponta para o **mesmo inode** em disco. Se `file1` for apagado, `file2` mantém os dados. |
| **Soft (Symbolic) Link** | `ln -s file1 file3` | Funciona como um atalho (possui **inode próprio**). Se `file1` for apagado, o link quebra. |

```bash
# Exemplo prático
touch file1
ln file1 file2          # Cria hard link
ln -s file1 file3       # Cria symbolic link
ls -li file?            # Lista mostrando o número do inode na primeira coluna
```
