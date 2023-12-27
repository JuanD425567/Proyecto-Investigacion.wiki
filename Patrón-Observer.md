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

## Desventajas