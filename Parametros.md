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

Este algoritmo de ilha seleciona os algoritmos que irão compor o conjunto de ilha com base na proporção de cada um, que é passada por parâmetro.

##### Exemplo: 

-N <Número de ilhas 'positivo'>

Conjunto de algoritmos que irão compor o conjunto de ilhas.

##### Ordem:

Os parâmetros são:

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

### `-Q`
> PROP

Define a proporção do algoritmo PSO (Particle Swarm Optimization) no conjunto de ilhas.

O valor fornecido representa a porcentagem do total de ilhas que serão atribuídas ao algoritmo PSO.

##### Exemplo: 

-Q <num_pso> 

Exemplo de execução:

```md
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-G`
> PROP

Define a proporção do algoritmo GA no conjunto de ilhas.

O valor fornecido representa a porcentagem do total de ilhas que serão atribuídas ao algoritmo GA. 

##### Exemplo: 

-G <num_genetico> 

Exemplo de execução:

```md
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-D` 
> PROP

Define a proporção do algoritmo DE (Differential Evolution) no conjunto de ilhas. 

O valor fornecido representa a porcentagem do total de ilhas que serão atribuídas ao algoritmo DE. 

##### Exemplo: 

-D <num_diferencial> 

Exemplo de execução:

```md 
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-O`
> PROP

Define a proporção do algoritmo ACO no conjunto de ilhas.

O valor fornecido representa a porcentagem do total de ilhas que serão atribuídas ao algoritmo ACO.

##### Exemplo: 

-O <num_aco> 

Exemplo de execução:

```md
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-L`
> PROP

Define a proporção do algoritmo CLONALG no conjunto de ilhas.

O valor fornecido representa a porcentagem do total de ilhas que serão atribuídas ao algoritmo CLONALG.

##### Exemplo: 

-L <num_clonal> 

Exemplo de execução:

```md
./evol -N 10 -Q 30 -G 0 -D 68 -O 0 -L 49 -K 2
```

***

### `-f`
> ACO | DE | CLONAL | GA | PSO

Existem 15 funções que são escolhidas/definidas por esse parâmetro. Conjunto de funções que podem ser escolhidas para a execução:

