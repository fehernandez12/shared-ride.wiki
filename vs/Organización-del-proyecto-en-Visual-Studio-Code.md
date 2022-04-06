# Organización del proyecto en Visual Studio Code
Actualmente usamos Visual Studio Code como IDE de desarrollo.

A continuación se muestra una imagen del proyecto en Code:

 ![](images/estructura-carpetas.png)

 Se observa que la solución está organizada en varios directorios, con varios archivos con finalidades específicas. A continuación se explica el contenido de cada una de ellos:

## 01. ./.env
 En este directorio se encuentran almacenadas las variables de entorno para ser utilizadas en los ambientes de desarrollo.

## 02. ./compose
 ![](images/carpeta-compose.png)

En este directorio se encuentran los archivos de configuración y ejecución para los contenedores de los componentes de la aplicación.

## 03. ./config

 ![](images/carpeta-config.png)
 
 En este directorio se encuentran los archivos principales de configuración de Django, separados en dos módulos:

 * Módulo ``config.urls``: Contiene la configuración global de las URLs creadas para el backend de la aplicación.

 * Módulo ``config.wsgi``: En este módulo se encuentra el punto de entrada de la aplicación WSGI utilizada tanto por el servidor de desarrollo de Django, como por los despliegues WSGI en producción. Expone una variable a nivel del módulo denominada ``application``. Los comandos ``runserver`` y ``runfcgi`` de Django encuentran esta aplicación por medio de la variable de configuración global ``WSGI_APPLICATION``.

 * Módulo ``config.settings``: Contiene las variables de configuración globales de la aplicación. Se compone de tres archivos:
 > * ``base.py`` contiene las variables base, que son comunes para todos los ambientes.
 > * ``local.py`` contiene las variables que permiten la ejecución local en ambientes de desarrollo.
 > * ``production.py`` contiene las variables para la ejecución de la aplicación en ambientes de producción.
 > * ``test.py`` contiene variables especiales para el *testing* de la aplicación, con la finalidad de acelerar la ejecución de las pruebas.

## 04. ./cride
En este directorio se encuentra el núcleo principal de la aplicación. Contiene los módulos (*apps*) que a su vez contienen las reglas de negocio que la aplicación debe cumplir, aquí es dónde se procesan los datos pasados a través de peticiones desde el frontend, integraciones, etc. Con esto en mente, la aplicación Shared Ride se compone de tres apps: __circles__, __rides__ y __users__; así como de un módulo de tareas asíncronas (__taskapp__), un directorio con la plantilla de correo electrónico (__templates__) y un módulo de utilidades (__utils__).

![](images/carpeta-cride.png)

### __App de Círculos (*circles*)__: Un círculo es un grupo privado en el cual los miembros toman y ofrecen viajes (*rides*). Para unirse a un círculo, los usuarios deben recibir un código de invitación único de un miembro ya existente.

![](images/circles.png)

 Esta app se compone de los siguientes módulos: 

> * ``circles.managers``: Contiene el gestor personalizado para los modelos de las invitaciones.
> * ``circles.migrations``: Contiene las migraciones de la app, para ser reflejadas en la base de datos.
> * ``circles.models``: Contiene la definición de los modelos ``Circle``, ``Invitation`` y ``Membership``.
> * ``circles.permissions``: Contiene la definición de los permisos necesarios para operar con círculos y membresías.
> * ``circles.serializers``: Contiene la definición de los serializadores relacionados con círculos y membresías.
> * ``circles.tests``: Contiene las pruebas unitarias de la app de círculos.
> * ``circles.views``: Contiene los *views* y *ViewSets* de la app de Círculos.
> * ``circles.admin``: Contiene la configuración del sitio de administración de Django para la app.
> * ``circles.apps``: Provee la configuración de la app de Círculos para su instalación dentro del proyecto principal.
> * ``circles.urls``: Provee la configuración de URLs para la app de Círculos.

