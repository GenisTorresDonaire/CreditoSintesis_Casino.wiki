# Bienvenidos a nuestro repositorio del Crédito de Síntesis!!
Nuestro grupo esta formado: Genís Torres y Jonatan Pizzaro.

### Pantalla Inicial:
En la pantalla inicial nos encontramos con la posibilidad de elegir una de las dos modalidades, ruleta o bien Black Jack. Además de poder acceder a ver tus datos e ir a una tienda para canjear tus puntos en objetos.

### Black Jack:
En la modalidad de blackjack jugaremos contra la maquina, también contará con un ranking.

* **Instrucciones:**
En esta modalidad se juega con una baraja inglesa de 52 cartas sin los comodines. Cada jugador empieza con dos cartas que solamente las puede ver tu, en el caso de que ya sean 21 ganas automaticamente. De no ser así, consta de ir pidiendo cartas hasta que creas que estas lo suficientemente cerca del 21 como para ganar, ya que si algun adversario o la maquina se acerca mas o llega a 21 te ganará. 
Existen dos botones, fundamentales para jugar a esta modalidad:
* Hit: Pides una carta más.
* Stand: Te plantas con las cartas que tienes.
* Double: Doblas tu puja plantandote automaticamente, y obtienes una carta.

**Reglas:** 
* Si te pasas del 21, pierdes tu apuesta. (?) 
* El jugador que se haya plantado más cerca del 21 o en el 21 gana (la maquina tambien juega).

### Ruleta:
En la modalidad de la ruleta, veríamos la ruleta donde van saliendo el color ganador. Además también podríamos observar cuanto porcentaje o número de personas ha votado cada color, y el bote seria repartido entre todos los ganadores.
**Reglas:** 
* Apuestas a linea, calle, esquina o semipleno, no son permitidos.
* Solo se podrá apostar antes de que se acabe el tiempo, una vez acabado el tiempo, la ruleta empieza a girar .

### Tienda:
- Una vez tienen suficientes créditos de juego, podrán gastarlo en pequeños obsequios u objetos en la tienda, en un principio visuales solamente.









### Especificaciones:
- Crear sistema de login y registro.
- Crear base de datos.
- Crear un sistema con token.
- Crear un sistema de puntaje. (Dependiendo de que modalidad se ganara más o menos, ya que en la ruleta se reparte entre los ganadores)
- Implementar un sistema de compra, con los puntos.
- Pantalla de la ruleta, donde seguramente implementaremos socket IO, o bien se mostrara al final de cada turno cuanta gente ha votado cada color.
- Pantalla de blackjack , el ranking con los usuarios que mas puntos se han llevado en esa tirada.