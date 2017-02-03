No fue tan simple como un 
`sudo pip install pygraphviz`

pero para resumir, hay que instalar `graphviz` y `graphviz-dev` como dicen en este grupo:

https://groups.google.com/forum/#!topic/pygraphviz-discuss/T8QYVCz-xVg

Como el grupo no lo vi desde el principio, intenté varias cosas.

Primero pensé que eran permisos, pero no; que era usar «--user», pero no.
Como vi el mensaje 

    tests_require=['nose>=0.10.1', 'doctest-ignore-unicode>=0.1.0', 'mock>=1.3']

pense que era falta de esas librerías de python por lo que instalé nose e intenté instalar mock, pero tampoco funcionó.

Luego encontré que algunos (con problema similar) incluían las opciones 
 --install-option="--include-path=/algun/path" --install-option="--library-path=/otro/path"
para arreglarlo. Tampoco funcionó, pero me comenzó a dar el error
pygraphviz/graphviz_wrap.c:2987:29: fatal error: graphviz/cgraph.h: No such file or directory
por lo que, luego de buscar y leer, probé instalando graphviz con apt-get, pero tambpoco funcionó.

Luego de hacer locate a ver si encontraba dónde estaban las librerías, se me ocurrió que como era un .h, de serguro tenía que ser un archivo fuente, por lo tanto tal vez si intentaba instalar <nombreDePaquete>-dev entonces funcionaría... y sí.

Al final el comando que funcionó fue:

    sudo pip install pygraphviz --install-option="--include-path=/usr/lib/graphviz" --install-option="--library-path=/usr/lib/graphviz/"

Pero creo que nunca fueron necesarias esas opciones extra al final (en fin, creo que eso no lo sabré y por ahora no lo necesito saber).

fin