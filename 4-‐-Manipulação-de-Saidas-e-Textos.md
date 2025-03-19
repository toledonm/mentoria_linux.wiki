# Manipulação de Saidas

No Linux, stdout (saída padrão) exibe a saída normal de comandos, enquanto stderr (saída de erro) mostra mensagens de erro. Ambos podem ser redirecionados para arquivos ou outros comandos.

## Exemplo:
### stdout e stderr

1. Redirecionar a saída padrão (stdout) para um arquivo:

```shell
ls > arquivos.txt`
```
2. Redirecionar a saída de erro (stderr) para um arquivo:

```shell
ls /diretorio_inexistente 2> erro.txt
```

# Comandos Basicos de Manipulaçao de Texto

Os comandos abaixo podem ser utilizados para manipular texto em arquivos ou resultados direcionados da execução de comandos.

### cut
> Extrai colunas ou campos de um texto.
1. Extrair a primeira coluna de um arquivo CSV separado por ,:
```shell
cut -d',' -f1 dados.csv
```
2. Pegar apenas os 5 primeiros caracteres de cada linha:
```shell
cut -c1-5 arquivo.txt
```
### sort
> Ordena linhas de um arquivo/texto.
1. Ordenar um arquivo de nomes em ordem alfabética:
```shell
sort nomes.txt
```
2. Ordenar números em ordem crescente:
```shell
sort -n numeros.txt
```
### tr
> Substitui ou remove caracteres.
1. Substituir letras minúsculas por maiúsculas:
```shell
echo "linux é incrível" | tr 'a-z' 'A-Z'
```
2. Remover espaços extras de um texto:
```shell
echo "exemplo   com   espaços" | tr -s ' '
```
### head
> Mostra as primeiras linhas de um arquivo.
1. Mostrar as primeiras 10 linhas de um arquivo:
```shell
head arquivo.txt
```
2. Exibir apenas as 5 primeiras linhas:
```shell
head -n 5 arquivo.txt
```
### tail
> Exibe as últimas linhas.
1. Exibir as últimas 10 linhas de um log:
```shell
tail log.txt
```
2. Monitorar um arquivo de log em tempo real:
```shell
tail -f log.txt
```
### pipe (|)
> Encaminha a saída de um comando para outro.
1. Listar arquivos e contar quantos existem:
```shell
ls | wc -l
```
2. Filtrar arquivos que contêm "log" no nome:
```shell
ls | grep log
```
### tee
> Redireciona a saída para um arquivo e exibe na tela.
1. Salvar a saída de um comando em um arquivo e exibir na tela:
```shell
ls | tee lista.txt
```
2. Contar palavras de um arquivo e salvar o resultado:
```shell
wc -w texto.txt | tee contagem.txt
```
### wc
> Conta linhas, palavras e caracteres.
1. Contar linhas, palavras e caracteres de um arquivo:
```shell
wc arquivo.txt
```
2. Contar apenas as palavras de um arquivo:
```shell
wc -w arquivo.txt
```
### uniq
> Remove linhas duplicadas consecutivas.
1. Remover linhas duplicadas consecutivas de um arquivo:
```shell
uniq nomes.txt
```
2. Contar quantas vezes cada linha aparece:
```shell
uniq -c nomes.txt
```
### grep
> Filtra linhas que correspondem a um padrão.
1. Buscar linhas que contêm "erro" em um log:
```shell
grep "erro" log.txt
```
2. Procurar arquivos que contêm a palavra "config":
```shell
grep -r "config" /etc/
```
### awk
> Processa e manipula texto baseado em padrões e colunas.
1. Exibir apenas a segunda coluna de um arquivo CSV:
```shell
awk -F',' '{print $2}' dados.csv
```
2. Somar valores da terceira coluna de um arquivo de dados:
```shell
awk '{soma+=$3} END {print soma}' valores.txt
```
> [!IMPORTANT]
> O AWK é considerado uma ferramenta, ela é bem completa e deve ser estudada a parte pois é bem longa a documentação e muito util.