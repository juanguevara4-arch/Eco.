# Eco

Un juego en NetLogo donde eres Luna, una murciélaga que cruza una cueva oscura usando solo el sonido.

## Historia

Bajo las montañas del Eje Cafetero hay una cueva muy grande que casi nadie conoce. Nadie ha hecho un mapa de ella. Allí vive una colonia de murciélagos que duerme en el Gran Salón, en lo más profundo.

**Luna** es una murciélaga joven que todavía está aprendiendo a usar el eco: un grito que nadie oye, pero que le muestra lo que hay a su alrededor. Una noche de tormenta salió a cazar. Mientras estaba afuera hubo un temblor y se tapó la entrada del Gran Salón. Toda la colonia quedó atrapada, también las crías. Luna se quedó sola, con hambre y en la oscuridad.

Para llegar hasta ellos tiene que cruzar toda la cueva, y no está vacía. Los **búhos** y las **serpientes** cazan murciélagos. Y el eco, que es lo único que la guía, también les avisa dónde está ella.

**Objetivo:** llegar al Gran Salón, encontrar a las crías y salir con ellas.

## Cómo jugar

1. Abrir `Eco.nlogo` en NetLogo (versión 6.x o superior).
2. Presionar `Iniciar` (es el `setup`) y luego `Jugar` (es el `go`; se deja activado). Al iniciar sale un mensaje con la historia.
3. Controles: botones de la interfaz o teclas.

| Tecla | Botón | Qué hace |
|---|---|---|
| W | Arriba | Mueve a Luna hacia arriba |
| A | Izq. | Mueve a Luna a la izquierda |
| S | Abajo | Mueve a Luna hacia abajo |
| D | Der. | Mueve a Luna a la derecha |
| E | Pulso de eco | Lanza una onda de sonido que ilumina lo que toca |

**Cómo funciona el eco:** la cueva está oscura. Al lanzar un pulso, una onda se agranda desde Luna y deja ver, por unos segundos, las paredes, los animales y los adornos que toca. Los pulsos son limitados: empiezas cada nivel con 10, 9, 8, 7 y 6 pulsos (del nivel 1 al 5) y cada insecto que te comes te da un pulso más (hasta 15).

**Monitores:** Nivel, Objetivo (cuánto llevas), Energía, Pulsos de eco, Zona (nombre del nivel) y Mensaje.

**Energía:** empieza en 120, y ese es también el máximo. Solo se gasta cuando Luna hace algo; si está quieta no gasta nada.

| Acción | Energía |
|---|---|
| Dar un paso | -1 (un poco más en los niveles altos, hasta -1,5) |
| Chocar con una pared | -8 |
| Cruzar agua | -3 extra |
| Lanzar un pulso de eco | -3 |

**Presas** (los animales que Luna se come para recuperar energía):

| Presa | Energía | Cómo se mueve |
|---|---|---|
| Mosquito | +8 | Rápido |
| Polilla | +14 | Normal |
| Cucaracha verde | +22 | Lento |

- **Cómo se gana:** junta lo que pide el nivel (insectos en los niveles 1 a 4 y crías en el nivel 5) y llega a la salida, un cuadro verde que parpadea y se ilumina cuando ya puedes salir. Al pasar un nivel sale un mensaje con la historia del siguiente. Cuando termina el nivel 5, Luna llega a la colonia y se acaba el juego.
- **Cómo se pierde:** si Luna se queda sin energía, o si un búho o una serpiente la toca. Si te toca un depredador pierdes de una. En los dos casos el mismo nivel empieza otra vez, con una cueva nueva y la energía llena.

## Niveles

Cada nivel tiene su zona, su decoración, sus enemigos y sus reglas. La cueva se genera al azar cada vez, y el juego se asegura de que siempre haya camino hasta la salida.

| Nivel | Zona | Qué hay que juntar | Búhos | Serpientes |
|---|---|---|---|---|
| 1 | Despertar | 3 insectos | 1 | 0 |
| 2 | El río oscuro | 5 insectos | 1 | 1 |
| 3 | Los búhos | 7 insectos | 2 | 1 |
| 4 | El derrumbe | 9 insectos | 2 | 2 |
| 5 | La colonia | 7 crías | 3 | 2 |

### Nivel 1 — Despertar

Luna despierta en la entrada, donde todavía llega la luz de la luna. Aquí aprende a usar el eco y a cazar para recuperar fuerzas. Hay cristales azules, rocas y estalactitas, y un solo búho que ronda sin perseguirla.

<img width="1147" height="548" alt="nivel1_Despertar" src="https://github.com/user-attachments/assets/5df5d79c-c682-4d8a-8fbc-b4cfe5265396" />

### Nivel 2 — El río oscuro

Un río cruza toda la cueva de arriba abajo, y para llegar al fondo hay que pasar por el agua, que gasta energía extra. Aparece la primera serpiente, y el búho ahora persigue a Luna si la ve cerca. Los hongos que brillan en turquesa ayudan a ver el camino.

<img width="1156" height="556" alt="nivel2_El_rio_oscuro" src="https://github.com/user-attachments/assets/a7db05a6-db90-44a0-a4f9-e4c4918aac6e" />


### Nivel 3 — Los búhos

Es el territorio de los búhos: hay nidos con huevos, huesos y plumas. Ahora hay dos búhos, que persiguen desde más lejos y **van hacia el lugar donde Luna lanzó su último eco**. Aquí hay que usar los pulsos con cuidado, porque el eco ayuda a ver pero también delata.

<img width="1150" height="558" alt="nivel3_Los_buhos" src="https://github.com/user-attachments/assets/16c6dd70-59af-4238-9d6b-097de2ac148d" />


### Nivel 4 — El derrumbe

La cueva está llena de escombros, vigas rotas y brasas. Hay más obstáculos, dos búhos y dos serpientes, y los insectos vuelan más rápido. Para compensar hay muchos más insectos en el mapa, y la mitad son cucarachas verdes, que dan más energía.

<img width="1142" height="557" alt="nivel4_El_derrumbe" src="https://github.com/user-attachments/assets/694f60dd-9aee-48ad-8d3f-ff7071bdd6c7" />


### Nivel 5 — La colonia

Por fin el Gran Salón, con murciélagos dormidos colgando de las paredes y flores de cueva. **Cambia el objetivo:** ya no se juntan insectos para abrir la salida, sino que hay que rescatar a **7 crías**, los murciélagos pequeños y rosados (en la imagen están marcados con flechas). Los insectos siguen en el mapa, pero solo sirven para recuperar energía y pulsos. Hay tres búhos y dos serpientes.

<img width="1150" height="560" alt="nivel5_La_colonia" src="https://github.com/user-attachments/assets/942ed79f-42e8-4f1e-8cc1-955d3c9b5018" />


## Creadores

| Nombre | Código | Correo UTP | Usuario GitHub |
| ------------ | ------ | ----------- | -------------- |
| Juan Camilo Guevara Peresz | 1091273512 | Juan.guevara4@utp.edu.co | juanguevara4-arch |
| Miguel Ángel Hurtado Cardona| 1089603591| angel .hurtado1@utp.edu.co |mhurtado6-spec |
