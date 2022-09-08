## Entornos virtuales

Para tener multiples versiones de un mismo paquete

### La fea pero funciona

* Usando una librería no estándar (virtualenv)

OpenBootcamp (Curso Python, tema 2) -> dentro de la carpeta donde quiero tener el entorno virtual: virtualenv nombre_entorno -> `virtualenv clase_1`

virtualenv hay que instalarlo con pip3 -> `pip3 install virtualenv`

activar el entorno virtual -> `source clase_1/bin/activate` -> desde carpeta raíz "source ruta_a_activate_entorno"

salir del entorno virtual -> `deactivate`

* Usando una librería estándar (venv)

Ed.Team (Curso de Django, clase Desarrollo web con Django) -> dentro de la carpeta donde quiero tener el entorno virtual:

`python3 -m venv clase_1`

activar el entorno virtual -> `. clase_1/bin/activate`

salir del entorno virtual -> `deactivate`

**PARA ELIMINAR EL ENTORNO QUITAR EL DIRECTORIO CON TODO SU CONTENIDO** `rm -r clase_openbootcamp`


***


### La mala pyenv: administración simple de versiones de Python. [Más información](https://medium.com/dottech/c%C3%B3mo-gestionar-tus-proyectos-python-con-pyenv-y-poetry-de66e2433a6b)

pyenv es una herramienta que permite instalar diferentes versiones de Python y cambiar entre ellas según los requerimientos del proyecto en el que se esté trabajando. 

Es un fork de rbenv y ruby-build que fue modificado para Python. 

Para instalar pyenv puedes usar Homebrew en MacOS, ejecutando -> `brew install pyenv`

***

***

### La buena: [pipenv](https://pipenv-es.readthedocs.io/es/latest/basics.html)

[Documentación adicional](https://pipenv-es.readthedocs.io/es/latest/basics.html)

Para instalar en Mac -> `brew install pipenv`
    
Para instalar en Windows-> `pip install pipenv`

Dentro de la carpeta en la que queremos crear el entorno virtual

`pipenv shell` para crear el proyecto y entrar

`exit` para salir

Para instalar paquetes dentro de la carpeta del entorno-> `pipenv install nombre_paquete`. El detecta que está en un entorno virtual y lo instala solo para este entorno.

Para instalar una version concreta de un paquete

`pipenv install flask==0.12.1`

Para desinstalar

`pipenv uninstall paquete`

Para instalar librería desde repositorio en github

`pipenv install -e git+https://github.com/requests/requests.git#egg=requests`

Pipfile.lock archivo en formato json que sirve para lo mismo que el requirements del pip (o requisitos)

`pipenv lock` es usado para crear Pipfile.lock, el cual declara todas las dependencias (y subdependencias) de tu proyecto, sus ultimas versiones, y el actual hash de los archivos descargados. Esto asegura repetibles, y mas importantes deterministas builds.

PARA COMPROBAR LA SEGURIDAD DE UNA LIBRERIA `pipenv check`

Pero hay mas maneras de crear entornos virtuales.

## Documentación adicional

[¿Cuál es la diferencia entre venv, pyvenv, pyenv, virtualenv, virtualenvwrapper, pipenv, etc.?](https://ajaxhispano.com/ask/cual-es-la-diferencia-entre-venv-pyvenv-pyenv-virtualenv-virtualenvwrapper-pipenv-etc-20/) de AjaxHispano
