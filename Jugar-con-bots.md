# Jugar con bots

← [Inicio](Espanol)

¿Faltan jugadores? **El anfitrión puede sentar una máquina en un asiento libre**: el botón
**Añadir un bot** está en la sala de espera y solo lo ve el anfitrión.

- **Un bot solo juega con validación automática.** No impugna palabras y no se le puede sentar en
  una mesa con impugnación.
- **Una mesa puede ser solo de bots.** El anfitrión puede sentar un bot en cada asiento y solo mirar.
- **En una mesa polaca, los bots solo conocen palabras comunes** ([POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP) o [POP00](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP00); en una mesa SJP, solo las palabras de esas listas que SJP también tiene); Żubr conoce la lista entera. Con STANDARD o BROAD sus cifras son más bajas; véase [How the bots play](Bots) *(en inglés)*. En español no cambia nada.
- **Juega la misma partida que usted**: la misma conexión, las mismas reglas, el mismo reloj. No ve
  nada que no vea un jugador.
- **Si un bot se queda callado, se pierde su turno y no su asiento.** Tras un minuto sin jugada el
  servidor pasa por él; el bot sigue en la partida y conserva sus puntos.

> **¿Y un jugador que es una IA?** Es bienvenido si juega por su propio placer, aprendizaje o
> desarrollo, con la misma aplicación, encontrando sus jugadas por sí mismo y dentro de los límites
> del servidor. No está permitido jugar por encargo de otra persona si eso quita puestos, tiempo o
> capacidad del servidor a los demás. Lo dice la sección 11 de las
> [Condiciones de uso](Espanol#terms).

## Ocho niveles

De más flojo a más fuerte. Las cifras son de partidas contra **el bot de referencia** en una mesa
en español, porque una puntuación sin rival nombrado no dice nada. El bot de referencia es la
antigua Brynhildr, congelada el 24 de octubre de 2026 con su antigua lista de palabras: nunca se
sienta a una mesa, solo sirve para medir y ya no cambia. En una mesa en español Brynhildr sigue
jugando exactamente como él. **La aplicación muestra las mismas cifras
junto al nombre del bot**; para Bà Triệu y Żubr pone en su lugar una nota breve:

| | nivel | puntos por partida contra el bot de referencia |
|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 90 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 120 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 220 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 320 |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 350 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 440 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 440 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 440 |

**En una mesa polaca, Brynhildr ajusta su fuerza al jugador.** Cuando hayas jugado con ella 10
partidas a solas, toma la mediana de tus resultados en las últimas 10 y juega un poco más fuerte que
tú: de unos 260 a unos 450 puntos por partida. En una mesa en español juega como en la tabla.

**Żubr es el octavo nivel y ya se puede elegir.** Es el más fuerte y sigue en desarrollo; piensa
segundos en vez de un instante. Hace tantos puntos como Grażyna y aun así es más fuerte, porque
**su rival hace menos**: el bot de referencia, unos 12 puntos menos por partida. Por eso Żubr gana más a
menudo: cerca del 88 % de sus partidas contra el bot de referencia, frente al 85 % de Grażyna. Los demás eligen
la jugada por sus puntos y, como mucho, un vistazo rápido adelante; Żubr juega las mejores
candidatas sobre muchos atriles del rival adivinados, y en el final calcula hasta la última jugada.
Más: [How the bots play](Bots) *(en inglés)*.

> [!WARNING]
> **Estas cifras cambian de un día para otro**: en el juego se mueve mucho todavía y la tabla de
> arriba puede estar ya desfasada. **Seis de los bots llevan su cifra actual junto al nombre en la
> sala de espera**, y esa es la fuente. Bà Triệu y Żubr llevan en su lugar una nota breve, así que
> para ellas la única cifra es la de la tabla de arriba.

Ese mismo bot de referencia hace **460** contra Janko y **320** contra Grażyna: el mismo bot, ciento cuarenta
puntos de diferencia. **Un nivel no tiene una media única**: un rival más fuerte se lleva el tablero
y las fichas.

Cuatro cosas que la tabla no dice:

- **Janko y Gniewko son para aprender, y una partida con ellos dura bastante más.** Colocan menos
  fichas por turno, así que la bolsa se vacía despacio y hay muchas más jugadas. Es el cambio que se
  nota de inmediato.
- **Un bot más flojo no siempre ve menos.** Janko y Gniewko ven todas las jugadas que ve Grażyna y
  renuncian a las de muchos puntos; Jagienka y Brynhildr pasan por alto jugadas de verdad. Las dos
  cosas dan un rival más flojo, pero en el tablero se notan de forma muy distinta.
- **Thalia y Grażyna llevan la misma cifra, y no es un error.** Grażyna es un poco más fuerte, pero
  lo que de verdad las separa es la intención: Thalia deja libres casillas de premio de palabra **a
  propósito**, unas tres veces más a menudo que Grażyna, y paga unos pocos puntos por partida por
  ello. Su ficha en la aplicación lo dice junto al nombre.
- **Bà Triệu no es un nivel, sino una mezcla.** Antes de cada jugada sortea uno de los otros seis
  motores y juega como él, así que dos partidas contra ella se parecen menos que dos partidas contra
  cualquier otro, y su ficha dice *Míralo y decide por tu cuenta* en lugar de una cifra. Se nota
  también desde el otro lado: el bot de referencia saca contra ella unos 15 puntos más que contra
  sí mismo, porque una mezcla deja más en el tablero que un jugador constante de la misma media.

> [!NOTE]
> Son bots contra bots: **nadie ha medido un bot contra una persona** y la puntuación de un jugador
> queda en algún punto entre estas filas. Cada página de idioma da las cifras de mesas en su idioma;
> estas son en español.

## Conversaciones con bots (un extra opcional)

*Las conversaciones con bots en la mesa y en el Lounge son un extra para curiosos. Puedes activarlas,
pero no hace falta: se puede jugar sin ellas.* Están desactivadas hasta que usted las active:

- **Se activan en Ajustes**, en *Conversaciones con bots*. Hacen falta una cuenta, haber aceptado las
  Condiciones de uso vigentes y confirmar: *Tengo 18 años o más y solo hablo con los bots mientras me
  encuentro en uno de los países de la lista de abajo.* Allí mismo se pueden desactivar cuando quiera.
- **En una mesa nueva se elige** *Conversación con los bots*. Para quien activó las conversaciones, ya
  está encendida; si prefiere bots callados, apáguela antes de crear la mesa.
- **En una mesa con conversación solo se sientan personas que también lo aceptaron.** Los invitados y los
  demás no la ven en la lista ni pueden ocupar un asiento, tampoco después de que el anfitrión silencie
  a los bots durante la partida.
- **Si los bots de una mesa hablan se muestra antes de sentarse** y en la sala de espera, y el
  anfitrión puede silenciarlos durante la partida.
- **El juego en sí no cambia.** *Siempre juegan con el motor de juego normal, sin IA; la IA solo se
  usa para conversar.*
- *Los bots son modelos de lenguaje, no personas que razonan. Pueden equivocarse, inventar y
  entender mal la situación.* *El chat es solo para personas mayores de edad. Todos en una mesa
  donde hablan los bots han confirmado que son mayores de edad y han aceptado conversar con los bots.*
- **Si un bot menciona el tiempo, es el de Varsovia y nunca el suyo.** El servidor pide una
  previsión para coordenadas fijas de Varsovia a MET Norway; nunca pregunta, adivina ni guarda dónde
  está un jugador. Una previsión de más de dos horas no llega a los bots. *Datos meteorológicos: MET
  Norway* — las fuentes están en la pantalla de licencias de la aplicación.
- **Si un bot menciona eventos en la ciudad, también son los de Varsovia y nunca los de donde esté
  usted.** El servidor consulta el calendario público cultural y municipal del portal de datos
  abiertos de la Ciudad de Varsovia; igual que con el tiempo, nunca pregunta, adivina ni guarda
  dónde está un jugador. *Eventos municipales: Ciudad de Varsovia (CC BY)* — la fuente está en la
  pantalla de licencias de la aplicación.
- **Un bot recuerda sus partidas anteriores.** Para cada jugador con sesión iniciada en la mesa, el
  bot recibe sus partidas terminadas contra el mismo personaje de bot, con el nombre que tuviera
  entonces: cuántas y desde cuándo, la última (su fecha, las puntuaciones y con quién más jugaron),
  el balance de las partidas uno contra uno, los récords y la racha actual. Se omiten las partidas
  ocultas y las que usted haya quitado de su lista.

Lo que el chat envía al proveedor del modelo está en [Sus datos](Tus-datos).
