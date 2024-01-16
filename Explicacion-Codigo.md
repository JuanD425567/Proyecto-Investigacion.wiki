#  Explicacion de codigo reactivo

## Observables
`Observable<Integer> observable1 = Observable.just(1, 2, 3);`

`Observable<Integer> observable2 = Observable.just(4, 5, 6);`

Lo que se hace en esta parte es crear 2 observables de tipo Int, con nombre "observable1" y "observable2" que generan valores
con el metodo .just(emite una secuencia específica de elementos y luego completa la emisión.) que genera los valores "(1,2,3) (4,5,6)"

## Concatenado
`Observable<Integer> concatenado = Observable.concat(observable1, observable2);`

Lo que se hace es declarar un observable "concatenado", donde usamos Observable.concat, para concatenar los valores de "observable1" y "observable2"

## Transformador Map
`Observable<String> transformador = concatenado.map(e -> "Transformado: " + e);`

Lo que se hace es crear un observable "transformador" que como valor usa el observable "concatenado" y usamos la funcion .map, para poder transformar
y agregar la palabra "Transformado" junto con cada valor.

## Suscribe

La suscripcion sirve como enlace entre el observador y el observado para poder relacionarlos.

`transformador.subscribe(
informacion -> System.out.println("Recibido: " + informacion),
error -> System.err.println("Se produjo un error: " + error.getMessage()),
() -> System.out.println("¡Completo!")
);`

A el observable "transformador" le aplicamos la funcion ".subscribe" donde 
creamos "informacion" que es una funcion lambda que su funcion es presentar en pantalla la palabra "Recibido" junto con cada valor
luego se crea "error" que Presenta en pantalla, la nota "Se produjo un error", junto con el mensaje de error gracias al "error.getMessage()"
luego se crea "()" que se utiliza para representar valores vacios, donde su unica funcion es presentar en pantalla "¡Completo!" cuando el proceso 
se complete.
