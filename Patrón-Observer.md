### Patrón Observer

## ¿Que es?
El  patrón observer tiene como objetivo el definir una relación uno a muchos entre objetos, de manera que cuando un objeto cambia su estado, todos los objetos dependientes son notificados y actualizados de manera automática, este patrón de diseño de software se compone de 4 roles principales.
1.	**Sujeto**: El sujeto es el objeto observado, el cual contiene una lista de los observadores y proporciona los métodos para agregar, eliminar y notificar a los observadores.
2.	**Observador**: Este representa la interfaz de los objetos observadores, estos objetos al ser notificados cuando cambia el estado del Sujeto, suelen contener métodos de actualización que son llamados cuando se produce dicho cambio.
3.	**Observador Concreto**: Cada observador concreto debe mantener una referencia al sujeto que está observando para que pueda recibir las notificaciones. 
4.	**Sujeto Concreto**: Es una implementación especifica de la interfaz del Sujeto, puede heredar métodos para manejar los observadores y también tiene métodos para manejar su propio estado, cuando este estado cambia notificara a sus observadores.

## ¿Cuál es su utilidad?

La utilidad del patrón observer está en que se utiliza comúnmente en situaciones en las que un cambio en el estado de un objeto debe provocar cambios en otros objetos sin conocer explícitamente quiénes son esos objetos. Esto promueve un bajo acoplamiento entre los sujetos y los observadores, ya que pueden evolucionar de forma independiente.
## Ventajas
La principal ventaja es que proporciona un diseño ligeramente acoplado entre los objetos que interactúan. Esto quiere decir que los objetos no conocen mucho del otro. El observado sólo conoce la interfaz que implementan los observadores, para agregar o quitar observadores no hay que modificar al observado y ambas clases pueden utilizarse de manera independiente (observado y observador).

**Desacoplamiento: ** Permite un bajo acoplamiento entre los sujetos (objetos observados) y los observadores, ya que los observadores no necesitan conocer la implementación interna del sujeto.

**Extensibilidad:** Facilita la adición de nuevos observadores sin modificar el sujeto. Esto hace que el sistema sea más fácil de extender y mantener.

**Notificación Automática:** Proporciona una forma eficiente de notificar a múltiples objetos sobre cambios en un objeto, asegurando que todos los observadores sean actualizados de manera automática.

**Reutilización de Código:** Al separar el sujeto y los observadores, se promueve la reutilización de código. Puedes reutilizar tanto sujetos como observadores en diferentes contextos.

## Desventajas

 La fuga de memoria es gran y capaz que única desventaja. Esto se debe a que para agregar o quitar observadores se tiene que hacer de manera explícita. Aunque no se utilicen más los observadores sigue quedando la referencia para notificarlo y esto hace que el recolector de basura no lo elimine.

**Posible Sobrecarga: ** En casos simples, implementar el patrón Observer puede parecer excesivo y llevar a una sobrecarga de clases e interfaces.
Actualizaciones Ineficientes: Si hay muchos observadores y el sujeto realiza actualizaciones frecuentes, puede llevar a un rendimiento ineficiente debido a la notificación y actualización de múltiples observadores.

**Complejidad Potencial:** En algunos casos, la estructura de observadores y sujetos puede volverse compleja, especialmente si hay una jerarquía de observadores.

**Posible Problema de Sincronización:** En entornos concurrentes, se debe tener cuidado con la sincronización para evitar problemas cuando múltiples observadores intentan acceder o modificar el sujeto al mismo tiempo.

**Dificultad para Depurar:** Puede ser más difícil de depurar debido a la relación indirecta entre sujetos y observadores. Identificar quién causó un cambio puede no ser tan evidente.
