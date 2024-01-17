#  Explicacion de codigo reactivo

## Observables

***

![Screenshot 2024-01-16 145751](https://github.com/JuanD425567/Proyecto-Investigacion/assets/115765197/35e77435-7b1d-4808-8ed6-39f40b0ea5e3)

Lo que se hace en esta parte es crear 2 observables de tipo Int, con nombre "observable1" y "observable2" que generan valores
con el metodo `.just`(emite una secuencia específica de elementos y luego completa la emisión.) que genera los valores "(1,2,3) (4,5,6)"

## Concatenado

***

![Screenshot 2024-01-16 145859](https://github.com/JuanD425567/Proyecto-Investigacion/assets/115765197/35ee3c3f-1277-4d66-bced-ccb7d54f1abb)

Lo que se hace es declarar un observable "concatenado", donde usamos `Observable.concat`, para concatenar los valores de "observable1" y "observable2"

## Transformador Map

***

![Screenshot 2024-01-16 145937](https://github.com/JuanD425567/Proyecto-Investigacion/assets/115765197/0c91fe9f-2220-4741-8794-1b768dc01eb9)


Lo que se hace es crear un observable "transformador" que como valor usa el observable "concatenado" y usamos la funcion `.map`, para poder transformar
y agregar la palabra "Transformado" junto con cada valor.

## Suscribe

***

La suscripcion sirve como enlace entre el observador y el observado para poder relacionarlos.

![Screenshot 2024-01-16 150522](https://github.com/JuanD425567/Proyecto-Investigacion/assets/115765197/969a785b-0fa1-4960-8d92-fcc709719bdf)



A el observable "transformador" le aplicamos la funcion "`.subscribe`" donde 
creamos "informacion" que es una funcion lambda que su funcion es presentar en pantalla la palabra "Recibido" junto con cada valor

luego se crea "error" que Presenta en pantalla, la nota "Se produjo un error", junto con el mensaje de error gracias al "`error.getMessage()`"

luego se crea "()" que se utiliza para representar valores vacios, donde su unica funcion es presentar en pantalla "¡Completo!" cuando el proceso 
se complete.
