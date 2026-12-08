# Lista de Exercícios — Capítulo 09: Processos (`Processes`)

Pratique todos os comandos de inspeção, controle de *jobs*, ajuste de prioridade (*niceness*), sinais (`kill`) e agendamento (`cron` / `at`) diretamente no seu terminal Linux.

---

## Parte 1 — Questões Conceituais e de Diagnóstico

1. **Estados de Processos:** Qual é a diferença fundamental entre um processo no estado **Stopped** e um processo no estado **Zombie**? Um processo *Zombie* consome ciclos de CPU?
2. **Hierarquia e Identificadores:** Qual processo recebe tradicionalmente o **PID 1** no Linux e qual coluna do comando `ps -f` indica quem criou um determinado processo?
3. **Escala de *Niceness*:** Se o Processo A possui `NI = -10` e o Processo B possui `NI = 15`, qual deles receberá maior prioridade do escalonador do kernel? Um usuário comum (sem `sudo`) pode alterar o `NI` de um processo de `0` para `-5`?
4. **Interpretação de *Load Average*:** Ao executar `uptime`, você observa o seguinte resultado em um servidor com **4 núcleos de CPU**:
   `load average: 4.10, 3.85, 3.50`
   Esse servidor está ocioso, operando próximo da capacidade total ou severamente sobrecarregado? E se fosse um sistema com apenas **1 núcleo de CPU**?
5. **Expressões de `crontab`:** Traduza o agendamento abaixo para linguagem natural:
   ```text
   30 2 * * 1-5 /usr/local/bin/backup.sh
   ```

---

## Parte 2 — Laboratório Prático no Terminal (`Drill 05`)

### Preparação do Ambiente
Crie um diretório de trabalho isolado para testar scripts e saídas de monitoramento:
```bash
mkdir -p ~/lab-linux/drill-05
cd ~/lab-linux/drill-05
```

---

### Exercício 1 — Controle de *Jobs* (*Foreground*, *Background*, `Ctrl+Z`, `fg`, `bg`)
1. Execute um comando `sleep 400` em **primeiro plano** (*foreground*).
2. Sem encerrá-lo, **suspenda** sua execução usando o atalho de teclado adequado.
3. Liste os *jobs* ativos na sessão atual exibindo também seus **PIDs**.
4. Retome a execução desse *job* suspenso em **segundo plano** (*background*).
5. Inicie um segundo comando `sleep 500 &` diretamente em *background*.
6. Traga o *job* `[1]` de volta para o *foreground* e encerre-o com `Ctrl + C`.

---

### Exercício 2 — Inspeção Estática e Árvore de Processos (`ps` e `pstree`)
1. Liste **todos** os processos do sistema usando a sintaxe padrão UNIX (`-ef`) e filtre apenas os processos `sleep` em execução.
2. Execute uma consulta personalizada com `ps axo` exibindo **apenas** as colunas: `pid`, `ppid`, `user`, `ni`, `stat` e `comm`, ordenadas pelo maior uso de CPU (`--sort=-%cpu`) e mostrando somente as 10 primeiras linhas.
3. Visualize a árvore genealógica do seu shell atual exibindo os PIDs com `pstree -p $$`.

---

### Exercício 3 — Prioridade e *Niceness* (`nice` e `renice`)
1. Inicie um processo `sleep 600` em *background* já configurado com **niceness `+12`** usando o comando `nice`.
2. Verifique com `ps -l` ou `ps axo pid,ni,comm` se o valor `NI` realmente ficou em `12`.
3. Use o comando `renice` para alterar a prioridade desse mesmo processo para **`+18`** sem reiniciá-lo.
4. Tente reduzir o *niceness* desse processo para **`-5`** sem `sudo` e observe a mensagem de erro; em seguida, execute com `sudo` (se tiver permissão) ou encerre o processo.

---

### Exercício 4 — Monitoramento Dinâmico (`top`) e Sinais (`kill`)
1. Abra o monitor interativo `top`.
2. Dentro do `top`, pressione a tecla para exibir o consumo individual de cada **núcleo de CPU** e, em seguida, ordene a lista pelo consumo de **memória**. Saia do `top`.
3. Crie um pequeno script simulando um serviço travado:
   ```bash
   cat << 'EOF' > worker.sh
   #!/bin/bash
   while true; do
     sleep 5
   done
   EOF
   chmod +x worker.sh
   ./worker.sh &
   ```
