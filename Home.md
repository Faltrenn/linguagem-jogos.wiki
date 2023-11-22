Introduction
============

Linguagem destinada ao desenvolvimento de jogos com possibilidade de expressão clara e sucinta dos seguintes conceitos:

  1. Modelagem Física
  1. Computação Gráfica
  1. Inteligência Artificial

Típos primitivos
----------------

  1. escalar
  1. ponto 2D
  1. vetor 2D
  1. ponto 3D
  1. vetor 3D
  1. círculo
  1. retangulo
  1. esfera
  1. paralelepípedo

Operadores nativos
------------------

  1. rotação
  1. escala
  1. colisão
  1. força
  1. trajeto

Exemplo
-------

```python
scalar x(0), y(0), r(1.5)
point o(x, y)
circle c_one(o, r)
circle c_two(point(2, 2), 2.5)
rectangle hole(point(-2, -1), point(2, 1))

define game_load():
    c_two interacts (hole)
    hole join joystick(1)

define game_loop():
    if c_one outside hole:
        if c_one intersects c_two:
            c_one scale 0.9
    else:
        c_one join hole

define game_draw():
    game_show_all()
    if c_one joined hole:
        c_one.hide()
```

Cria-se dois círculos `c_one` e `c_two` e um retangulo `hole`.
No procedimento `game_load()` define-se que o círculo `c_two` irá interagir com o retangulo `hole`.
Essa interação significa que antes de cada iteração do `game_loop()`, se houver colisão entre `c_two` e `hole`, a posição de `c_two` é atualizada com base na posição e velicidade de `hole`.
Em seguida, ainda em `game_load()`, é descrito que `hole` está ligado ao primeiro controle.
Isso faz com que a posição de `hole` seja associada à posição definida pelo `joystick(1)`.

No procedimento `game_loop()`, tem-se uma estrutura de repetição que continua enquanto `c_one` estiver fora de `hole`.
Dentro do laço verifica-se se os dois círculos colidem e, em caso afirmativo, diminui-se o tamanho de `c_one`.
No momento em que `c_one` está inserido em `hole`, a posição de `c_one` é associada à posição de `hole`, que é definida pelo `joystick(1)`.

No procedimento `game_draw()`, define-se que todos os elementos gráficos serão exibidos através da chamada `game_show_all()`.
Em seguida, verica-se de `c_one` está associado à `hole` e, em caso afirmativo, retira-se `c_one` da exibição do próximo quadro.

Inspirações
-----------

  1. Jai
  1. GD Script
  1. GML
