# Super Trunfo

Jogo de cartas no terminal, em Python, para jogar contra o computador ou em dupla.

Projeto final em grupo da disciplina Algoritmos e Programação I, do 1º semestre de Ciência da Computação no Mackenzie.

## Funcionalidades

- Quatro temas: Super Carros, Animais, Pokémon e Heróis
- Modo para um jogador, contra o computador, e modo para dois jogadores
- Monte de espera em caso de empate
- Ranking de vitórias e derrotas e histórico de partidas, gravados em arquivos de texto

## Como executar

Precisa do Python 3.

```bash
python super_trunfo.py
```

Na primeira execução, o programa cria sozinho os arquivos de temas, cartas, ranking e histórico.

## Como funciona

- Cada carta é um dicionário, e as mãos dos jogadores são uma lista de listas.
- O computador compara cada atributo da carta com a média do baralho e escolhe o que está mais acima dela.
- O ranking é ordenado com um algoritmo de ordenação por seleção escrito no projeto.

## Novos temas

As cartas ficam em arquivos como `carros.txt`. Dá para acrescentar cartas editando esses arquivos, sem mexer no código.