4. Descubra o PID do `worker.sh` (`pgrep -f worker.sh` ou `ps aux | grep worker.sh`) e envie primeiro um sinal gracioso (`SIGTERM` / `-15`). Caso algum filho `sleep` permaneça ativo, encerre-o com `pkill -f sleep`.

---

### Exercício 5 — Agendamento com `at` e `crontab`
1. Escreva a linha de configuração do `crontab` (sem precisar salvar no sistema, apenas valide a sintaxe) que execute o script `~/lab-linux/drill-05/worker.sh` **a cada 15 minutos, todos os dias**.
2. Agende com o comando `at` (se instalado no seu sistema) a criação de um arquivo `~/lab-linux/drill-05/agendado.txt` contendo a data atual (`date > ~/lab-linux/drill-05/agendado.txt`) para daqui a **2 minutos** (`at now + 2 minutes`), confira a fila com `atq` e remova o agendamento com `atrm`.

---

## Parte 3 — Gabarito e Comandos Esperados

<details>
<summary><strong>Clique para expandir as respostas</strong></summary>

### Respostas Conceituais (Parte 1)
1. **Stopped vs. Zombie:** Um processo *Stopped* teve sua execução pausada temporariamente (ex.: via `Ctrl + Z` ou `SIGSTOP`) e pode ser retomado com `bg` ou `fg`. Um processo *Zombie* já terminou sua execução, mas permanece na tabela de processos aguardando que o processo pai leia seu código de saída (*exit status*). Processos *Zombie* **não** consomem CPU nem memória relevante, apenas ocupam uma entrada de PID na tabela do kernel.
2. **PID 1 e PPID:** O processo inicial do sistema (`systemd` ou `init`) recebe o **PID 1**. A coluna **`PPID`** (*Parent Process ID*) indica o PID do processo pai.
3. **Niceness:** O **Processo A (`NI = -10`)** recebe maior prioridade, pois na escala de `-20` a `+19`, quanto menor o número, maior a prioridade. Um usuário comum **não** pode reduzir o `NI` abaixo de `0` (aumentar prioridade); apenas `root` (ou via `sudo`) tem permissão para atribuir valores negativos de *niceness*.
4. **Load Average:** Em um sistema com **4 CPUs**, um *load average* de `4.10, 3.85, 3.50` indica que a máquina está operando **próxima de 100% de sua capacidade** (com leve fila de espera na última janela de 1 minuto). Se fosse um sistema de **1 CPU**, indicaria **sobrecarga severa** (mais de 4 processos disputando um único núcleo).
5. **Crontab:** Executa `/usr/local/bin/backup.sh` às **02:30 da manhã**, de **segunda a sexta-feira** (`1-5`), em todos os dias do mês e todos os meses.

---

### Comandos do Laboratório (Parte 2)

**Exercício 1:**
```bash
sleep 400
# Pressione Ctrl + Z
jobs -l
bg %1
sleep 500 &
jobs -l
fg %1
# Pressione Ctrl + C
```

**Exercício 2:**
```bash
ps -ef | grep sleep
ps axo pid,ppid,user,ni,stat,comm --sort=-%cpu | head -n 11
pstree -p $$
```

**Exercício 3:**
```bash
nice -n 12 sleep 600 &
ps axo pid,ni,comm | grep sleep
renice +18 -p $(pgrep -n sleep)
renice -5 -p $(pgrep -n sleep)        # Falha: Permission denied
sudo renice -5 -p $(pgrep -n sleep)   # Sucesso com root
```

**Exercício 4:**
```bash
# No top: pressione '1' (núcleos individuais), 'M' (ordenar por memória), 'q' (sair)
pgrep -af worker.sh
kill -15 $(pgrep -f worker.sh)
pkill -f sleep
```

**Exercício 5:**
```bash
# Linha para o crontab (a cada 15 minutos, todos os dias):
*/15 * * * * /home/$USER/lab-linux/drill-05/worker.sh

# Agendamento único com at:
echo "date > ~/lab-linux/drill-05/agendado.txt" | at now + 2 minutes
atq
atrm 1   # Substitua '1' pelo número exibido no atq
```

### Limpeza Final
```bash
rm -rf ~/lab-linux/drill-05
```

</details>