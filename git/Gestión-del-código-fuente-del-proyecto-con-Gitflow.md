# Control de versiones
Para el control de versiones en la aplicación, usamos el sitema GIT, utilizando diferentes ramas según el flujo de trabajo de *Gitflow*. 

## ¿Qué es Gitflow y cómo se usa?
El flujo de trabajo de Gitflow es un diseño de flujo de trabajo de Git que define un modelo estricto de ramificación diseñado alrededor de la publicación del proyecto.

### Ramas de desarrollo y maestras
En lugar de una única rama maestra, este flujo de trabajo utiliza dos ramas para registrar el historial del proyecto. La rama maestra almacena el historial de publicación oficial y la rama de desarrollo sirve como rama de integración para nuevas funcionalidades. Conviene etiquetar todas las confirmaciones de la rama maestra con un número de versión.

![](images/figura-1.jpg)

La rama de desarrollo contendrá el historial completo del proyecto, mientras que la maestra contendrá una versión abreviada. Para empezar, los desarrolladores deberían clonar el repositorio central y crear una rama de seguimiento para desarrollo.

### Ramas de función
Cada nueva funcionalidad debe estar en su propia rama, que se puede enviar al repositorio central para copia de seguridad/colaboración. Sin embargo, en vez de ramificarse de la maestra, las ramas de función utilizan la de desarrollo como rama primaria. Cuando una función está completa, se vuelve a fusionar en la de desarrollo. Las funciones nunca deben interactuar directamente con la maestra.

![](images/figura-2.jpg)

Las ramas de función normalmente se crean a partir de la última rama de desarrollo.

### Ramas de publicación (release)

Una vez que el desarrollo ha adquirido suficientes funciones para una publicación (o se está acercando una fecha de publicación predeterminada), bifurcas una rama de versión a partir de una de desarrollo. Al crear esta rama, se inicia el siguiente ciclo de publicación, por lo que no pueden añadirse nuevas funciones tras este punto; solo las soluciones de errores, la generación de documentación y otras tareas orientadas a la publicación deben ir en esta rama. Una vez que esté lista para el lanzamiento, la rama de publicación se fusiona en la maestra y se etiqueta con un número de versión. Además, debería volver a fusionarse en la de desarrollo, que podría haber progresado desde que se inició la publicación.

![](images/figura-3.jpg)

Utilizar una rama específica para preparar publicaciones hace posible que un equipo perfeccione la publicación actual mientras otro equipo sigue trabajando en las funciones para la siguiente publicación. 

### Ramas de corrección

Las ramas de mantenimiento o "corrección" (hotfix) se utilizan para reparar rápidamente las publicaciones de producción. Las ramas de corrección son muy similares a las ramas de publicación y a las de función, salvo porque se basan en la maestra en vez de la de desarrollo. Es la única rama que debería bifurcarse directamente a partir de la maestra. Una vez que la solución esté completa, debería fusionarse en la maestra y la de desarrollo (o la rama de publicación actual), y la maestra debería etiquetarse con un número de versión actualizado.

![](images/figura-4.jpg)