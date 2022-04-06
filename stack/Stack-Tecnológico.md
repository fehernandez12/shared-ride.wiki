# Stack tecnológico

 Es una lista de todos los servicios tecnológicos (lenguajes de programación, frameworks, librerías, etc.) utilizados para construir y desplegar la aplicación.

 Para caso específico de Shared Ride, utilizamos el siguiente stack tecnológico:
 
## Tecnologías Frontend
* React.JS
* React Native
* TypeScript
* Bootstrap (v.5.1)
* SASS

## Tecnologías Backend 
* Python 3.9
* Django
* Django REST Framework


## Tecnologias de base de datos 
* PostgreSQL

## Framework de desarrollo
* Django
* React Native

## Librerías especiales utilizadas
* Celery (Cola de tareas asíncronas)
* Redis (Message broker)
* PyJWT (Autenticación con JWT)
* Whitenoise (Gestión de archivos estáticos)
* django Anymail (Envío de correo electrónico)

## Herramientas de despliegue
* Gunicorn (Servidor Web)
* Docker (Virtualización por contenedores)
* Docker Compose (Ejecución de múltiples contenedores)

## Herramientas de desarrollo
* Visual Studio Code (https://code.visualstudio.com/download)
* Git (https://git-scm.com/downloads)

Al instalar Git por primera vez, se deben establecer las siguientes variables globales en línea de comandos:

> `$ git config --global user.name "John Doe"`

> `$ git config --global user.email johndoe@example.com`

## ¿Por qué Python y Django?
Django REST Framework fue escogido como la herramienta para construir el backend de la aplicación debido a su simplicidad, flexibilidad, calidad y cobertura para pruebas. Adicionalmente, su motor de serialización y sus clases genéricas para lógicas CRUD resultan en una gran optimización de los tiempos para el desarrollo.

## JavaScript, ¿por qué no se usa?
Con la finalidad de mantener una mayor calidad en el código del frontend de la aplicación, se optó por la utilización de
TypeScript, ya que el tipado estático reduce las posibilidades de error y hace que el código sea más legible, entendible
y fácil de mantener. Ya que TypeScript se compila directamente en JavaScript, esto no representa ninguna limitación ni
necesidad de dependencias adicionales para el despliegue de la aplicación.