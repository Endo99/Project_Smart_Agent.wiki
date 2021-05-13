## Ações

  `def mover(tabuleiro, peça[x][y], vazio[x][y]):

      peça[x][y], vazio[x][y] = vazio[x][y], peça[x][y]´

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

![](https://github.com/Endo99/Project_Smart_Agent/blob/main/src/Images/space_states.png)

## Grafo reverso

![](https://github.com/Endo99/Project_Smart_Agent/blob/main/src/Images/Reverse.jpg)