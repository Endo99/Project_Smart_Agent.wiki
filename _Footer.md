## Ações

  `def mover(tabuleiro, peça[x][y], vazio[x][y]):

      peça[x][y], vazio[x][y] = vazio[x][y], peça[x][y]'

Ao clicar em uma peça, a peça vazio troca de posição com aquela.

## Restrições
  `def jogada_valida(tabuleiro, x , y):   

    se vazio[x] != x e vazio[y] !=y:

        retorna Falso

    ou se abs(vazio[x] - x) > 1:

        retorna Falso

    ou se abs(vazio[x] - y) > 1:

        retorna Falso

    ou: 

        retorna Verdadeiro`
Não é permitido mover peças na diagonal, ou peças que não forem vizinhas.

## Espaço de Estados

![Grafos_8_puzzle](https://photos.app.goo.gl/Aos6o89qYYCxa68E7)

## Grafo reverso

![Grafo_Reverso](https://photos.app.goo.gl/h622xvtS9jj1dJSG9)