# Crítica ao artigo

Com o crescimento acelerado das redes de computadores há uma necessidade de manter e/ou melhorar a qualidade de seus serviços. O artigo “Jellyfish: networking data centers, randomly” propõe que seja utilizada uma topologia diferente da fat-tree, que é comumente utilizada em data centers, uma estrutura hierárquica que atribui maior peso ou, neste caso, mais vizinhos à medida que o nó se aproxima da raiz. 

A alternativa apresentada é a topologia Jellyfish, uma interconexão de rede de alta capacidade que adota topologia de um grafo aleatório e produz naturalmente a expansão incremental. Estes grafos aleatórios têm um throughput maior, pois têm menor comprimento médio do caminho em comparação com a fat-tree.

Em suma, o artigo mostra uma quebra de tradição ao utilizar o Jellyfish em um Data Center, mostrando que ele pode ser mais eficiente, suportar mais servers, e por permitir uma fácil expansão da rede comparado ao Fat-tree. Para expansão da rede tendo a topologia fat-tree o custo seria muito elevado, pois seria necessário realizar troca e posicionamento de novos dispositivos, além de realizar uma reestruturação do cabeamento entre eles.


# Ambiente do Experimento


**Processador:** Intel(R) Core(TM) i5-2410M CPU @ 2.30GHz

**Memória:** 6GB

**Sistema operacional:** Ubuntu 16.04.5 LTS

**Simulador SDN:** Mininet 2.2.1

**Python:** Python 2.7.12

# Reproduções

Para este trabalho foi proposta a reprodução da Figura 9 e Tabela 1 que se encontram na sessão 5 do artigo supracitado.

## Mecanismos de roteamento

* **K-shortest paths (KSP):** Este mecanismo de roteamento retorna os caminhos mais curtos entre um par de origem e destino.

* **Equal-cost multi-path routing (ECMP):** Este mecanismo é utilizado para rotear pacotes ao longo de diversos caminhos de mesmo custo, considerando os melhores caminhos, com o objetivo de obter um compartilhamento de carga de link quase igualmente distribuído.

![Exemplo ECMP](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4a/802d1aqECMP_%28cropped%29.gif/522px-802d1aqECMP_%28cropped%29.gif)

Exemplo ECMP

* **MPTCP:**  Este mecanismo assume que ambos os pares (origem,destino) são modificados, e que um ou ambos os pares
tem vários endereços, o que geralmente resulta em diferentes caminhos de rede que são pelo menos parcialmente divergentes. Não conseguimos replicar este mecanismo, mais informações na sessão de Dificuldades.


## Reprodução da Figura 9

Através dos experimentos de roteamento e controle de congestionamento realizados no artigo, os autores mostram que o ECMP não oferece um "path diversity" suficiente para o Jellyfish, e para utilizar toda sua capacidade ele necessita utilizar caminhos mais longos. A Figura 9 do artigo avalia o número de caminhos mais curtos de cada link individual, classificando do menor para o maior número para gerar a função crescente do passo.

Para a reprodução da Figura 9 utilizamos como parametros 320 servers e 16 switches. Ao tentar aumentar o número de servers e switches encontrei erros na execução do código ou simplesmente a aplicação não respondia, mesmo deixando algumas horas para verificar, processamento e memória oscilavam de tempos em tempos, mas nenhum output foi gerado. A figura reproduzida não é uma reprodução fiel, pois seus parametros diferem dos que foram usando no experimento original, porém assemelha bastante ao padrão da figura do artigo.

