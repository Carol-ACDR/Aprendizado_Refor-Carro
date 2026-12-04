# Planejamento no Taxi com Value Iteration e Policy Iteration

Projeto do Grupo 7 para o Desafio da Semana 1 da unidade de Aprendizado por Reforço da Residência em Inteligência Artificial.

O agente precisa buscar um passageiro em uma grade de 5 × 5 e levá-lo ao destino correto. O notebook compara dois algoritmos que usam as transições conhecidas do ambiente para planejar as ações do táxi.

## Como funciona

1. O notebook usa o ambiente Taxi determinístico do Gymnasium, com 500 estados codificados e seis ações. Ele seleciona o `Taxi-v4` quando disponível e usa o `Taxi-v3` em versões anteriores. [Documentação do ambiente Taxi](https://gymnasium.farama.org/environments/toy_text/taxi/)
2. As transições de `env.P` são convertidas em matrizes NumPy. Value Iteration (VI) atualiza os valores dos estados pela equação de Bellman e extrai uma política gulosa. Policy Iteration (PI) alterna entre avaliar e melhorar a política até que ela se estabilize.
3. Os dois métodos são avaliados em 100 episódios com as mesmas sementes de inicialização e limite de 200 passos. A avaliação mede retorno médio sem desconto, passos médios e taxa de sucesso.
4. O notebook compara quatro valores de `gamma` com a mesma tolerância de convergência e gera um gráfico do retorno médio. Também apresenta mapas de valores e ações e grava um episódio da política obtida por VI.

## Como executar no Colab

1. Baixe o [notebook do projeto](Desafio_1_Bell_Equipe7.ipynb), importe-o no Google Colab e use um ambiente com CPU.
2. Execute a célula de instalação para obter o Gymnasium, o Pygame e o MoviePy. O notebook usa `moviepy.editor`, por isso a instalação especifica `moviepy<2`. Se o ambiente estiver sem Seaborn, instale-o com `%pip install seaborn`.
3. Execute as demais células em ordem para gerar as tabelas, os gráficos e o vídeo. A seção de vídeo salva o arquivo `taxi_policy.mp4` na sessão do Colab.

## Resultados

A execução salva avaliou 100 episódios com `gamma=0.99` e `theta=1e-6`. Os dois algoritmos escolheram a mesma ação nos 500 estados codificados.

| Algoritmo | Tempo de planejamento | Iterações | Retorno médio | Passos médios | Sucesso |
| --- | ---: | --- | ---: | ---: | ---: |
| Value Iteration | 0,0028 s | 19 atualizações | 7,34 | 13,66 | 100% |
| Policy Iteration | 0,1333 s | 3 iterações externas e 1.496 varreduras de avaliação | 7,34 | 13,66 | 100% |

Na varredura, os dois métodos obtiveram retorno médio de 7,34 para `gamma` de 0,5, 0,9 e 0,99. Com `gamma=0.1` e a mesma tolerância, a VI parou após 9 atualizações e obteve −164,07. A PI manteve 7,34 nessa configuração. Os tempos correspondem à execução salva e variam conforme o ambiente.

## Tecnologias

Python, Gymnasium, NumPy, Matplotlib, Seaborn, Pygame e MoviePy.

## Equipe

Ana Carolina Dutra, Camila Gois de Jesus e Guilherme Magalhães Júnior.  
**Professor** — Matheus Vanzan.
