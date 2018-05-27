# Usuario
**Rutas:**
* **Route /login/{usuario}/{password}:** Se encarga de comprobar si el usuario y password son correctos.

***
# Ruleta
* **Route /creditos/{token}:** Obtención de los creditos del usuario.
* **Route /entrar_room/{id_ruleta}/{token}:** Comprobación de que en la sala cabe alguno mas, si es así el usuario podrá entrar.
* **Route /obtener_apuestas/{id_ruleta}:** Se obtienen todas las apuestas de la ronda actual de la ruleta.
* **Route /numero_random/{id_partida}:** Genera un numero aleatorio para obtener el numero que sera premiado en esa partida y esa ronda.
* **Route /creditos/{token}:** Obtención de los creditos del usuario.
* **Route /apostar/{id_partida}/{token}/{valor}/{tipo}/{creditos}:** Crea la apuesta en la ronda actual de la partida.
* **Route /salas_ruleta:** Devuelve todas las salas con su información especifica.
* **Route /printar_apuestas/{id_partida}:** Envia todas las apuestas que hay en ese momento en la partida y ronda actual.
* **Route /color_usuario/{id_partida}:** Devuelve un listado de todos los usuarios con el id y color.
* **Route /ultimos_diez_numeros/{id_partida}:** Envia los ultimos 10 numeros premiados de esa partida.
* **Route /ganancias/{id_partida}/{numeroGanador}:** Calculo de las ganancias una vez el numero ha salido.

***
# Black Jack
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
* **Route :** 
