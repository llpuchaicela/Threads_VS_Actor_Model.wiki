Para aprovechar :+1: los actores de Akka, :shipit: se debe agregar la siguiente dependencia de Maven Central: 


```
1 <dependency> 
2    <groupId>com.typesafe.akka</groupId>
3    <artifactId>akka-actor_2.12</artifactId>
4    <version>2.5.11</version>
5 </dependency>`

```

#### Para la creación de un actor se definirá de la siguiente manera  con un ActorSystem con la configuración predeterminada y un nombre personalizado:

`1 ActorSystem system = ActorSystem.create("test-system");`

- [ ] El **actor guardián raíz** que tiene la dirección "/" que, como indica el nombre, representa la raíz de la jerarquía del sistema actor
- [ ] El **actor guardián del usuario** que tiene la dirección “/usuario”. Este será el padre de todos los actores que definamos.
- [ ] El **actor guardián del sistema** tiene la dirección “/sistema”. Este será el padre de todos los actores definidos internamente por el sistema Akka
Cualquier actor de Akka extenderá la clase abstracta AbstractActor e implementara el metodo createReceive() para manejar los mensajes entrantes de otros actores:

```
1 public class ActorMulti extends AbstractActor {
2    public Receive createReceive() {
3        return receiveBuilder().build();
4    }
5}
```
Este es el actor más basico que podemos crear. Puede recibir mensajes de otros actores y los descartará porque no hay patrones de mensajes coincidentes definidos en ReceiverBuilder. Hablaremos sobre la coincidencia de patrones de mensajes mas adelante en este articulo.

#### **Una vez creado el primer actor, se debe incluir en ActorSystem:**

```
1  ActorRef resu = actorPadre.actorOf(ActorMulti.props), "ActorHijo" +i +j );
```
