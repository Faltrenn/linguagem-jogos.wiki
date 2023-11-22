Introduction
============

Linguagem destinada ao desenvolvimento de jogos com possibilite expressão clara e sucinta dos seguintes conceitos:

  1. Modelagem Física
  1. Computação Gráfica
  1. Inteligência Artificial

Típos primitivos
----------------

  1. ponto 2D
  1. vetor 2D
  1. ponto 3D
  1. vetor 3D
  1. círculo
  1. retangulo
  1. esfera
  1. paralelogramo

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
    while c_one outside hole:
        if c_one intersects c_two:
            c_one scale 0.9
    c_one join hole

define game_draw():
    show_all()
```

Cria-se dois círculos `c_one` e `c_two` e um retangulo `hole`.
No procedimento `game_load()` define-se que o círculo `c_two` irá interagir com o retangulo `hole`.
Essa interação significa que antes de cada iteração do `game_loop()`, se houver colisão entre `c_two` e `hole`, a posição de `c_two` é atualizada com base na posição e velicidade de `hole`.

Inspirações
-----------

  1. Jai
  1. GD Script
  1. GML
