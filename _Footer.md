# Como customizar mi terminal, cambiándole el aspecto nativo por uno mas estético y bonito.


Lo primero es instalar una nueva terminal en nuestro ordenador.

***Ejecutamos el siguiente comnado.***
___$ sudo apt-get install zsh___

Una vez listo Instalado zsh, debemos deshabilitar bash de nuestra terminal y habilitar zsh. 
___$ chsh -s /bin/zsh___

***Reinicamos nuestro sistema operativo.***
___$ sudo reboot___


### ### Instalaremos ***ohmyzsh*** para agregar temas, colores y alias a nuestra terminal.


### Ejecutamos el Siguiente comando.
___$ wget --no-check-certificate http://install.ohmyz.sh -O ___


*** Listo! Hemos instalado nuestro customizador de terminal. ***


***Ahora editaremos el codigo fuente de zsh para agregar desde ahi temas y colores a nuestra terminal, como tambien podremos agregar alias que nos simplifiquen el metodo de entrada cuando usemos nuestra consola.***

## Conozcamos zsh 

***Editemos el fuente con nano, mediante el siguiente comando.***
___$ sudo nano ~/.zshrc ___

Nos abrira todo un monton de lineas con codigo de configuracion ******zsh****** al que solo le prestaremos atencion a la linea 9 que dice: ******ZSH-THEME = "robbyrussell"******

Aca dejare un link ___ https://github.com/robbyrussell/oh-my-zsh/wiki/Themes ___ con todos los posibles temas que pueden ser agregados a nuestra terminal. Solo copiando el nombre del que mas os guste entre comillas dobles justo despues del igual. En otras palabras sustituyendo ******robbyrussell****** por el que mas gusten.


Si quieres tenerlos todos, pues en vez de agregar uno en especifico, solo escribe ****** "random" y siempre que abras una terminal, aparecere un tema aleatorio en tu terminal.

### Sencillo! Ya tenemos mejor apariencia en nuestra terminal!

#### Agreguemos alias que respondan a acciones predeterminadas en nuestro sistema operativo.

En el mismo archivo donde agregamos temas a nuestro terminal, tambien agregaremos las alias. 

___ $ sudo nano ~/.zshrc ___

Para crear una alias debemos seguir la siguiente estructura:

___alias ***nombre que queremos que tenga el alias*** = "accion a ejecutar en el Sistema operativo"___

Un ejemplo mas claro, creemos un alias para apagar el sistema operativo.

___$ alias ***apagar***="sudo poweroff" ___

Luego le damos Ctrl+x, luego le damos Enter y listo.

Ejecutamos en la terminal luego el comando ***reset*** .

### Listo! podemos hacer uso de nuestra alias.! 

***Queda a Gusto de vosotros. Podeis crear cualquier cantidad de alias, simplificando el tecleo en nuestro terminal.***
