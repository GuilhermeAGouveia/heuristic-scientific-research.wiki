Nosso repositório implementa 5 algoritmos diferentes (ACO, DE, CLONAL, GA, PSO), esses algoritmos são combinados em algoritmos multi-populacionais, onde cada população pode executar um algoritmo diferente. Além disso, temos dois algoritmos de multi-populações (DIR, PROP) que combinam o (ACO, DE, CLONAL, GA, PSO), onde cada um tem uma população


### `-A`
> DIR | PROP

Conjunto de algoritmos que irão compor o conjunto de ilhas.

##### Exemplo: 

-A 1,2,3,4,2: <Número de ilhas pra cada algoritmo, seguindo a posição da ordem abaixo>

Cada valor representa a quantidade de ilhas para cada algoritmo.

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

### `-N`
> DIR | PROP

Este algoritmo de ilha seleciona os algoritmos que irão compor o conjunto de ilha com base na proporção de cada um, que é passada por parâmetro. Os parâmetros são:

##### Exemplo: 

-N <Número de ilhas 'positivo'>

Conjunto de algoritmos que irão compor o conjunto de ilhas.

##### Ordem:

* -Q - proporção do PSO
* -G - proporção do GA
* -D - proporção do DE
* -O - proporção do ACO
* -L - proporção do CLONALG

O tamanho do conjunto de ilhas é passado por parâmetro com a flag -N.

Exemplo de execução: 

```md
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-f`
> ACO | DE | CLONAL | GA | PSO

Existem 15 funções que são escolhidas/definidas por esse parâmetro.

![image](https://github.com/GuilhermeAGouveia/heuristic-scientific-research/assets/87735654/5ff4aef9-3ba1-4a72-905b-98e67d33f0e3)

##### Exemplo: 

-f <Número da função de teste de (1 a 15)>

Conjunto de funções que podem ser escolhidas para a execução.

Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -f 7
```

***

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