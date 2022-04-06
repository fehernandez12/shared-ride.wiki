# Arquitectura de Shared Ride
En el siguiente diagrama, se muestra en forma simplificada, el diseño de arquitectura de la aplicación Shared Ride.

![](images/diagrama-arquitectura.png)

A continuación se describen cada uno de los contenedores que se muestran en la figura anterior:

## Servicios
En este contenedor residen los servicios de la aplicación. Se entiende por servicio una API REST que gestiona los datos de la aplicación y contiene los m´ttodos de lógica de negocio necesarios para la operación. Así mismo, contiene uno más gestores de bases de datos (PostgreSQL) que se encargan de almacenar los datos gestionados. Cada uno de estos componentes se encuentra desplegado en un contenedor independiente, para facilitar la escalabilidad de la aplicación.

## Cola de mensajes
En este contenedor reside la cola de mensajes Celery y el message broker Redis, para la gestión de tareas asíncronas.

## Routing/TSL
En este contenedor se emplea el servicio Route 53 para lograr el correcto enrutamiento interno de las peticiones realizadas por la aplicación, las cuales son enviadas a través de un Gateway hacia el backend.

## Frontend
También denominada *Capa de Presentación* en modelos de arquitectura por capas. En esta capa se contiene el CDN que distribuye contenidos estáticos y el frontend de la aplicación. 