![image](https://github.com/GuilhermeAGouveia/heuristic-scientific-research/assets/87735654/5ff4aef9-3ba1-4a72-905b-98e67d33f0e3)

##### Exemplo: 

-f <Número da função de teste de (1 a 15)>

Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -f 7
```

***

### `-t`
> ACO | DE | CLONAL | GA | PSO

Tempo limite de execução do algoritmo.

##### Exemplo: 

-t <Tempo máximo de cada execução>

Definimos quanto tempo (s) queremos que o algoritmo fique executando.

Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -t 3600
```

***

### `-i`
> DIR | PROP

Define o número de ilhas (população) nos algoritmos.

##### Exemplo: 

-i <Número de ilhas>

Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -i 500
```

***

### `-p`
> ACO | DE | CLONAL | GA | PSO

Define um tamanho para a população entre (30 e 10000).

##### Exemplo: 

-p <Número de indivíduos dentro de uma população>

Exemplo de execução: 

```md
./evol -p 1000 -g 25 -K 1 -k 5
```

***

### `-d`
> ACO | DE | CLONAL | GA | PSO

Define um tamanho para a dimensão, sendo 10 ou 30.

##### Exemplo: 

-d <Tamanho da dimensão>

A dimensão representa o número de cromossomos de cada indivíduo, ou seja, ele utiliza esses cromossomos como domínio para gerar o fitness. 

Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -d 30
```

***

### `-l`
> ACO | DE | CLONAL | GA | PSO

Limite inferior do domínio da função.

##### Exemplo: 

-l <Tamanho mínimo desejado do domínio da função>

Deve ser usado em conjunto com o "-u" que define o valor máximo de domínio de uma função.
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -l -89 -u 26
```

***

### `-u`
> ACO | DE | CLONAL | GA | PSO

Limite superior do domínio da função.

##### Exemplo: 

-u <Tamanho máximo desejado do domínio da função>

Deve ser usado em conjunto com o "-l" que define o valor mínimo de domínio de uma função.
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -l -100 -u 85
```

***

### `-g`
> ACO | DE | CLONAL | GA | PSO

Define um número de gerações por época da população.

##### Exemplo: 

-g <Número de gerações por época>

Usado para estabelecer limites de gerações em cada época para tentar encontrar um MIN ou MAX (Global) da sua solução.
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -g 25
```

***

### `-m`
> DE | CLONAL | GA

Chance de ocorrer a mutação em cada indivíduo de uma população.

##### Exemplo: 

-m <Porcentagem de ocorrer mutação>

Este valor deve ser definido entre 0 e 100.
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -m 28
```

***

### `-c`
> GA

Chance de ocorrer a cruzamento entre 2 indivíduos.

##### Exemplo: 

-c <Porcentagem de ocorrer o cruzamento>

Essa lógica de cruzamentos depende de cada algoritmo.
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -c 55
```

***

### `-k`
> DIR | PROP

Quantidade de indivíduos a serem migrados.

##### Exemplo: 

-k <Número de indivíduos>
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -k 130
```

***

### `-K`
> DIR | PROP

Indica o intervalo entre migrações.

##### Exemplo: 

-K <Número de intervalos>
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -k 15
```

***

### `-M`
> DIR | PROP

Define a chance de escolher o algoritmo de migração.

##### Exemplo: 

-M <Chance de escolher esse algoritmo>

Isso no algoritmo 'random_random_migrate':

![image](https://github.com/GuilhermeAGouveia/heuristic-scientific-research/assets/87735654/c929890a-f374-40d2-8156-f2e12247c03c)
 
Exemplo de execução: 

```md
./evol -p 100 -g 25 -K 1 -k 5 -M 45
```

***

### `-F`
> DE

Define o valor do parâmetro de escala diferencial (F) usado no algoritmo Differential Evolution.
Ele varia no intervalo [0, 2], induzindo no grau de mutação que os cromossomos originais estarão sujeitos.

##### Exemplo:
-F < Valor de F >

Exemplo de execução:

```md
./evol -s 1 -m 5 -F 0.82787
```
***



Semente (s):
> Não funciona momento, os algoritmos vão definir uma semente própria.


### `-v`
> PSO

Controla a constante de aceleração cognitiva (c1) no algoritmo PSO (Optimização por Enxame de Partículas). Esta constante afeta a influência do melhor local encontrado pela própria partícula durante a busca.

##### Exemplo:
-v <valor da constante de aceleração cognitiva>

Exemplo de execução:

```md
./evol -p 100 -g 25 -K 1 -k 5 -v 0.61845
```

***

### `-z`
> PSO

Este parâmetro é aplicado no algoritmo Particle Swarm Optimization (PSO) para controlar a influência da melhor posição global (gbest) no ajuste da velocidade das partículas.

##### Exemplo:
-z <valor do parâmetro c2>

Exemplo de execução:

```md
./evol -p 100 -g 25 -K 1 -k 5 -z 0.74494
```
***

### `-C`
> CLONALG

Define o número de clones que serão gerados para cada indivíduo na população principal.

##### Exemplo:
-C <Número de clones por indivíduo>

Exemplo de execução:

```md
./evol -p 100 -g 25 -K 1 -k 5 -C 72
```
Isso instruirá o algoritmo Clonalg a gerar 72 clones para cada indivíduo na população principal.
***

### `-e`
> ACO

Taxa de evaporação dos feromônios no algoritmo Ant Colony Optimization (ACO).

Esta taxa determina a rapidez com que os feromônios deixam de influenciar a seleção de caminhos pelas formigas. Um valor baixo indica uma evaporação lenta, enquanto um valor alto indica uma evaporação rápida dos feromônios.


##### Exemplo:
-e <Valor da taxa de evaporação [0,1] >

Exemplo de execução:
```
./evol -p 100 -g 25 -K 1 -k 5 -e 0.3
```

***

### `-n`
> ACO

Este parâmetro é aplicado no algoritmo Ant Colony Optimization (ACO). 

Ele define o número de candidatos gerados para cada formiga durante a construção de uma nova solução. 

##### Exemplo: 
-n <Número de candidatos> 

Exemplo de execução:
```
./evol -p 100 -g 25 -K 1 -k 5 -n 20
```

***

### `-P`   
> ACO

Probabilidade de explorar novas soluções durante a geração de candidatos.

Valor padrão: 0.25, sendo para 0 (nenhuma exploração) e 1 (ignora a trilha de feromônio).

##### Exemplo:
-P <valor de exploração>

Exemplo de execução:
```
./evol -P 0.25
```
***