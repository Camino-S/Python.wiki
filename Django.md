## Que es Django.  [Sitio oficial](https://www.djangoproject.com/)

Django es uno de los frameworks de desarrollo web más populares, utiliza el lenguaje de programación Python como base y fue creado gracias a que se necesitaba desarrollar páginas web administradas, de la manera más rápida y sencilla posible.

Django es un Framework de código abierto y utiliza el patrón de diseño MVT ([Modelo-Vista_Template](https://docs.hektorprofe.net/django/web-personal/patron-mvt-modelo-vista-template/)) de manera estándar, es decir que todos los proyectos desarrollados tendrán el mismo patrón de diseño.

### Modelo vista template (información procedente de [Que es el patrón MTV](https://espifreelancer.com/mtv-django.html) de EspiFreelancer)

* Modelo: Maneja todo lo relacionado con la información, esto incluye como acceder a esta, la validación, relación entre los datos y su comportamiento.

* Vista: Es un enlace entre el modelo y el template. Decide que información sera mostrada y por cual template.

* Template: Decide cómo sera mostrada la información.

![Esquema de actuación modelo-vista-template](https://espifreelancer.com/images/Django_mtv.webp)

Al momento de hacer click en un enlace o escribir una dirección (1) a lo primero que se accede es al mapa de URLs (también conocido como URL map o URL conf.), en este archivo cada ruta esta asociado con una view (2), si se necesita algún dato se solicitara este a model (3) el cual a su vez generara la consulta a la base de datos, cuando los datos han sido traídos estos son enviados al template (4) que contiene la lógica de presentación para estos. Luego de "pintar" la pagina esta se envía al navegar que hizo la solicitud (5).

## Empezar a usar Django

Partimos de la base que tenemos Python3 instalado en nuestra máquina. Lo primero sería crear un [entorno virtual](https://github.com/Camino-S/Python/wiki/003-Entornos-virtuales) que no es el proyecto, de momento lo único que tenemos es Python. 

***

1. Versión edTeam que usa venv

* Se crea el directorio en el cual va a estar el proyecto

Dentro del directorio creado, se ejecuta la siguiente instrucción para crear el entorno virtual:

`python3 -m venv <nombre_entorno>`

En este punto el entorno virtual está creado, más no está activado.

Dentro del directorio creado para el proyecto, se activa el entorno virtual con la instrucción:

`. <nombre_entorno>/bin/activate`

Para salir o desactivar el entorno virtual, dentro del directorio creado para el proyecto, se ejecuta la instrucción:

`deactivate`

**Esto activa/desactiva el entorno virtual en Linux y Mac, para Windows solo cambia la instrucción, que debe ser:**

`<nombre_entorno>\Scripts\activate.bat`

o para desactivar:

`deactivate`

* Instalar Django

(Con el entorno virtual activo) Para instalar Django se recomienda usar el gestor de paquetes pip (disponible por defecto con Python) con la siguiente instrucción:

`pip install Django`

Si se necesita hacer algún "Downgrade" o instalar una versión específica de Django por algún motivo, se lo realiza mediante:

`pip install Django==<version>`

***


## Instalar django (dentro del entorno virtual)

`pip install django==1.11.7` 

Ayuda extra en video: [Instalación, uso de python 3 y pipenv](https://www.youtube.com/watch?v=SGapNpG86Mc) de Diego Ponce de León.

## Crear un proyecto con Django

