En la ventana de Test drive se encuentran los botones para poder controlar el carro, este se encuentra conectado al archivo [NodeMCU](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/NodeMCU) que se programo en la [primera parte](https://github.com/Njdream/Formula-E-CE-Tec-Part1) del proyecto

* Este controlará la velocidad de los motores a través de una entrada que recibe un número negativo o positivo y lo manda a los motores
* Un botón será para frenar el carro que lo que enviara es un pwm con una potencia de 0 para que se detenga el carro
* Y estarán los botones de las luces los cuales a través de una global verán si están encendidas o apagadas y dependiendo de eso las prenderá en el carro o las apagará
* Y dos botones, que es la celebración y el recorrido especial del carro