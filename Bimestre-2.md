# ¿Qué es la Programación Funciona Reactiva?
Como su nombre indica, la programación funcional reactiva combina conceptos de programación funcional y programación reactiva para manejar de manera eficiente flujos de datos asíncronos y eventos en sistemas computacionales.

La Programación Funcional se centra en el uso de funciones como elementos fundamentales y trata los cálculos como evaluaciones de funciones matemáticas y evita el cambio de estado y las mutaciones de datos.

Por otro lado la programación reactiva se ocupa de flujos de datos y eventos. Además reacciona automáticamente a los cambios en los datos y propaga esos cambios a través del sistema.

# Programación Asíncrona
En la programación asíncrona, las operaciones pueden ocurrir independientemente y no bloquean el flujo de ejecución.
Permite realizar múltiples tareas simultáneamente sin esperar a que una tarea se complete antes de iniciar la siguiente.

# Programación Síncrona
En la programación síncrona, las operaciones se realizan de manera secuencial, una después de la otra.
Cada tarea debe esperar a que la tarea anterior se complete antes de comenzar.
Si una tarea bloquea el flujo de ejecución, todo el programa se detiene hasta que esa tarea se complete.
Es más fácil de entender y de depurar debido a su naturaleza secuencial.

# Ventajas de la Programación Funcional Reactiva
Reactividad y tiempo real: Ideal para sistemas que requieren respuestas instantáneas a eventos, como aplicaciones web en tiempo real.

Escalabilidad: Facilita la construcción de sistemas escalables que manejan eficientemente eventos concurrentes.

Composición funcional: Favorece la construcción modular y la composición de funciones pequeñas y reutilizables

Adaptabilidad a arquitecturas modernas: Adecuada para arquitecturas como microservicios y sistemas distribuidos.

# Desventajas de la Programación Funcional Reactiva
Curva de aprendizaje: Puede resultar desafiante para quienes son nuevos en conceptos funcionales.

Desempeño: En algunos casos, puede tener un impacto en el rendimiento.

Mayor uso de memoria: La inmutabilidad puede conducir a un mayor consumo de memoria.

Problemas de herramientas y ecosistemas: Algunos entornos pueden carecer de un soporte óptimo para la programación funcional reactiva

# Manifiesto Reactivo
El Manifiesto Reactivo, es un documento que articula los principios fundamentales de la programación reactiva. Fue propuesto por un grupo de expertos en desarrollo de software que compartían una visión común sobre cómo abordar los sistemas que deben ser altamente responsivos, resilientes y escalables. El Manifiesto Reactivo se publicó por primera vez en 2013 y ha influido en el diseño de sistemas en tiempo real y de alta concurrencia. Los principios clave de un sistema reactivo son:

Responsividad:

Los sistemas reactivos deben responder de manera rápida a las solicitudes, proporcionando tiempos de respuesta consistentemente bajos y una experiencia de usuario fluida.

Resilencia:

La resiliencia implica la capacidad del sistema para recuperarse de fallos y errores de manera rápida y eficiente, sin comprometer la integridad del sistema.

Elasticidad:

Los sistemas reactivos deben ser capaces de escalar horizontal y verticalmente para manejar tanto cargas de trabajo variables como inesperadas, permitiendo la asignación dinámica de recursos según sea necesario.

Orientado a Mensajes :

La comunicación entre componentes en un sistema reactivo se realiza mediante mensajes asincrónicos. Esto favorece la flexibilidad, el desacoplamiento y la capacidad de manejar flujos de datos y eventos de manera eficiente.

# Patrón Observador
Es un patrón de diseño de software que define una relación de uno a muchos objetos  muchos entre objetos, de modo que cuando un objeto cambia su estado, todos los objetos dependientes son notificados y actualizados automáticamente. Este patrón es útil para implementar la distribución de eventos y la propagación de cambios en un sistema.
El patón observador se compone de las siguientes claves:
Sujeto: Es el objeto que es observado. Mantiene una lista de sus observadores y proporciona métodos para agregar, eliminar y notificar a los observadores cuando su estado cambia.

Observador: Define una interfaz que los observadores deben implementar. Esta interfaz generalmente incluye un método de actualización que se llama cuando el sujeto cambia de estado. Los observadores registrados con el sujeto implementan esta interfaz.

Observadores Concretos: Son las clases concretas que implementan la interfaz del observador. Estas clases definen cómo deben reaccionar cuando se actualiza el estado del sujeto.

Sujeto Concreto: Es una implementación concreta del sujeto. Mantiene el estado que puede cambiar y notifica a los observadores cuando ocurre un cambio en ese estado.

# Frameworks Reactivos
A continuación  algunos frameworks populares para la programación reactiva en diferentes lenguajes de programación:

**ReactiveX:** es una librería que implementa el patrón Observable. Proporciona una interfaz común para trabajar con flujos de datos asincrónicos y eventos.

**Akka Streams:** proporciona una API para manipular flujos de datos de manera reactiva y asincrónica.

**Angular:** es un framework de desarrollo web desarrollado por Google. Utiliza el patrón de programación reactiva en su núcleo y proporciona funcionalidades como Observables para gestionar flujos de datos asíncronos.

# Operadores
En programación reactiva son funciones o métodos que se aplican a secuencias de datos para realizar diversas operaciones, como transformaciones, filtrados, combinaciones, entre otros.
Algunos operadores utilizados en programación reactiva son:

**map**: Transforma cada elemento de un flujo aplicando una función.
**filter**: Filtra los elementos de un flujo según una condición dada.
**zip**: Combina elementos de varios flujos en tuplas.
**flatMap**: Transforma cada elemento de un flujo en otro flujo y aplana los resultados.




