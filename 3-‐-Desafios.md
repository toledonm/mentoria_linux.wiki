### Desafio 1: Criando um Novo Usuário
Crie um usuário chamado **(seu primeiro nome)** no sistema e defina uma senha para ele.

### Desafio 2: Criando um Grupo e Adicionando Usuários
Crie um grupo chamado **sysops** e adicione o usuário novato a esse grupo.

### Desafio 3: Criando Diretórios com Permissões Específicas
Crie um diretório chamado **/projetos** e configure as permissões para que:
* Somente o dono do diretório possa escrever nele.
* O grupo **sysops** possa **ler** e **executar** arquivos dentro desse diretório.

### Desafio 4: Alternando Sessões
Troque de sessão para o usuário que criou no desafio 3.

### Desafio 5: Alterando Permissões de um Arquivo
Dentro de **/projetos**, crie um arquivo chamado **app.sh** e:
* Torne-o **executável** apenas para o **dono**.
* _Bloqueie_ a **leitura** e a **execução** para outros usuários.

### Desafio 6: Listando e Alterando o Dono de um Arquivo
Crie um arquivo chamado **segredo.txt** dentro de **/projetos**, altere o dono para seu usuario e o grupo para sysops.

### Desafio 7: Monitorando o Espaço em Disco
Liste o espaço disponível no disco e veja o tamanho dos diretórios dentro de **/projetos**.

### Desafio 8: Encontrando Arquivos e Diretórios
Encontre todos os arquivos dentro de **/projetos** que tenham a extensão .sh.

### Desafio 9: Criando e Movendo Arquivos
**Crie** três arquivos dentro de **/projetos**: _log1.txt, log2.txt, log3.txt_.
**Mova** todos para um subdiretório chamado **logs**.

### Desafio 10: Criando um Link Simbólico
Crie um link simbólico para o arquivo app.sh dentro de /home/(seu usuario) com o nome meu_app.

### Desafio 11: Programando uma Tarefa Automática
**Crie** uma tarefa agendada para exibir a mensagem "Backup realizado" a cada minuto no arquivo /var/log/backup.log.


