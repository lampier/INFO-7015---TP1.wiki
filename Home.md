# Crítica ao artigo


# Ambiente do Experimento

**Processador:** Intel(R) Core(TM) i5-2410M CPU @ 2.30GHz

**Memória:** 6GB

**Sistema operacional:** Ubuntu 16.04.5 LTS

**Simulador SDN:** Mininet 2.2.1

**Python:** Python 2.7.12

# Reproduções

Para este trabalho foi proposta a reprodução da Figura 9 e Tabela 1 que se encontram na sessão 5 do artigo supracitado.

## Reprodução da Figura 9

Através dos experimentos de roteamento e controle de congestionamento realizados no artigo, os autores mostram que o ECMP não oferece um "path diversity" suficiente para o Jellyfish, e para utilizar toda sua capacidade ele necessita utilizar caminhos mais longos. A Figura 9 do artigo avalia o número de caminhos mais curtos de cada link individual, classificando do menor para o maior número para gerar a função crescente do passo.

Para a reprodução da Figura 9 utilizamos como parametros 320 servers e 16 switches. Ao tentar aumentar o número de servers e switches encontrei erros na execução do código ou simplesmente a aplicação não respondia, mesmo deixando algumas horas para verificar, processamento e memória oscilavam de tempos em tempos, mas nenhum output foi gerado.

![](https://github.com/lampier/INFO-7015---TP1/blob/master/FIG9/figure_9.png)

Para reprodução basta acessar a pasta FIG9 e seguir os passos abaixo:

`sudo sh download_dependencies.sh`

`sudo sh run.sh`

O primeiro comando irá realizar o downloads de algumas bibliotecas utilizadas para o experimento enquanto o segundo comando irá executar o código para gerar a Figura 9 como output. Para plotar a imagem acima foi utilizado a biblioteca matplotlib.

##  Reprodução da Tabela 1

# Dificuldades encontradas