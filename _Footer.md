## Função ação

  def_acoes(estado: Ambiente) -> Sequence[Acao]:
 	ações(a0)-> Mover(0, Baixo)
	ações(a1)-> Mover(0, Direita)
	ações(a2)-> Mover(0, Baixo)
	ações(a3)-> Mover(0, Baixo)
        ações(a4)-> Mover(0, Esquerda)
	ações(a5)-> Mover(0, Cima)
	ações(a6)-> Mover(0, Direita)
	ações(a7)-> Mover(0, Cima)

## Plano (Sequência de ações) -> P

  1. Mover(0, Cima) -> Transforma o ambiente a0 em a1
  2. Mover(0, Direita) -> Transforma o ambiente a1 em a2
  3. Mover(0, Baixo) -> Transforma o ambiente a2 em a3 
  4. Mover(0, Baixo) -> Transforma o ambiente a3 em a4
  5. Mover(0, Esquerda) -> Transforma o ambiente a4 em a5
  6. Mover(0, Cima) -> Transforma o ambiente a5 em a6
  7. Mover(0, Direita) -> Transforma o ambiente a6 em a7
  8. Mover(0, Cima) -> Transforma o ambiente a7 em a8
  9. Mover(0, Esquerda) -> Transforma o ambiente a8 em a9
  10. Mover(0, Baixo) -> Transforma o ambiente a9 em a10
  11. Mover(0, Baixo) -> Transforma o ambiente a10 em a11
  12. Mover(0, Esquerda) -> Transforma o ambiente a11 em a12
  13. Mover(0, Cima) -> Transforma o ambiente a12 em a13
  14. Mover(0, Direita) -> Transforma o ambiente a13 em a14
  15. Mover(0, Baixo) -> Transforma o ambiente a14 em a15
  16. Mover(0, Direita) -> Transforma o ambiente a15 em a16

## Custo

  Toda ação tem custo uniforme, logo custo(s, a, s') -> 1

## Grafo partindo do início

![Grafos_8_puzzle](https://photos.app.goo.gl/Aos6o89qYYCxa68E7)

## Grafo reverso

![Grafo_Reverso](https://photos.app.goo.gl/h622xvtS9jj1dJSG9)