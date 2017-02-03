instalar pygraphviz en debian

Para resumir, 
https://groups.google.com/forum/#!topic/pygraphviz-discuss/T8QYVCz-xVg


No fue tan simple como un 
sudo pip install pygraphviz
Primero pensé que eran permisos, pero no; que era usar «--user», pero no.
Como vi el mensaje 
tests_require=['nose>=0.10.1', 'doctest-ignore-unicode>=0.1.0', 'mock>=1.3']
pense que era falta de esas librerías de python por lo que instalé nose e intenté instalar mock, pero tampoco funcionó.

Luego encontré que 