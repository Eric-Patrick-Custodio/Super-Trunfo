# Super Trunfo

Projeto desenvolvido durante o 1º semestre de Ciência da Computação da Universidade Presbiteriana Mackenzie.

O trabalho consiste na criação de um jogo de Super Trunfo utilizando Python. A proposta é permitir que dois jogadores, ou um jogador contra o computador, disputem partidas comparando os atributos de diferentes cartas.

Sobre o projeto

O jogo funciona por meio de rodadas, nas quais cada jogador utiliza uma carta e escolhe um atributo para comparar com a carta do adversário. Quem tiver o maior valor naquele atributo vence a rodada e fica com as duas cartas.

O projeto conta com diferentes temas de cartas, um modo de jogo contra o computador, um modo multiplayer e um sistema de ranking para acompanhar os resultados dos jogadores.

Funcionalidades

Single Player: permite jogar contra o computador, que escolhe automaticamente o atributo que considera mais vantajoso para sua carta.

Multiplayer: permite que dois jogadores disputem uma partida.

Escolha de temas: o jogador pode escolher entre quatro categorias:

Super Carros;

Animais;

Pokémon;

Heróis.

Cartas aleatórias: as cartas são embaralhadas e distribuídas entre os jogadores no início da partida.

Sistema de rodadas: os atributos das cartas são comparados para definir o vencedor de cada rodada.

Sistema de empate: quando os jogadores possuem valores iguais, as cartas ficam armazenadas em um monte de espera até que alguém vença uma rodada.

Ranking: registra as vitórias e derrotas dos participantes e organiza os jogadores de acordo com o número de vitórias.

Histórico: salva informações das partidas, como os jogadores, o tema escolhido, o vencedor e a quantidade de rodadas.

Tecnologias utilizadas

Python 3

Biblioteca random

Biblioteca os

Arquivos de texto (.txt) para armazenamento de informações.

Organização do projeto

A estrutura do repositório é a seguinte:

Super-Trunfo/
│
├── super_trunfo.py
│
├── temas.txt
├── carros.txt
├── animais.txt
├── pokemon.txt
├── herois.txt
│
├── ranking.txt
├── historico.txt
│
└── README.md

Os arquivos de texto são utilizados para armazenar os temas, os dados das cartas, o ranking e o histórico das partidas.

Os arquivos iniciais são criados automaticamente pelo programa quando ele é executado, caso ainda não existam.

Como executar o projeto

Para executar o jogo, é necessário ter o Python 3 instalado no computador.

1. Clone o repositório:

git clone URL_DO_REPOSITORIO

2. Entre na pasta do projeto:

cd Super-Trunfo

3. Execute o programa:

python super_trunfo.py

Após a execução, o menu principal será exibido no terminal com as seguintes opções:

Single Player;

Multiplayer;

Ver Ranking;

Sair.

Basta escolher a opção desejada e seguir as instruções apresentadas pelo programa.

Conceitos de programação utilizados

Durante o desenvolvimento do projeto, foram colocados em prática alguns dos principais conceitos aprendidos na disciplina:

Criação e utilização de funções;

Listas e dicionários;

Estruturas condicionais (if, elif e else);

Estruturas de repetição (for e while);

Manipulação e leitura de arquivos;

Utilização de bibliotecas;

Organização e ordenação de dados.

Também foi desenvolvido um algoritmo de ordenação para organizar o ranking dos jogadores de acordo com suas vitórias.

Objetivo do trabalho

O objetivo principal foi desenvolver um programa utilizando os conhecimentos adquiridos durante o primeiro semestre da faculdade.

Ao longo do desenvolvimento, foi possível praticar lógica de programação, trabalhar com diferentes estruturas de dados, organizar o código em funções e entender melhor como desenvolver um programa com diferentes funcionalidades.

Universidade Presbiteriana Mackenzie

Ciência da Computação — 1º Semestre

Projeto acadêmico desenvolvido para fins educacionais.
