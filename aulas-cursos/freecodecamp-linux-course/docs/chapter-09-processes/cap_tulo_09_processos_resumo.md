# Capítulo 09 — Processos (`Processes`)

**Referência:** *Introduction to Linux – Full Course for Beginners* (freeCodeCamp / Linux Foundation) — [Assistir no YouTube](http://www.youtube.com/watch?v=sWbUDq4S6Y8) `[03:36:53]`

---

## 1. Conceito e Tipos de Processos

Um **processo** é uma instância em execução de uma ou mais tarefas (*threads*) relacionadas no sistema. Ele não se confunde com um programa ou comando armazenado em disco: a execução de um único comando pode iniciar vários processos simultaneamente, que podem ser independentes ou manter relação de hierarquia entre si.

* **Alocação de Recursos:** Processos consomem memória RAM, ciclos de CPU e dispositivos de E/S (discos, placas de rede, impressoras, monitores). O **kernel** gerencia e distribui esses recursos para otimizar o desempenho geral do sistema.
* **Tipos de Processos:**
  * **Interativos:** Iniciados e controlados diretamente por um usuário através de um terminal/shell (ex.: `bash`, editores de texto, comandos manuais).
  * **Não interativos (*Background* / *Daemons*):** Executam desacoplados do terminal, geralmente em segundo plano para prover serviços contínuos ou tarefas em lote.

---

## 2. Escalonador (*Scheduler*) e Estados de Processos

O **escalonador** (*scheduler*) do kernel alterna os processos na CPU, distribuindo fatias de tempo (*time slices*) conforme a prioridade relativa, o tempo necessário e o tempo já consumido por cada tarefa.

| Estado | Descrição |
| :--- | :--- |
| **Running** | O processo está executando instruções ativamente na CPU ou aguardando sua fatia de tempo na fila de execução (*run queue* — cada núcleo/CPU possui sua própria fila). |
| **Sleep** | O processo está suspenso em uma fila de espera (*wait queue*), aguardando algum evento ou recurso externo (como entrada do teclado ou leitura de disco). |
| **Stopped** | A execução foi temporariamente pausada/interrompida (por exemplo, via `Ctrl + Z` ou sinal de parada). |
| **Zombie** | O processo filho já finalizou sua execução, mas seu processo pai ainda não leu seu código de saída. Não consome CPU, mas permanece registrado na tabela de processos. |

---

## 3. Atributos de Processos e Encerramento (`kill`)

### Identificadores de Processo e Usuário
* **PID (*Process ID*):** Número inteiro único atribuído em ordem crescente conforme os processos nascem. O processo inicial (`init` / `systemd`) recebe o **PID 1**.
* **PPID (*Parent Process ID*):** PID do processo pai que deu origem ao processo atual.
* **RUID e EUID:** O *Real User ID* (**RUID**) identifica o usuário que iniciou o processo; o *Effective User ID* (**EUID**) define os privilégios efetivos de acesso do processo (podem diferir em executáveis com *setuid* ou via `sudo`).
* **RGID e EGID:** O *Real Group ID* (**RGID**) e o *Effective Group ID* (**EGID**) desempenham o mesmo papel de identificação de origem e permissão efetiva no nível de grupo.

### Encerrando Processos com `kill`
Quando um processo trava ou deixa de responder, utiliza-se o comando `kill` informando o sinal e o PID:

```bash
kill -SIGTERM <PID>   # Encerramento gracioso (sinal 15 - padrão)
kill -SIGKILL <PID>   # Encerramento forçado imediato (sinal 9)
kill -9 <PID>         # Forma numérica equivalente ao SIGKILL
```

> **Permissão:** Usuários comuns só podem encerrar seus próprios processos; finalizar processos pertencentes a outros usuários exige privilégios de `root`.

---

## 4. Prioridade e *Niceness* (`nice` e `renice`)

Como cada núcleo de CPU executa uma tarefa por vez, o Linux utiliza valores de **niceness** para influenciar o escalonamento:

* **Escala de *Niceness*:** Varia de **`-20`** (maior prioridade) até **`+19`** (menor prioridade), sendo **`0`** o valor padrão neutro. Quanto **menor** o valor de *nice*, **maior** a prioridade do processo na CPU.
* **Prioridade *Real-Time*:** Prioridade especial muito elevada destinada a tarefas críticas sensíveis ao tempo (como coleta de dados em tempo real ou controle de hardware), distinta do conceito de *hard real-time*.

### Iniciando e Alterando Prioridades (`nice` e `renice`)
```bash
# Inicia um comando já com niceness ajustado (+10 = menor prioridade)
nice -n 10 <comando>

# Reduz a prioridade de um processo em execução (aumenta o nice para +5)
renice +5 <PID>

# Aumenta a prioridade de um processo em execução (reduz o nice para -5 — exige root/sudo)
sudo renice -5 <PID>
```

* Processos filhos herdam o valor de *niceness* do shell ou processo pai em que foram iniciados.
* Também é possível ajustar prioridades graficamente usando o **GNOME System Monitor** (`gnome-system-monitor`).

---

## 5. *Load Average* (Média de Carga)

O **load average** mede a demanda média sobre o sistema nos últimos **1 minuto**, **5 minutos** e **15 minutos**, contabilizando processos em execução na CPU, prontos para executar (*runnable*) ou em espera de recursos/E/S (*sleeping*). Pode ser consultado com `uptime`, `w` ou `top`.

* **Sistema com 1 CPU:**
  * `0.45`: CPU utilizada em média 45% do tempo (há capacidade livre).
  * `1.00`: CPU 100% utilizada, sem fila de espera excessiva.
  * `> 1.00`: Sistema sobrecarregado (há mais processos disputando CPU do que núcleos disponíveis).
* **Sistemas Multi-CPU / Multi-Core:** Divide-se o valor exibido pelo número total de núcleos. Em uma máquina com **4 CPUs**, um *load average* de `4.00` equivale a 100% de utilização.
* **Análise de Tendência:** Picos isolados na média de 1 minuto são normais durante rajadas de atividade (como no boot); valores altos persistentes nas médias de 5 e 15 minutos indicam gargalo.

---

## 6. Controle de *Jobs* (*Foreground* e *Background*)

Por padrão, todo comando executado no terminal roda em **foreground** (primeiro plano), ocupando o shell até ser concluído. Para tarefas demoradas, é possível enviá-las para **background** (segundo plano):

| Comando / Atalho | Ação |
| :--- | :--- |
| `comando &` | Inicia o comando diretamente em *background* (ex.: `sleep 300 &`) |
| `Ctrl + Z` | Suspende (*stopped*) o processo atualmente em *foreground* |
| `Ctrl + C` | Interrompe/encerra o processo atualmente em *foreground* |
| `bg` / `bg %N` | Retoma a execução de um *job* suspenso em *background* |
| `fg` / `fg %N` | Traz um *job* em *background* para o *foreground* |
| `jobs` / `jobs -l` | Lista os *jobs* vinculados ao terminal atual (`-l` inclui o PID) |

> *Jobs* iniciados em *background* permanecem associados à sessão do terminal em que foram criados.

---

## 7. Monitoramento de Processos (`ps`, `pstree` e `top`)

### Inspeção Estática com `ps` e `pstree`
O comando `ps` (*Process Status*) captura um retrato instantâneo dos processos em execução:

```bash
ps                       # Lista processos associados ao shell atual
ps -u <usuario>          # Lista processos de um usuário específico
ps -f                    # Formato completo, exibindo a coluna PPID
ps -l                    # Formato longo, exibindo prioridade (PRI) e niceness (NI)
ps -ef                   # Todos os processos do sistema (threads do kernel entre [ ])
ps -eLf                  # Exibe uma linha para cada thread individual
ps aux                   # Sintaxe estilo BSD: todos os processos com %CPU e %MEM
ps axo pid,user,ni,comm  # Personaliza exatamente quais colunas exibir
pstree                   # Exibe a hierarquia de processos em árvore (threads entre { })
```

### Monitoramento Dinâmico com `top`
O `top` fornece atualizações contínuas em tempo real sobre o desempenho do sistema e o consumo por processo (alternativas incluem `htop`, `atop` e o *System Monitor* gráfico):

* **Cabeçalho (5 primeiras linhas):**
  1. **Resumo do Sistema:** Uptime, número de usuários logados e *load average* (1, 5 e 15 min).
  2. **Tasks:** Total de processos divididos em *running*, *sleeping*, *stopped* e *zombie*.
  3. **CPU (`%Cpu(s)`):** Distribuição do tempo de processador entre `us` (usuário), `sy` (sistema/kernel), `ni` (processos com *nice*), `id` (ocioso), `wa` (espera de E/S), `hi`/`si` (interrupções de hardware/software) e `st` (*steal time* em VMs).
  4. **Memória Física (`MiB Mem`):** Total, livre, em uso e *buff/cache*.
  5. **Memória Swap (`MiB Swap`):** Total, livre e usada em disco (uso intenso de swap degrada a performance).
* **Colunas da Tabela:** `PID`, `USER`, `PR`, `NI`, `VIRT`, `RES`, `SHR`, `S` (estado), `%CPU`, `%MEM`, `TIME+` e `COMMAND` (ordenada por `%CPU` por padrão).
* **Teclas Interativas Úteis no `top`:**
  * `1`: Alterna entre a visão consolidada e o uso individual de cada núcleo de CPU.
  * `M` / `P`: Ordena os processos por uso de memória (`%MEM`) ou CPU (`%CPU`).
  * `h`: Exibe a tela de ajuda com todos os comandos interativos.
  * `q`: Encerra o `top`.

---

## 8. Agendamento e Pausa (`at`, `cron` e `sleep`)

### Execução Única Agendada (`at`)
O utilitário `at` agenda a execução única de comandos não interativos para um horário ou data futura específica:

```bash
at 23:30
# Digite os comandos desejados e pressione Ctrl + D para finalizar
atq          # Lista os agendamentos pendentes na fila
atrm <job>   # Remove um agendamento pelo número
```

### Agendamento Recorrente (`cron` e `crontab`)
O daemon `cron` executa tarefas periódicas automaticamente com base nas tabelas configuradas no `crontab`:

```bash
crontab -e   # Abre o crontab do usuário atual para edição
crontab -l   # Exibe o crontab atual sem editar
```

Cada linha do `crontab` segue a estrutura de **6 campos**:

```text
*     *     *     *     *     comando_a_executar
│     │     │     │     │
│     │     │     │     └──── Dia da semana (0 - 6, onde 0 = Domingo)
│     │     │     └────────── Mês (1 - 12)
│     │     └──────────────── Dia do mês (1 - 31)
│     └────────────────────── Hora (0 - 23)
└──────────────────────────── Minuto (0 - 59)
```

### Pausando a Execução (`sleep`)
O comando `sleep` suspende a execução de um comando ou script por um intervalo de tempo determinado:

```bash
sleep <numero>[sufixo]
```

* **Sufixos aceitos:** `s` para segundos (padrão quando omitido), `m` para minutos, `h` para horas e `d` para dias (ex.: `sleep 10`, `sleep 5m`, `sleep 2h`).