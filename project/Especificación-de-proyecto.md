# Especificaciones del proyecto

## Objetivo General
Desarrollar una aplicación nativa que permita la gestión de viajes en automóviles compartidos mediante la modalidad de [carpooling](https://www.infobae.com/2015/12/16/1776933-carpooling-que-es-y-como-funciona/).

## Objetivos Específicos
> * Identificar los datos que se requiere recopilar sobre los usuarios, viajes, círculos, etc., así como la estructura sobre la cual se van a manejar.
> * Determinar el diseño y arquitectura de la aplicación mediante metodologías y patrones de diseño de software.
> * Implementar el prototipo funcional (*Minimum Viable Product*) para la aplicación, utilizando las metodologeias, fameworks o librerías elegidos para su implementación.
> * Realizar testing a la aplicación mediante pruebas unitarias incluidas en el código fuente.

## Requerimientos Funcionales
> * El sistema debe permitir crear círculos que serán las comunidades que participarán en el proceso de carpooling.
> * El sistema solo puede permitir el ingreso de usuarios dentro de los círculos con un código de invitación único generado por un miembro ya existente.
> * El sistema debe permitir el registro usuarios sin que estar vinculado a un círculo específico.
> * El sistema debe realizar el envío automático de un correo de verificación en el momento en que se crea una cuenta nueva.
> * El sistema debe verificar las cuentas creadas utilizando un token único para cada cuenta.
> * El sistema debe permitir que los usuarios visualicen la información de sus perfiles.
> * El sistema debe permitir que los usuarios actualicen la información de sus perfiles.
> * El sistema debe mostrar la calificación de cada uno de los usuarios con base a la interacción con círculos y rides realizados.
> * Los usuarios deben registrarse en el sistema para acceder a cualquier módulo que se encuentre en la aplicación.
> * El sistema debe poder listar los rides realizados y guardados.

## Requerimientos no Funcionales
> * Para el desarrollo de la aplicación se hará uso de una base de datos relacional.
> * El sistema debe presentará una interfaz sencilla para que sea de fácil manejo para los usuarios.
> * El sistema debe tener una disponibilidad continua con un nivel de servicio para los usuarios de 24 horas, los siete días de la semana.
> * El backend de la aplicación contará con autenticación por medio de JWT, y con autenticación con password para los usuarios.
> * El sistema deberá ser fácilmente escalable, con el fin de poder hacer crecer la aplicación a futuro e incorporar nuevas funcionalidades.
> * El sistema debe funcionar en todos los navegadores web modernos.
> * El sistema debe disponer de una buena documentación que permita realizar operaciones de mantenimiento con el menor esfuerzo posible.
> * La aplicación móvil deberá garantizar un buen manejo en cuanto al acceso concurrente de usuarios, por lo que deberá contar con una arquitectura de servidor que permita la ampliación de los recursos de cómputo con base a la cantidad de usuarios realizando peticiones al servidor.
> * La aplicación web debe ser responsive y la nativa debe estar enfocada a sistemas operativos Android y iOS.

## Casos de uso
### Módulo de usuarios
![](images/casos-usuarios.png)