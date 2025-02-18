Estrutura do Linux/Unix.

O **kernel** do Linux é o núcleo do sistema operacional, responsável por gerenciar hardware e software. Ele é dividido em camadas principais: gerenciamento de processos, gerenciamento de memória, sistemas de arquivos, drivers de dispositivo e rede. Atua como intermediário entre o hardware e os programas do usuário. O **shell** é a interface entre o usuário e o kernel, permitindo a execução de comandos. No Linux, há vários tipos de shell, sendo o **Bash** (Bourne Again Shell) o mais comum. Outros incluem Zsh, Fish, Csh e Ksh, cada um com características distintas. O Bash oferece recursos avançados como autocompletar comandos, histórico e scripts. Ele é amplamente usado para automação de tarefas e administração de sistemas.

![](https://www.veeble.com/kb/wp-content/uploads/2023/11/linux-architecture.png)

# Estrutuda de diretórios do Sistema Operacional

Quando o sistema operacional é instalado ele automaticamente cria uma estrutura de diretórios onde será gravado seus arquivos de configuração e executáveis que servirão para seu funcionamento.

A estrutura de diretórios do Linux segue o padrão Filesystem Hierarchy Standard (FHS), onde todos os diretórios partem da raiz /. Abaixo está a estrutura básica e a função de cada diretório:

/

├── bin

├── boot

├── dev

├── etc

├── home

├── lib

├── media

├── mnt

├── opt

├── proc

├── root

├── run

├── sbin

├── srv

├── sys

├── tmp

├── usr

└── var


**Descrição de cada diretório:**

/ (Raiz) → Diretório principal do sistema, contendo todos os outros diretórios.

/bin (Binaries) → Armazena binários essenciais do sistema, como ls, cp, mv, rm.

/boot → Contém arquivos necessários para a inicialização do sistema, como o kernel (vmlinuz) e o GRUB.

/dev (Devices) → Guarda arquivos especiais que representam dispositivos do hardware, como discos (/dev/sda), partições, terminais, etc.

/etc (Etcetera) → Diretório de arquivos de configuração do sistema e serviços, como /etc/passwd, /etc/hosts.

/home → Diretório onde ficam os arquivos dos usuários comuns, ex: /home/user.

/lib (Libraries) → Contém bibliotecas essenciais (.so – shared objects) utilizadas pelos binários de /bin e /sbin.

/media → Ponto de montagem para mídias removíveis, como pendrives e CDs (/media/usb).

/mnt → Diretório para montagem manual de dispositivos externos, como discos adicionais.

/opt (Optional) → Usado para instalação de softwares opcionais de terceiros.

/proc → Diretório virtual que contém informações sobre processos e o sistema, como /proc/cpuinfo.

/root → Diretório pessoal do usuário root (superusuário).

/run → Armazena arquivos temporários do sistema e processos, como sockets e PIDs.

/sbin (System Binaries) → Contém comandos administrativos usados pelo root, como fsck, reboot.

/srv (Service) → Diretório para armazenar dados de serviços e servidores, como um servidor web.

/sys → Outro sistema virtual, usado para interagir com o kernel e o hardware.

/tmp (Temporary) → Armazena arquivos temporários, geralmente excluídos após um reboot.

/usr (User System Resources) → Contém programas e bibliotecas adicionais instaladas pelo usuário.

/usr/bin → Binários de programas comuns (não essenciais).

/usr/sbin → Binários administrativos (não essenciais).

/usr/lib → Bibliotecas para programas de /usr/bin e /usr/sbin.

/usr/share → Arquivos compartilhados, como ícones, manuais, fontes.

/var (Variable Data) → Armazena arquivos variáveis, como logs, cache, filas de impressão e e-mails.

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