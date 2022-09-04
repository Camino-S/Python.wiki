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

***

## Entornos vituales

Para tener multiples versiones de un mismo paquete

### La fea pero funciona

    OpenBootcamp (Curso Python, tema 2) -> dentro de la carpeta donde quiero tener el entorno virtual: virtualenv nombre_entorno -> `virtualenv clase_1`

    virtualenv hay que instalarlo con pip3 -> `pip3 install virtualenv`

    activar el entorno virtual -> `source clase_1/bin/activate` -> desde carpeta raíz "source ruta_a_activate_entorno"

    salir del entorno virtual -> `deactivate`

    Ed.Team (Curso de Django, clase Desarrollo web con Django) -> dentro de la carpeta donde quiero tener el entorno virtual:

    `python3 -m venv clase_1`

    activar el entorno virtual -> `. clase_1/bin/activate`

    salir del entorno virtual -> `deactivate`

    **PARA ELIMINAR EL ENTORNO QUITAR EL DIRECTORIO CON TODO SU CONTENIDO** `rm -r clase_openbootcamp`

### La mala pyenv: administración simple de versiones de Python. [Más información](https://medium.com/dottech/c%C3%B3mo-gestionar-tus-proyectos-python-con-pyenv-y-poetry-de66e2433a6b)

    pyenv es una herramienta que permite instalar diferentes versiones de Python y cambiar entre ellas según los requerimientos del proyecto en el que se esté trabajando. 

    Es un fork de rbenv y ruby-build que fue modificado para Python. 

    Para instalar pyenv puedes usar Homebrew en MacOS, ejecutando -> `brew install pyenv`

### La buena: [pipenv](https://pipenv-es.readthedocs.io/es/latest/basics.html)

    Para instalar en Mac -> `brew install pipenv`

    `pipenv shell` para crear el proyecto y entrar

    `exit` para salir

    `pipenv install -e git+https://github.com/requests/requests.git#egg=requests`




