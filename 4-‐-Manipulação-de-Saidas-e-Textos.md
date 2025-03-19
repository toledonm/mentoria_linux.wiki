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

cut
> Extrai colunas ou campos de um texto.
1. Extrair a primeira coluna de um arquivo CSV separado por ,:
```shell
cut -d',' -f1 dados.csv
```
2. Pegar apenas os 5 primeiros caracteres de cada linha:
```shell
cut -c1-5 arquivo.txt
```
sort
> Ordena linhas de um arquivo/texto.
1. Ordenar um arquivo de nomes em ordem alfabética:
```shell
sort nomes.txt
```
2. Ordenar números em ordem crescente:
```bash
sort -n numeros.txt
```
tr
> Substitui ou remove caracteres.
1. Substituir letras minúsculas por maiúsculas:
echo "linux é incrível" | tr 'a-z' 'A-Z'
2. Remover espaços extras de um texto:
echo "exemplo   com   espaços" | tr -s ' '
head
> Mostra as primeiras linhas de um arquivo.

tail
> Exibe as últimas linhas.

pipe (|)
> Encaminha a saída de um comando para outro.

tee
> Redireciona a saída para um arquivo e exibe na tela.

wc
> Conta linhas, palavras e caracteres.

uniq
> Remove linhas duplicadas consecutivas.

grep
> Filtra linhas que correspondem a um padrão.

awk
> Processa e manipula texto baseado em padrões e colunas.

> [!IMPORTANT]
> O AWK é considerado uma ferramenta, ela é bem completa e deve ser estudada a parte pois é bem longa a documentação e muito util.