# 04. Usuários, Grupos e Permissões

## Gerenciamento de Usuários e Senhas
No Linux, existem dois comandos principais para criar usuários via terminal:
* `useradd`: Utilitário de baixo nível (não cria diretório `/home` nem define senha automaticamente sem flags).
* `adduser`: Script interativo de alto nível (presente no Debian/Ubuntu/Kali) que já cria o `/home`, solicita senha e preenche dados do perfil.

```bash
# Criando usuário com useradd (baixo nível)
sudo useradd -m -c "Alice" -s /bin/bash -e 2027-12-31 alice

# Criando usuário de forma interativa com adduser
sudo adduser rique

# Alterando senha de usuário
passwd              # Altera a senha do usuário atual
sudo passwd rique   # Altera a senha de outro usuário (exige root/sudo)
```

### Arquivos de Contas e Senhas (`/etc/passwd` vs. `/etc/shadow`)
* `/etc/passwd`: Armazena informações públicas dos usuários (nome, UID, GID, diretório home e shell padrão).
* `/etc/shadow`: Armazena os hashes criptografados das senhas (leitura restrita ao `root`).

```bash
# Verificando registro no /etc/passwd
cat /etc/passwd | grep rique
# rique:x:1001:1001:Rique,,,:/home/rique:/bin/bash

# Visualizando /etc/shadow (requer sudo)
sudo cat /etc/shadow | grep rique
# rique:<hash-criptografado>:20682:0:99999:7:::
```

## Entendendo Permissões (`ls -la`)
Ao executar `ls -la`, a primeira coluna exibe o tipo do item e suas permissões:
```text
-rw-rw-r--  1 henrique henrique  6 Aug 17 20:31 hello.txt
drwxrwxrwt 16 root     root    420 Aug 17 20:26 /tmp
```
1. **Primeiro caractere (Tipo):**
   * `-` → Arquivo comum
   * `d` → Diretório
   * `l` → Link simbólico
2. **Três grupos de 3 caracteres (`rwx`):**
   * **1º grupo:** Permissões do **Dono** (User)
   * **2º grupo:** Permissões do **Grupo** (Group)
   * **3º grupo:** Permissões de **Outros usuários** (Others)
   * Significado: `r` = leitura (*read* = 4), `w` = escrita (*write* = 2), `x` = execução (*execute* = 1).

## Alterando Permissões (`chmod`)
```bash
# Modo octal (7 = rwx = 4+2+1)
chmod 777 hello.txt
ls -la hello.txt
# -rwxrwxrwx 1 henrique henrique 6 Aug 17 20:31 hello.txt

# Modo simbólico (adicionando permissão de execução)
chmod +x script.sh
chmod +rwx hello.txt
```
