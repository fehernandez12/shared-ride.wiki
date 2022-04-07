# Modelado de la aplicación

## 1. Diagrama de clases del núcleo de la aplicación.
En este diagrama se explica la relación entre las diversas clases que intervienen en el core de la aplicación, las cuales se ven mapeadas en las entidades de base de datos.

 ![](images/diagrama-clases.png)

## 2. Modelo relacional.
Se evidencia el mapeo entre clases y tablas de base de datos.

 ![](images/modelo-relacional.png)

## 2.1 Modelo de usuarios
El modelo de usuarios de Shared Ride se compone de tres sub-modelos, a saber:
### Base
> * Email
> * Username
> * Número de teléfono
> * Nombre
> * Apellido

### Perfil
> * Usuario (PK)
> * Imagen
> * Biografía (about me)
> * Rides tomados (total)
> * Rides ofrecidos (total)

### Miembro
> * Usuario (PK), Perfil (PK)
> * Círculo (PK)
> * ¿Es administrador del círculo?
> * Invitaciones (usadas/restantes)
> * ¿Quién lo invitó?
> * Rides tomados (dentro del círculo)
> * Rides ofrecidos (dentro del círculo)

## 2.2 Modelo de círculos
El modelo de círculos de la aplicación comprende la interacción entre los modelos de __Círculo__ y de __Invitación__:

### Círculo
> * Nombre
> * Slug name
> * Acerca de
> * Imagen
> * Miembros
> * Rides tomados
> * Rides ofrecidos
> * ¿Es un círculo oficial?
> * ¿Es público?
> * ¿Tiene límite de miembros? ¿Cuál es?

### Invitación
> * Código
> * Círculo (PK)
> * ¿Quién invita?
> * ¿Quién la usó?
> * ¿Cuándo se usó?

## 2.3 Modelo de Rides
El modelo de rides comprende las entidades correspondientes a los __Rides__ y sus __Calificaciones__:

### Ride
> * ¿Quién lo ofreció?
> * ¿Dónde se ofreció? (Círculo)
> * ¿Cuándo? ¿Dónde?
> * Asientos disponibles
> * Comentarios adicionales
> * Calificación (promedio)
> * ¿Sigue activo?

### Calificación
> * Ride (PK)
> * Círculo (PK)
> * ¿Quién califica?
> * ¿A quién califica?
> * Calificación (1-5)

## 3. Diagrama de componentes.
Se evidencia la interacción entre los diferentes componentes de la aplicación.

 ![](images/diagrama-componentes.png)

