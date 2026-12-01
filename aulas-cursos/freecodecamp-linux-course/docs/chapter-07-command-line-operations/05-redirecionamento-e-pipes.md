# 05. Redirecionamento e Pipes

## Fluxos Padrão (Standard Streams)
Todo comando executado no shell trabalha com três descritores de arquivo:
* **stdin (`0`):** Entrada padrão (teclado).
* **stdout (`1`):** Saída padrão (tela do terminal).
* **stderr (`2`):** Saída de erro padrão (tela do terminal).

## Operadores de Redirecionamento
```bash
# Redirecionar entrada padrão (stdin) a partir de um arquivo
do_something < input-file

# Redirecionar saída padrão (stdout) — cria ou sobrescreve o arquivo
echo "hello" > hello.txt
do_something > output-file

# Anexar saída ao final de um arquivo existente sem apagar o anterior
echo "nova linha" >> hello.txt

# Redirecionar apenas mensagens de erro (stderr)
do_something 2> error-file

# Redirecionar stdout e stderr para o mesmo arquivo
do_something > all-output.txt 2>&1
```

## Pipes (`|`)
O operador pipe (`|`) conecta a saída (`stdout`) de um comando diretamente na entrada (`stdin`) do próximo comando, permitindo encadear várias operações em paralelo:
```bash
command1 | command2 | command3

# Exemplo: buscar arquivos com "zip" e filtrar apenas os que contêm "bin"
locate zip | grep bin
```
