**Patrón de diseño: Facade.**

* El patrón de diseño Facade simplifica la complejidad de un sistema mediante una interfaz más sencilla.

* Mejora el acceso a nuestro sistema logrando que otros sistemas o subsistemas usen un punto de acceso en común que reduce la complejidad, minimizando las interacciones y dependencias.

* Se trata de un patrón de diseño bastante útil en vista de que también desacopla los sistemas.
   De este modo el cliente se olvida de entender la complejidad que hay del otro lado del facade.

La fachada es una buena estrategia cuando requerimos interactuar con varios subsistemas para realizar una operación concreta ya que se necesita tener el conocimiento técnico y funcional para saber qué operaciones de cada subsistema tenemos que ejecutar y en qué orden, lo que puede resultar muy complicado cuando los sistemas empiezan a crecer demasiado.

**Usos:**

* Cuando se desea proporcionar una interfaz simple a un subsistema complejo.

* Cuando existen varias dependencias entre los clientes y las clases de implementación de una abstracción.

**Ventajas**

* Al separar al cliente de los componentes del subsistema, se reduce el número de objetos con los que el cliente trata, facilitando así el uso del subsistema.

* Se promueve un acoplamiento débil entre el subsistema y sus clientes, eliminando o reduciéndose las dependencias.

* No existen obstáculos para que las aplicaciones usen las clases del subsistema que necesiten. De esta forma podemos elegir entre facilidad de uso y generalidad.

**Inconvenientes**

* Como inconveniente, se tiene considerar el caso en que varios clientes necesiten acceder a subconjuntos diferentes de la funcionalidad que provee el sistema, podrían acabar usando sólo una pequeña parte de la fachada, por lo que sería conveniente utilizar varias fachadas más específicas en lugar de una única global.


> Diapositiva ( https://docs.google.com/presentation/d/1TguQWgW3eBgs-suDi-9knDKfuF4wuSGijJ7y2L6bb7c/edit#slide=id.p1 )