![](https://github.com/lampier/INFO-7015---TP1/blob/master/FIG9/figure_9.png)


Para reprodução basta acessar a pasta FIG9 e seguir os passos abaixo:

`sudo sh download_dependencies.sh`

`sudo sh run.sh s`

O primeiro comando irá realizar o downloads de algumas bibliotecas utilizadas para o experimento enquanto o segundo comando irá executar o código para gerar a Figura 9 como output. Para plotar a imagem acima foi utilizado a biblioteca matplotlib.

##  Reprodução da Tabela 1

O roteamento por multicaminhos é uma técnica de roteamento do uso de diversos caminhos alternativos por meio de uma rede, o que pode gerar vários benefícios, como tolerância a falhas, maior largura de banda ou segurança aprimorada. Na tabela 1 do artigo, os autores 

Para realizar o cálculo do throughput foi utilizado o iperf, onde foram enviados fluxos entre os host dependendo do experimento (1 ou 8). Para obter os resultados de forma mais rápida, os fluxos foram executados em 3 rounds ao invés de 5 como estava no artigo. Ao final do script é computado o throughput total dos fluxos e gerado um arquivo. Também foi utilizado o bwn-ng, caso o iperf não conseguisse executar os fluxos. Ambos os logs (parciais) se encontram na pasta de resultados e na raiz o resultado final.

Os parâmetros utilizados para este experimento tanto para fat-tree quanto jellyfish foram 16 hosts e 20 switches. A imagem abaixo representa a topologia fat-tree com pod = 4. Ao tentar realizar um experimento com uma pod > 4 não obtive sucesso, sempre retornava erros e não consegui realizar um workaround.

![Fat-tree - POD 4](https://www.researchgate.net/profile/Fawaz_Bokhari/publication/283841929/figure/fig5/AS:423930075848704@1478084214015/Simple-fat-tree-topology-Using-the-two-level-routing-tables-packets-from-source.png)

Conforme a tabela abaixo, o fluxo 1 é o que mais se distancia da tabela apresentada no artigo, acredito que pelo fato de que temos um número tão pequeno de servidores o Jellyfish não conseguiu aproveitar sua maior vantagem sobre o fat-tree, que seria uma menor distância média entre os servidores.

Como os autores afirmam no artigo, os benefícios de k-shortest-paths vem do fato de que ele oferece muito mais diversidade de caminhos que o ECMP. Mas de acordo com os resultados de diversidade de caminhos anteriores, os k-shortest-paths não têm muita vantagem de diversidade de caminho sobre o ECMP quando a topologia é tão pequena quanto a nossa. 

![](https://github.com/lampier/INFO-7015---TP1/blob/master/TAB1/tab1.png)

Não consegui reproduzir os resultados para o MPTCP devido a sua complexidade de configuração, realizei alguns testes, porém sem sucesso.

Para reprodução basta acessar a pasta TAB1 e seguir os passos abaixo:

Descompacte o arquivo zip:

`unzip TAB1.zip`

Instalar dependências necessárias

`sudo sh install.sh`

No arquivo jellyfish.py altere as linhas abaixo para o path de sua máquina. Este comando é uma garantia para que o Python consiga ler as libs dentro do diretório adequadamente.

De:

`sys.path.append('/home/jarbas/Downloads/CS244-master1/pox')`

`sys.path.append('/home/jarbas/Downloads/CS244-master1/riplpox')`

`sys.path.append('/home/jarbas/Downloads/CS244-master1/ripl')`

Para:

`sys.path.append('SEUPATHAQUI/TAB1/pox')`

`sys.path.append('SEUPATHAQUI/TAB1/riplpox')`

`sys.path.append('SEUPATHAQUI/TAB1/ripl')`

Para executar o experimento com Jellyfish:

`sudo sh run-jf.sh`

Para executar o experimento com Fat-Tree:

`sudo mn -c`

`sudo python lib/pox.py DCController --topo=ft,4 --routing=ECMP`

`sudo sh run_ft.sh`

Serão gerados arquivos por topologia e flow informando o throughput total correspondente.

# Dificuldades encontradas

Além de fazer um tempo que não programava em python e lidar com Mininet, as fontes encontradas para realizar as reproduções do que foi proposto eram antigas, datando de uns 4 anos atrás. Esses fatores difucultaram a reprodução dos resultados esperados e foi perdido muito tempo com erros de biblioteca no python, revisão de código (pois algumas funções estavam depreciadas ou os parametros utilizados foram modificados), tentativa e erro ao tentar reproduzir as figuras não tendo detalhadamente as configurações utilizadas pelos autores do artigo.

No começo do trabalho deparei que o Mininet não estava conseguindo pingar durante os experimentos. Ao conversar com o colega de turma Fábio Engel, que estava tendo o mesmo problema, foi dito que os controladores padrão do Mininet não lidam muito bem com topologias em loop, que era o nosso caso. Ao pesquisar no FAQ do Mininet[2] confirmei o comentário do colega e busquei utilizar o controlador POX para o trabalho.

Este trabalho foi construído a partir dos repositórios abaixo:

1. https://bitbucket.org/maunarvaez/cs244-hw3.git
2. https://github.com/ctuong/CS244.git 

O primeiro repositório foi utilizado para a criação da Figura 9 com alterações para poder suportar o máximo de servers e switches que a minha máquina suportava. Já o segundo foi utilizado para criação da Tabela 1, porém com o insucesso de implementar o MPTCP. 

Tentativas para fazer o MPTCP funcionar com base nos links:
1. http://csie.nqu.edu.tw/smallko/sdn/mptcp-test.htm
2. https://github.com/bocon13/mptcp_setup

# Referências
[1]Ankit Singla, Chi-Yao Hong, Lucian Popa, and P. Brighten Godfrey. 2011. Jellyfish: networking data centers, randomly. In Proceedings of the 3rd USENIX conference on Hot topics in cloud computing (HotCloud'11). USENIX Association, Berkeley, CA, USA, 12-12.

[2] Mininet FAQ - https://github.com/mininet/mininet/wiki/FAQ#ethernet-loops