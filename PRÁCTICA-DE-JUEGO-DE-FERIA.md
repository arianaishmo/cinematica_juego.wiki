# Ecuaciones en las que se basa la práctica

### Dada una velocidad inicial _v0_, la aceleración de la gravedad _g_, tiempo _t_ y un ángulo _tetha_:

* _p(t) = (v0 * cos(tetha) * t)i + (v0 * sin(tetha) * t - 0.5 * g * t^2)j_

### La primera derivada de la posición respecto al tiempo es la velocidad instantánea:
* _v(t) = (v0 * cos(tetha)i + (v0 * sin(tetha) - g * t)j_

### La segunda derivada de la velocidad respecto al tiempo es la aceleración instantánea, que es la gravedad:
* _a(t) = - g j_

# Pasando a la implementación:
La escena principal del juego consta de dos escenas más, que es la del Jugador (Player), Cuerpos rígidos (botellas) y La escena de las balas.

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/escenas.PNG)

Aquí mismo se encuentra el código para imprimir la velocidad inicial actual de las balas y la posición en _x_ de los botes:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/lbl.PNG)

1. Para comenzar, tenemos un script global que no está integrado a ningún nodo (globales.gd) y se mantiene en ejecución cuando tenemos el juego activo, por lo que aquí almacenamos nuestra variable de velocidad que puede manejar el usuario.

La velocidad se incrementa o decrementa en 0.5 unidades utilizando las teclas _A_ y _B_ respectivamente:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/glob.PNG?raw=true)

Teniendo ya controlado de dónde saldrá nuestra velocidad inicial, nos vamos a la escena donde se generaran las balas.

2. En el script bala.gd podemos encontrar cómo se calcula la posición de la bala cuando esta entra a la escena del juego, aquí inicializamos nuestras variables y, aunque este juego no lo requiere por que es una pistola y simula un tiro horizontal, se le puede variar el ángulo de disparo, aunque esto ya se debe hacer directamente en el código:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/inicia.PNG)

En esta imagen podemos observar cómo mandamos llamar la variable de velocidad que controla el usuario, así como la implementación de la ecuación de posición respecto al tiempo que seguirá la bala cuando entre a la escena del juego:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/glob_bala.PNG)

El _delta_ que se observa en la imagen es el tiempo que va pasando, este ya nos lo da directamente Godot.

* Nota: Godot tiene un sentido invertido del marco coordenado _XY_, por lo que el resultado del eje _Y_ se hace negativo, en caso contrario la bala "caería" hacia arriba.
* Nota: Godot está en radianes, por lo que el ángulo de entrada debe convertirse para hacer el cálculo, en caso de que queramos cambiar el ángulo, claro.

3. ¿Cómo mandaremos llamar a la escena de las balas?
Naturalmente, una pistola no sólo tiene un balín por lo que nuestro jugador creará nodos hijos en el script de KinematicBody2D.gd (que es el del jugador). Al presionar la tecla _Espacio_ disparará y, para que no aparezca en cualquier lado, la bala saldrá desde la posición en la que se encuentre la pistola (el nodo del jugador):

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/pla_bu.PNG)

En el script de bala.gd se encuentra una condición para que cuando salga de la escena se libere memoria eliminando la bala.

4. ¿Cómo controlamos la posición de los blancos? A nuestra escena principal le tenemos atajado un script en el cual se puede controlar la posición del nodo de interés (las botellas) incrementando o decrementando en 5 la posición en _x_ de estas, esto con la letra _G_ y _F_ respectivamente:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/bote.PNG)


## Escenas en ejecución:

Aquí podemos observar cómo se encuentra la escena en cuanto entramos al juego:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/ej1.PNG)

En cuanto entramos al juego, si disparamos, la bala caerá libremente porque la velocidad inicial es 0:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/v0.PNG)


Ya que la aumentamos a 30, podemos ver cómo hace su trayectoria horizontal:

![](https://github.com/arianaishmo/cinematica_juego/blob/main/assets/v30.jpg)


## Conclusiones:

* Esta práctica me ayudó a manejar mejor los objetos y escenas que tendré en el juego de mi proyecto, tengo un mejor control de mis variables y posición en la que quiero que estén mis objetos, así como da un efecto realista al simular cómo sería si realizáramos el experimento realmente.




