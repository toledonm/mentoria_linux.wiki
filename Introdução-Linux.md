Estrutura do Linux/Unix.

O **kernel** do Linux é o núcleo do sistema operacional, responsável por gerenciar hardware e software. Ele é dividido em camadas principais: gerenciamento de processos, gerenciamento de memória, sistemas de arquivos, drivers de dispositivo e rede. Atua como intermediário entre o hardware e os programas do usuário. O **shell** é a interface entre o usuário e o kernel, permitindo a execução de comandos. No Linux, há vários tipos de shell, sendo o **Bash** (Bourne Again Shell) o mais comum. Outros incluem Zsh, Fish, Csh e Ksh, cada um com características distintas. O Bash oferece recursos avançados como autocompletar comandos, histórico e scripts. Ele é amplamente usado para automação de tarefas e administração de sistemas.

![](https://www.veeble.com/kb/wp-content/uploads/2023/11/linux-architecture.png)

# Comandos Basicos.
Os comandos basicos são geralmente encontrados em todas as distribuições independentemente se você estiver utilizando uma distro Centos, Debian ou Unix.

**Gerenciamento de Arquivos e Diretórios**
* ls – Lista arquivos e diretórios
* cd – Navega entre diretórios
* pwd – Exibe o caminho do diretório atual
* mkdir – Cria um diretório
* rmdir – Remove um diretório vazio
* rm -r – Remove diretórios e arquivos recursivamente
* cp – Copia arquivos e diretórios
* mv – Move ou renomeia arquivos e diretórios
* touch – Cria um arquivo vazio
* find – Localiza arquivos e diretórios
* locate – Busca rapidamente por arquivos
* stat – Exibe detalhes sobre um arquivo

**Manipulação de Arquivos**
* cat – Exibe o conteúdo de um arquivo
* tac – Exibe um arquivo de trás para frente
* head – Mostra as primeiras linhas de um arquivo
* tail – Mostra as últimas linhas de um arquivo
* less – Visualiza arquivos paginados
* more – Similar ao less, mas com menos opções
* nano – Editor de texto simples no terminal
* vim – Editor de texto avançado
* diff – Compara diferenças entre arquivos
* grep – Pesquisa por padrões dentro de arquivos

**Permissões e Proprietários**
* chmod – Altera permissões de arquivos
* chown – Muda o dono de um arquivo ou diretório
* chgrp – Modifica o grupo de um arquivo

**Gerenciamento de Processos**
* ps – Lista processos em execução
* top – Exibe processos em tempo real
* htop – Similar ao top, mas mais interativo
* kill – Encerra um processo pelo PID
* pkill – Mata processos pelo nome
* jobs – Exibe processos em segundo plano
* fg – Traz um processo suspenso para primeiro plano
* bg – Continua um processo suspenso em segundo plano

**Gerenciamento de Usuários**
* whoami – Exibe o usuário atual
* who – Mostra usuários conectados
* id – Exibe informações do usuário e grupo
* adduser – Cria um novo usuário
* passwd – Altera a senha de um usuário
* usermod – Modifica atributos de um usuário
* deluser – Remove um usuário

**Sistema e Informações**
* uname -a – Exibe informações do sistema
* df -h – Mostra espaço em disco disponível
* du -sh – Exibe o tamanho de um diretório
* free -h – Mostra a memória RAM disponível
* uptime – Tempo de atividade do sistema
* history – Exibe o histórico de comandos
* echo – Exibe mensagens no terminal
* clear – Limpa a tela do terminal
* shutdown -h now – Desliga o sistema
* reboot – Reinicia o sistema