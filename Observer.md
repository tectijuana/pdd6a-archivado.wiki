## **Observer (patrón de diseño)**

Este patrón de diseño permite reaccionar a ciertas clases llamadas observadores sobre un evento determinado.
Es usado en programación para monitorear el estado de un objeto en un programa. Está relacionado con el principio de invocación implícita. La motivación principal de este patrón es su utilización como un sistema de detección de eventos en tiempo de ejecución. Es una característica muy interesante en términos del desarrollo de aplicaciones en tiempo real.



## **Se debe utilizar:**

* Un objeto necesita notificar a otros objetos cuando cambia su estado. La idea es encapsular estos aspectos en objetos diferentes permite variarlos y reutilizarlos independientemente.

* Cuando existe una relación de dependencia de uno a muchos que puede requerir que un objeto notifique a múltiples objetos que dependen de él cuando cambia su estado.


## **Diagrama UML**

![](https://lh5.googleusercontent.com/rhCz8rvvliohkvWEs75W0JYz6PHhucjaAxrF8bHLhX4G9dx96zSDh9SSuzEU-t2EEWst-qoL_INklDR6raOk9YbpkhPdfXktlyYI1Rj79-E48s7YyA)



**Subject:** conoce a sus observadores y ofrece la posibilidad de añadir y eliminar observadores. Posee un método llamado attach() y otro detach() que sirven para agregar o remover observadores en tiempo de ejecución.

**Observer:** define la interfaz que sirve para notificar a los observadores los cambios realizados en el Subject.

**SubjectConcreto:** almacena el estado que es objeto de interés de los observadores y envía un mensaje a sus observadores cuando su estado cambia.

**ObserverConcreto:** mantiene una referencia a un SubjectConcreto. Almacena el estado del Subject que le resulta de interés. Implementa la interfaz de actualización de Observer para mantener la consistencia entre los dos estados.




Cibergrafia: http://migranitodejava.blogspot.mx/2011/06/observer.html