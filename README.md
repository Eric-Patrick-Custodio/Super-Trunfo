# Super Trunfo — Projeto de Algoritmos e Programação

Projeto desenvolvido durante o 1º semestre de Ciência da Computação da Universidade Presbiteriana Mackenzie, como atividade acadêmica da disciplina de programação.

O projeto consiste no desenvolvimento de um jogo de Super Trunfo em Python, no qual os jogadores disputam cartas de diferentes categorias, comparando seus atributos para conquistar as cartas do adversário e vencer a partida.

Sobre o projeto

O Super Trunfo é um jogo de cartas baseado na comparação de atributos. A cada rodada, os jogadores apresentam suas cartas e comparam um atributo escolhido. Quem possuir o maior valor conquista as cartas da rodada.

O jogo foi desenvolvido em Python, utilizando conceitos fundamentais de programação, como funções, estruturas condicionais, estruturas de repetição, listas, dicionários e manipulação de arquivos.

Funcionalidades

O programa possui as seguintes funcionalidades:

Single Player: permite jogar contra o computador (CPU), que escolhe automaticamente o atributo com base na comparação dos valores das cartas.

Multiplayer: permite que dois jogadores disputem uma partida.

Temas variados: oferece quatro categorias de cartas:

Super Carros;

Animais;

Pokémon;

Heróis.

Distribuição aleatória: as cartas são embaralhadas e distribuídas entre os jogadores.

Sistema de rodadas: os jogadores comparam os atributos das cartas para determinar quem vence cada rodada.

Sistema de empates: em caso de empate, as cartas são armazenadas em um monte de espera e entregues ao próximo vencedor.

Ranking: registra e apresenta o número de vitórias e derrotas dos jogadores, organizando-os de acordo com o total de vitórias.

Histórico de partidas: armazena informações sobre as partidas realizadas, incluindo modo de jogo, tema, participantes, vencedor e quantidade de rodadas.

Tecnologias utilizadas

Python 3

Biblioteca random: utilizada para embaralhar e distribuir as cartas e definir quem começa a partida.

Biblioteca os: utilizada para verificar a existência dos arquivos necessários.

Arquivos .txt: utilizados para armazenar os temas, as cartas, o ranking e o histórico das partidas.

Estrutura dos arquivos

O projeto utiliza os seguintes arquivos:

Super-Trunfo/
│
├── Alg_1.py
│
├── temas.txt
├── carros.txt
├── animais.txt
├── pokemon.txt
├── herois.txt
│
├── ranking.txt
└── historico.txt

Descrição dos arquivos:

Arquivo

Função

Alg_1.py

Código principal do jogo.

temas.txt

Armazena os temas disponíveis.

carros.txt

Contém os dados das cartas de carros.

animais.txt

Contém os dados das cartas de animais.

pokemon.txt

Contém os dados das cartas de Pokémon.

herois.txt

Contém os dados das cartas de heróis.

ranking.txt

Armazena as vitórias e derrotas dos jogadores.

historico.txt

Registra as partidas realizadas.

Os arquivos de dados são criados automaticamente pelo programa quando necessário, incluindo os arquivos iniciais de cartas e temas.

Como executar

1. Certifique-se de ter o Python 3 instalado em seu computador.

2. Faça o download ou clone este repositório:

git clone URL_DO_REPOSITORIO

3. Entre na pasta do projeto:

cd Super-Trunfo

4. Execute o programa:

python Alg_1.py

O menu principal será exibido no terminal, permitindo escolher entre jogar contra a CPU, jogar com outro participante, consultar o ranking ou sair do programa.

Conceitos de programação aplicados

Durante o desenvolvimento, foram utilizados conceitos fundamentais aprendidos ao longo do primeiro semestre:

Funções: organização do código em blocos de responsabilidades específicas.

Listas e dicionários: armazenamento e manipulação das cartas e dos dados dos jogadores.

Estruturas condicionais: definição dos vencedores das rodadas e controle das opções do menu.

Estruturas de repetição: execução das partidas e validação das escolhas dos jogadores.

Manipulação de arquivos: leitura e gravação de informações em arquivos .txt.

Bibliotecas: utilização de recursos nativos do Python para operações aleatórias e gerenciamento de arquivos.

Algoritmos de ordenação: implementação do Selection Sort para organizar o ranking de jogadores pelo número de vitórias.

Objetivo acadêmico

O principal objetivo do projeto foi aplicar, na prática, os conhecimentos adquiridos durante o primeiro semestre da graduação, desenvolvendo um programa funcional e organizado.

Além disso, o trabalho permitiu exercitar o raciocínio lógico, a resolução de problemas, a divisão de funcionalidades em funções e o trabalho em equipe.

Universidade Presbiteriana Mackenzie
Ciência da Computação — 1º Semestre

Projeto acadêmico desenvolvido para fins educacionais.
