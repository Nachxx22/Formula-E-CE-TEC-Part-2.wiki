A continuación se detallará el propósito las funciones del código principal.

* **`Cambiar()`**
Es la primera función en ejecutarse, su propósito es que el usuario pueda escoger la escudería a la que desea acceder. 
* **`Mandar()`**
Esta se encarga de analizar la escudería elegida por el usuario y enviar este dato junto con el nombre de las                    imágenes necesarias a la función necesaria.
* **`Ven1()`**
Se encarga de crear la ventana principal, en ella se muestran datos como el nombre de las ecuderías, patrocinadores y ubicación geográfica, además, muestra los botones que llevan a las distintas ventanas.
* **`About()`**
Su propósito es crear la ventana de about, donde se mueatra la información de los desarrolladores.

* **`Pos()`**
crea la ventana donde se muestran la tabla de posiciones, dentro de esta se encuentran funciones como `editar piloto()` y `nuevo()` para modificar la tabla de posiciones.
* **`test()`**
En ella se encuentran los caracteres necesarios para poder controlar el carro, además se muestra una simulación de los que sería el entorno del carro.
* **`Eleccion piloto()`**
Esta función dse muestra antes de `test()` y sirve para seleccionar el piloto, de la escudería elegida, que se encargará de controlar el vehículo.

Dentro de la función `test()` se encuentran funciónes como `pwm()`,`celebra()`,`especial()`,`leds traseras()`,`leds frontales()`,`leds izquierda()`,`leds derecha()` las cuales se encargan de conectarse con los archivos de **telemetry** para realizar las acciones como encender luces y realizar patrones de movimientos. 



 

