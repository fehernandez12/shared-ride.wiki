# Arquitectura de Shared Ride
En el siguiente diagrama, se muestra en forma simplificada, el diseño de arquitectura de la aplicación Shared Ride.

Para la arquitectura de la aplicación se ha escogido el estilo de arquitectura __SOA__ (*Service-Oriented Architecture*). Por tanto, la aplicación:

* Es auto-contenida.
* Es una caja negra para sus consumidores.
* Representa una actividad de negocio con una finalidad específica.

La implementación de la aplicación se presenta como un *Web Service*, bajo el estándar RESTful HTTP. También se siguen los principios de la metodología [The Twelve-Factor App](https://12factor.net) y sus principios:

> * Codebase. Todo el código fuente se encuentra en un sistema de control de versiones.
> * Dependencias. La aplicación no depende de la existencia de ninguna dependencia en el sistema operativo anfitrión.
> * Configuración. La configuración de la aplicación se almacena en su entorno.
> * Backing services. Los servicios que utiliza la aplicación (bases de datos, cache, task queue, etc.) son recursos conectables.
> * Build, release, run. Las etapas de construcción y ejecución están __estrictamente__ separadas.
> * Procesos. La aplicación se ejecuta como una serie de procesos sin estado, que no comparten nada entre ellos.
> * Port-binding. Los procesos de la aplicación son auto-contenidos y exponen sus servicios a través de puertos específicos.
> * Concurrencia. La aplicación es completamente escalable de manera horizontal. Solo basta con levantar otro contenedor o instancia.
> * Desechabilidad. La aplicación se puede detener, y detener todos sus recursos, así como encenderlos. 
> * Paridad entre entornos. Los entornos de desarrollo y producción son lo más similar posible.
> * Logs. Los logs son hilos de eventos. La aplicación no realiza enrutamiento ni almacenamiento de su hilo de salida. No se escriben o manejan archivos de log, pues cada proceso escribe su propio hilo de eventos a ``stdout``.
> * Procesos administrativos. Las tareas adminitrativas no están en la app y se realizan de manera independiente.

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