### __App de Rides__: Un Ride es un viaje ofrecido por un usuario miembro de un círculo dentro del mismo.

![](images/rides.png)

 Esta app se compone de los siguientes módulos: 

> * ``rides.migrations``: Contiene las migraciones de la app, para ser reflejadas en la base de datos.
> * ``rides.models``: Contiene la definición de los modelos ``Ride`` y ``Rating``.
> * ``rides.permissions``: Contiene la definición de los permisos necesarios para operar con rides y puntuaciones.
> * ``rides.serializers``: Contiene la definición de los serializadores relacionados con rides y puntuaciones.
> * ``rides.views``: Contiene los *views* y *ViewSets* de la app de Rides.
> * ``rides.apps``: Provee la configuración de la app de Rides para su instalación dentro del proyecto principal.
> * ``rides.urls``: Provee la configuración de URLs para la app de Rides.

### __App de Usuarios__

![](images/users.png)

Esta app se compone de los siguientes módulos:

> * ``users.migrations``: Contiene las migraciones de la app, para ser reflejadas en la base de datos.
> * ``users.models``: Contiene la definición de los modelos ``User`` y ``Profile``.
> * ``users.permissions``: Contiene la definición de los permisos necesarios para operar con usuarios y perfiles.
> * ``users.serializers``: Contiene la definición de los serializadores relacionados con usuarios y perfiles.
> * ``users.views``: Contiene los *views* y *ViewSets* de la app de Rides.
> * ``users.apps``: Provee la configuración de la app de Usuarios para su instalación dentro del proyecto principal.
> * ``users.urls``: Provee la configuración de URLs para la app de Usuarios.

### __Módulo ``taskapp``__: Gestor de tareas asíncronas.

![](images/taskapp.png)

Este módulo contiene dos componentes: El archivo ``celery.py`` que inicializa la configuración de la cola de tareas Celery, y el archivo ``tasks.py``, que contiene las tareas que van a ser ejecutadas por la misma.

### __Módulo ``utils``__: Utilidades para la aplicación en general.

![](images/utils.png)

Este módulo contiene una sola definición de clase:

> * ``CRideModel``: Este es el modelo base de Shared Ride. Actúa como una clase base abstracta de la cual heredan todos los otros modelos de base de datos del proyecto. Esta clase hereda de ``django.db.models.Model`` y provee a todas las tablas de la base de datos con los atributos ``created`` y ``modified``.

## 05. ./requirements
En este directorio se encuentran los archivos con las dependencias a ser instaladas por ``pip`` en el momento de la creación de los contenedores de la aplicación.

## 06 ./*.*
Los otros archivos presentes en el directorio de la aplicación presentan funcionalidades diversas, a saber:

> * ``.dockerignore`` contiene estructuras de nombres de archivo y/o directorios que deben ser ignorados por Docker.
> * ``.editorconfig`` contiene variables de configuración para diversos editores de texto.
> * ``.gitignore`` contiene estructuras de nombres de archivo y/o directorios que deben ser ignorados por Git.
> * ``.pylintrc`` y ``setup.cfg`` contienen variables de configuración para Flake 8, el linter usado para el proyecto.
> * ``celerybeat-schedule`` y ``celerybeat.pid`` son archivos de metadatos generados por Celery.
> * ``circles.csv`` contiene datos para ser importados durante las pruebas de la aplicación.
> * ``CONTRIBUTORS.txt`` contiene el listado de las personas que contribuyeron con el desarrollo del proyecto.
> * ``LICENSE`` contiene la licencia del proyecto (MIT).
> * ``local.yml`` y ``production.yml`` son los archivos utilizados por docker-compose para construir y desplegar las imágenes del proyecto.
> * ``manage.py`` constituye el archivo de punto de entrada de los comandos de Django.
> * ``pytest.ini`` contiene variables de configuración para las pruebas del proyecto.
> * ``README.md`` contiene el Read Me del proyecto.