# Glosario de la aplicación

## Terminología general
### REST (Representational state transfer)
Definición de arquitectura que enfatiza la escalabilidad de las interacciones entre componentes, las interfaces uniformes, el despliegue independiente de componentes y la creación de arquitecturas que faciliten el cacheo de componentes para reducir la latencia, mejorar la seguridad y encapsular sistemas antiguos.

Consiste en una serie de guías y recomendaciones para la creación de APIs web que sean *stateless*. Es decir, el estado de una transacción no afecta el estado de las demás.

### Slug
Una etiqueta corta para un objeto, que contiene solamente números, letras, guiones bajos o guiones. Generalmente se utilizan en URLs. Por ejemplo, el slug de ``Shared Ride`` sería ``shared-ride``.

## Terminología específica
### Círculo
Los círculos son comunidades formadas por miembros de la aplicación, las cuales son cerradas (solo se pueden unir miembros nuevos con una invitación de un miembro existente).

### Invitación
Los usuarios se unen a los círculos mediante una invitación. Cada usuario tiene un número __limitado__ de invitaciones dentro de cada círculo.

### Ride
Dentro de los círculos, los miembros pueden __ofrecer__ o __sumarse__ a un viaje. Solo un número definido de usuarios se pueden sumar a un viaje.

### Calificación
Al finalizar el viaje, los usuarios __califican su experiencia__. Cada usuario tiene una __reputación__ general, la cual es pública a través de todos sus círculos.