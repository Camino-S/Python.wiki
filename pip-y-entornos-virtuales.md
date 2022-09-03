## Qué es un interprete

Es un programa que coge otro programa y lo ejecuta.

## Donde está instalado Python

* En linux/mac: `/usr/bin/python*`
*

## Que version es

* en Mac `python __version` | `python3 --version`

## Herramienta pip

[pip](https://es.wikipedia.org/wiki/Pip_(administrador_de_paquetes)#:~:text=pip%20es%20un%20sistema%20de,Python%20Package%20Index%20(PyPI).) es un sistema de gestión de paquetes utilizado para instalar y administrar paquetes de software escritos en Python. Muchos paquetes pueden ser encontrados en el Python Package Index (PyPI).

* Instalar paquetes

`pip install nombrepaquete`

* Otra característica particular de pip es que permite gestionar listas de paquetes y sus números de versión correspondientes a través de un archivo de requisitos. Esto nos permite una recreación eficaz de un conjunto de paquetes en un entorno separado (p. ej. otro ordenador) o entorno virtual. Esto se puede conseguir con un archivo correctamente formateado requisitos.txt y la siguiente orden:

`pip install -r requisitos.txt`

* Con pip es posible instalar un paquete para una versión concreta de Python, sólo es necesario reemplazar ${versión} por la versión de Python que queramos: 2, 3, 3.4, etc:

`pip${versión} install nombre-paquete`

Dentro del interprete de Python para buscar ayuda de una librería 

`help(numpy)`
 
`help(nombre_modulo.nombre_metodo)`

## Buscar paquetes: [pypi.org](pypi.org)
