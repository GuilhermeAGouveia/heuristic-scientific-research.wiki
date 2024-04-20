Nosso repositório implementa 5 algoritmos diferentes (ACO, DE, CLONAL, GA, PSO), esses algoritmos são combinados em algoritmos multi-populacionais, onde cada população pode executar um algoritmo diferente. Além disso, temos dois algoritmos de multi-populações (DIR, PROP) que combinam o (ACO, DE, CLONAL, GA, PSO), onde cada um tem uma população


### `-A`
> DIR | PROP

Conjunto de algoritmos que irão compor o conjunto de ilhas.

##### Exemplo: 

-A 1,2,3,4,2:

Cada valor representa a quantidade de ilhas para cada algoritmo

##### Ordem:
* 0 - PSO
* 1 - DE
* 2 - ACO
* 3 - CLONALG
* 4 - GA

Exemplo de execução: 

```md
./evol -A 1,2,3,4,2 -K 2 -k 3
```


***

Determinar o número de cada algoritmo - escolhaDireta (A):
> Cada valor representa a quantidade de um algoritmo.

Determinar o número de cada algoritmo - escolhaProporcional (N):
> Coloca-se primeiro a proporção de cada algoritmo e depois o número de ilhas.

Identificador das Funções (f):
> Existem 15 funções que são escolhidas/definidas por esse parâmetro.

Tempo Limite (t):
> Tempo de execução do algoritmo. Definimos quanto tempo queremos que o algoritmo fique executando.

Tamanho da Ilha (i):
> Define o número de ilhas (população) nos algoritmos que utilizam 'escolhaDireta' e 'escolhaProporcional'.

Tamanho da população (p):
> Define um tamanho para a população entre (30 e 10000) nos 5 algoritmos.

Dimensão (d): 
> Número de cromossomos de cada indivíduo, ele utiliza esses cromossomos como domínio para gerar o fitness. 

Domínio da função "min" (l):
> Define um número de domínio aleatório da função até o MIN (-100).

Domínio da função "max" (u):
> Define um número de domínio aleatório da função até o MAX (100).

Número de gerações por época (g):
> Define um número de gerações da população tentando melhorar o min ou max (global) da sua solução.

Semente (s):
> Não funciona momento, os algoritmos vão definir uma semente própria.

Número de Épocas (K):
> Indica o intervalo entre migrações.

Número de Migrações (k):
> Quantidade de indivíduos a serem migrados.


* 