# 01. Filosofia Unix/Linux e Licenciamento

## Princípios da Filosofia Unix/Linux
Herdada do design original do Unix (Douglas McIlroy), a filosofia do Linux baseia-se em diretrizes claras:
1. **Faça uma coisa e faça bem feito:** Programas pequenos e especializados são mais fáceis de manter e depurar do que softwares monolíticos.
2. **Composição via texto e pipes:** A saída de um programa deve servir como entrada para outro (`|`), utilizando texto simples como interface universal.
3. **Tudo é um arquivo (Everything is a file):** Documentos, diretórios, dispositivos de hardware (`/dev/sda`), processos (`/proc`) e sockets de rede são representados e manipulados como fluxos de bytes no sistema de arquivos.
4. **Configuração em texto plano:** Arquivos de configuração em `/etc` são legíveis e editáveis diretamente por humanos e scripts.
5. **Multiusuário e multitarefa real:** Separação estrita de privilégios entre usuários comuns e o superusuário (`root`).

## Software Livre e Licenciamento Open Source
* **GPL (GNU General Public License):** Licença *copyleft* usada pelo kernel Linux (GPLv2) e pelas ferramentas GNU. Garante as quatro liberdades essenciais (usar, estudar, modificar e redistribuir) e exige que obras derivadas distribuídas mantenham a mesma licença livre.
* **Licenças Permissivas (MIT, BSD, Apache 2.0):** Permitem reutilização e modificação inclusive em projetos proprietários, exigindo apenas a preservação dos avisos de direitos autorais (*copyright*).
