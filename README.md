
Super Trunfo - Jogo de Comparação de Cartas em C

Este é um projeto simples em C que simula uma rodada do jogo Super Trunfo, onde duas cartas de países são comparadas com base em dois atributos escolhidos pelo jogador.

Funcionalidades

•
Comparação de Cartas: Compara duas cartas pré-definidas (Brasil e China).

•
Escolha de Atributos: O jogador pode escolher dois atributos diferentes para a comparação.

•
Lógica de Comparação: A carta com o maior valor vence para a maioria dos atributos, exceto para a Densidade Demográfica, onde o menor valor vence.

•
Soma de Atributos: A pontuação final é a soma dos atributos vencidos.

•
Tratamento de Empates: O jogo declara um empate se a pontuação for igual.

•
Interface Simples: Telas de início e fim para uma melhor experiência do usuário.

Como Compilar e Executar

Para compilar e executar o programa, você precisará de um compilador C (como o GCC). Siga os passos abaixo:

1.
Compilar o código:

2.
Executar o programa:

Como Jogar

Ao executar o programa, você verá uma tela de boas-vindas. Pressione Enter para começar.

Em seguida, o programa mostrará as duas cartas que estão competindo e a lista de atributos disponíveis:

Plain Text


*** Comparacao de Cartas ***
Carta 1: Brasil
Carta 2: China

Atributos disponiveis:
1. Populacao
2. Area
3. Densidade Demografica
4. PIB
5. Expectativa de Vida


Você será solicitado a escolher o primeiro atributo. Digite o número correspondente e pressione Enter.

Depois, você será solicitado a escolher o segundo atributo, que deve ser diferente do primeiro. Digite o número e pressione Enter.

O programa então mostrará os detalhes da comparação, a pontuação final e o resultado da rodada. Por fim, uma tela de agradecimento será exibida.

Exemplo de Uso

Plain Text


***************************************
*                                     *
*        Bem-vindo ao Super Trunfo!   *
*                                     *
***************************************

Pressione Enter para comecar...


*** Comparacao de Cartas ***
Carta 1: Brasil
Carta 2: China

Atributos disponiveis:
1. Populacao
2. Area
3. Densidade Demografica
4. PIB
5. Expectativa de Vida

Escolha o PRIMEIRO atributo (1-5): 1

Escolha o SEGUNDO atributo (1-5, diferente do primeiro): 4

--- Detalhes da Comparacao ---
Atributo 1: Populacao
Atributo 2: PIB

Brasil vs China
  Populacao: 200.00 (C1) vs 1400.00 (C2)
  PIB: 1800.00 (C1) vs 17000.00 (C2)

Pontuacao:
  Brasil: 0 pontos
  China: 2 pontos

Resultado:
A carta China venceu!
---------------------------

***************************************
*                                     *
*        Obrigado por jogar!          *
*                                     *
***************************************


