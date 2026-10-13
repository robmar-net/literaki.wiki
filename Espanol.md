# Literaki

🛠️ **[Cómo lo hacemos](How-we-build)** — cómo se construye esta aplicación, con agentes de IA *(página en inglés)*

> [!WARNING]
> **Proyecto en construcción.** Literaki todavía se está haciendo: algo puede fallar y
> el aspecto cambiará. Disculpe las molestias — y gracias por la paciencia.

Un juego de palabras cruzadas en el que la bonificación la lleva el **color de la casilla, no la
letra** — y lo que cuenta es que el color de su ficha **coincida** con el de la casilla. De dos a
cuatro jugadores, reloj de ajedrez y cuatro idiomas jugables. **Sin registro.**

### ▶ [Jugar](https://literakilounge.com)

![Página de inicio](images/home-es.png)

## Cómo empezar

1. Abra **[literakilounge.com](https://literakilounge.com)** y pulse **Mesa nueva** (en el teléfono: en la pestaña **Mesas**).
2. Prepárela. Cada opción se explica sola en la pantalla, y el formulario se abre donde lo dejó su
   mesa anterior.

   - **Idioma**: a lo que juega *este servidor*, que el cliente le pregunta en vez de decidirlo por
     su cuenta: hoy polski, english, español y українська. Debajo de la lista aparece el
     **diccionario** de ese idioma: no es una elección aparte, porque cada idioma tiene exactamente uno.
   - **Nombre de la mesa**: *Opcional: aparece en las listas y durante la partida.* Un contador junto
     al campo indica cuántos de sus 32 caracteres se han usado.
   - **Sitios**: dos, tres o cuatro.
   - **Reloj**: *Rápido*, *Una hora*, *Por correspondencia*, *De tres días*, *De una semana*,
     *Sin reloj* o *Personalizado*, en ese orden, con su presupuesto escrito al lado. Debajo de la
     lista, una frase dice qué significa el elegido, por ejemplo *1 h para toda la partida, por
     jugador.* *De tres días* y *De una semana* dan a cada jugador 3 o 7 días para toda
     la partida, pero cada jugada también tiene su límite de tiempo: quien no lo haga pierde por
     tiempo, exactamente como cuando se agota el presupuesto. En su propio turno, el reloj cuenta
     hacia ese límite siempre que llegue antes que el final de todo el presupuesto.
     *Personalizado* son minutos enteros, de un minuto a veinticuatro horas.
   - **Comprobación de palabras**: *Validación automática* o *Impugnación*. Lo que cada una le hace a
     la partida está en la [página de reglas](Reglas#checking).
   - **Su nombre**, que no aparece si ha iniciado sesión: juega con su nombre de acceso.

3. **Quién puede unirse.** *Solo por invitación*: la mesa no está en ninguna lista, usted envía el
   enlace o un código de seis caracteres y empieza la partida usted mismo. *Abierta a cualquiera*:
   la mesa aparece en la página de inicio y la partida empieza sola al llenarse.
4. **Quién puede mirar**, que es una pregunta distinta de la anterior y va sobre la *partida*, no
   sobre la sala. *Cualquiera puede mirar*: al empezar, la partida está en la página de inicio y
   cualquiera puede abrirla. *Solo los jugadores de la mesa* la convierte en una **partida oculta**:
   no está en ninguna lista, el servidor rechaza a quien no tenga un asiento en ella, y la página de
   inicio solo indica **cuántas** partidas así están en curso. La sala de espera lo repite antes de
   la primera ficha: *Nadie de fuera podrá ver esta partida.*
5. **Crear la mesa** y aterriza directamente en la sala de espera, con el enlace, el código y
   **Copiar el enlace** a mano.

**Qué vía usar.** Si sabe que la persona tiene una cuenta aquí, **invítela por su nombre**: en la
sala de espera el anfitrión que haya iniciado sesión tiene el campo **Invitar a un jugador**
—escriba el nombre, elíjalo de la lista e invite—, y no hace falta nada fuera de la aplicación. Si
no lo sabe, siguen siendo mejores el **enlace** o el **código de seis caracteres**, porque un nombre
que aquí no nombra a nadie no llega a nadie. En ningún caso se reserva asiento: la invitación
aparece en **Invitaciones**, en su página de inicio, y **entra solo cuando acepta**.

![Preparando una mesa](images/create-es.png)

**No necesita una cuenta**; con una, sus partidas le acompañan en otro dispositivo.

La página de inicio muestra las partidas en curso —puede **verlas** sin sentarse— y las mesas que
esperan jugadores; ambas listas están plegadas y se abren por su encabezado, que lleva un
recuento.

En la esquina superior derecha de la página de inicio hay un **engranaje**, el mismo que en la
pantalla del tablero, y detrás está todo lo que concierne a este navegador: el **idioma de la
interfaz**, el **aspecto del tablero**, el interruptor de **Notificaciones** —el navegador le
avisará cuando sea su turno, cuando alguien se siente, cuando alguien le invite a una partida,
cuando empiece una partida y cuando caiga un reloj— y **Cuenta**: iniciar sesión, registrarse,
recuperar la contraseña y su foto.

📖 **[Reglas](Reglas)** — colores, multiplicadores, bingo, cambios y final de la partida.

## La pantalla de juego

![Una partida en curso](images/game-es.png)

Tres zonas: la **fila sobre el tablero**, el **tablero con su atril y los botones debajo**, y la
**columna junto al tablero**. En el teléfono no hay segunda columna.

### La fila sobre el tablero

**Le acompaña al bajar por la página**, y solo en esta pantalla: la página es más alta que la ventana
de un teléfono, así que una fila fijada arriba desaparecería justo cuando usted llega al atril.

- **la casa** (*Página de inicio*) — la salida, y no cuesta nada: la mesa se queda y la página de inicio la
  lista.
- **‹** y **›** — *Partida anterior* y *Partida siguiente*: un paso a otra de sus partidas sin volver
  a la página de inicio. Solo se dibujan cuando hay otra a la que pasar; con una cuenta son las que
  el servidor sigue considerando suyas, así que una partida dejada en otro dispositivo también está
  en el círculo.
- **el engranaje** (*Ajustes*) — el mismo que en la página de inicio.
- **el marcador**, en el otro extremo de la fila — la sección de abajo.

### Marcadores: varias ideas para una jugada

El tablero sostiene una sola disposición a la vez, así que mirar una segunda idea obliga a deshacer
la primera. **Un marcador es la manera de no perderla**: ponga una jugada, guárdela con una
pulsación, ponga la siguiente — y luego vuelva a la que salió mejor, y solo entonces confirme.

Al pulsar la marca **la jugada se recuerda sin jugarse**. Su turno queda intacto, a la mesa no se le
dice nada y a los demás jugadores no les llega nada de ella. La marca es una **cinta hueca**
mientras la jugada que tiene delante no es una de las guardadas, y **azul marino llena** cuando lo
es — el mismo azul con el que el análisis dice *esta es la que usted eligió*. Debajo pone *Recordar
esta jugada*.

- Las jugadas están junto al tablero bajo **Marcadores de este turno**, con cuántas hay; el
  encabezado es además la manera de plegarlas.
- Cada fila lleva **la palabra más larga que forma la jugada**, **la casilla donde empieza esa
  palabra** y **cuánto sumaría** — contado sobre el tablero tal como está ahora, no la cifra que
  mostraba el botón al pulsar.
- Las filas van **de mejor a peor**, y no en el orden en que las guardó.
- **Pulse una fila y esa jugada vuelve al tablero.** Cuando no puede, la fila lo dice antes de que
  usted pulse: *Las casillas de esta jugada ya no están libres.* o *Ya no tienes en el atril las
  fichas de esta jugada.*
- **Diez por turno** es el techo: *Diez marcadores por turno es el máximo.*
- La lista **se va con el turno**, igual que las fichas que había puesto. Los marcadores en sí se
  quedan con la partida: en este navegador y en el servidor, para que otro dispositivo los encuentre.
- 🔴 **Un marcador es solo suyo.** Es una jugada sobre su propio atril, así que diría lo que tiene;
  nadie más en la mesa puede leerlo.

**Y después de la partida dan una cosa más.** En **Análisis de la partida** cada turno suyo se abre
a las mejores jugadas que el motor encontró en esa posición — por *Puntos* o por *Estrategia*, como
prefiera. Una jugada que había marcado aparece señalada en esa lista: **Tu marcador**.

![Un marcador entre los diez](images/review-es.png)

Y un marcador que la lista no recoge no desaparece en silencio. Bajo los diez está **Marcadores que
no están entre los diez**, y cada uno dice cuál de las cuatro cosas pasó, porque no significan lo
mismo:

- *Peor que los diez.*
- *La búsqueda no llegó tan lejos — no está entre los encontrados.* La búsqueda tiene un presupuesto
  y un tablero cargado puede agotarlo; lo que vuelve es entonces lo mejor de lo encontrado, no lo
  mejor que había.
- *No es una palabra del diccionario del análisis.*
- *Este turno nunca se jugó.*

### Los botones debajo del tablero

En una pantalla estrecha **seis de los siete botones son solo signos, sin rótulo**: las palabras
aparecen junto a ellos únicamente en una ventana ancha. La excepción es el botón verde
**Confirmar**, que siempre lleva su texto. De ahí esta lista.

![Los botones debajo del tablero](images/actions-es.png)

En este orden, de izquierda a derecha:

| | qué hace |
|---|---|
| **Confirmar** | juega la palabra que ha compuesto. ⚠️ **El rótulo no siempre es ese verbo**: cuando la disposición no es una jugada válida, el botón dice *Jugada no válida*, y cuando alguna de las palabras no está en el diccionario — *No es una palabra:*, y la nombra. Cuando todo está bien, muestra los puntos. |
| **⚑ Impugnar** | impugna la palabra del jugador anterior. Es el único dibujado con contorno en vez de relleno, y solo funciona con [comprobación de palabras](Reglas#checking) |
| **⇄ Cambiar** | cambia fichas. Las que va a entregar se señalan **en el atril**, no colocándolas en el tablero. Mientras se envía, el botón muestra **…** |
| **⚐ Abandonar** | abandona esta partida. Quien abandona no puede ganarla, aunque vaya por delante; véanse las [reglas](Reglas) |
| **⇥ Pasar** | cede el turno sin jugar |
| **↺ Retirar** | quita del tablero **toda la disposición de una vez** — véase abajo |
| **⚄ Barajar** | reordena su atril al azar. **No es una jugada**: no cuesta turno y funciona también cuando no es su turno |

> [!NOTE]
> **Cinco de ellos preguntan antes de enviar nada**: Confirmar, Impugnar, Cambiar, Abandonar y Pasar.
> **Retirar, Devolver y Barajar no preguntan nada**, porque no envían nada: solo cambian lo que
> usted tiene delante, y siempre puede deshacerlo.

#### Quitar letras del tablero: Retirar y Devolver

Una ficha puesta en el tablero —mientras no confirme la jugada— se quita de tres maneras:

- **tóquela** (o haga clic) y vuelve al atril. ⚠️ Una excepción: tocar un **comodín** vuelve a
  preguntar por su letra en lugar de retirarlo, porque cambiar la letra declarada es más frecuente
  que renunciar a ella. Para retirar un comodín, arrástrelo al atril;
- **arrástrela** de vuelta al atril, o a otra casilla si solo quiere moverla;
- **pulse ↺ Retirar**, y eso quita **todo de una vez**, la disposición entera.

**Tras retirar, ese mismo botón se convierte en ↻ Devolver**, y con una pulsación repone exactamente
lo que acaba de quitar:

![El botón después de retirar](images/restore-es.png)

La oferta de devolver desaparece cuando **coloca otra ficha** o cuando **alguien en la mesa hace una
jugada**, porque entonces el tablero ya no es aquel sobre el que se pusieron esas fichas.

⚠️ **Nada de esto alcanza a las fichas ya jugadas.** Solo se puede retirar la disposición propia sin
confirmar; una jugada confirmada no la retira nadie.

### El teclado

Bajo los botones hay una fila con los nombres de las teclas, y la ve todo el que tiene sitio en la
mesa: **↑↓←→** *mueve el cursor*, **A–Z** *coloca una ficha*, **Mayús + letra** *coloca un comodín*,
**Espacio** *cambia la dirección* — la fila dice hacia dónde va ahora, *horizontal →* o *vertical ↓*
— **Intro** *confirma la jugada*, **Retroceso** *retira la última ficha*, **Esc** *retira toda la
jugada*. Una jugada entera se puede hacer sin puntero.

### La columna junto al tablero

- **Marcadores de este turno** — solo cuando hay alguno, y por encima de todo lo demás.
- **Jugadores** — todos los de la mesa: el nombre, **usted** junto al suyo, los puntos y el tiempo
  que queda cuando la mesa tiene reloj. Una marca indica de quién es el turno, y bajo la lista está
  la **Última jugada**: de quién fue, qué palabras formó y cuánto dio. Las fotos, cuando las hay,
  también están aquí.
- **Vista previa de la jugada** — mientras hay fichas en el tablero: cada palabra que forma la
  jugada, letra a letra, con las primas y el total. Antes de poner nada: *Ponga fichas en el tablero
  para ver cuánto suman.*
- **Restantes** abre las fichas que nadie ha visto todavía — *Todas las fichas, menos el tablero y
  su atril.* Debajo, el **Desarrollo de la partida** y el **Compromiso de este reparto**, que abre
  el resumen que el servidor publicó antes de repartir una sola ficha — 🎲 **[Cómo se sortean las
  fichas](Sorteo)**. **En la bolsa:** — cuántas quedan por robar — y el **Idioma** de la mesa están
  debajo del tablero.
- **Chat** — los mensajes de esta mesa.

## Bots

¿Faltan jugadores? **El anfitrión puede sentar una máquina en un asiento libre**: el botón
**Añadir un bot** está en la sala de espera y solo lo ve el anfitrión.

- **Un bot solo juega con validación automática.** No impugna palabras y no se le puede sentar en
  una mesa con impugnación.
- **Una mesa puede ser solo de bots.** El anfitrión puede sentar un bot en cada asiento y solo mirar.
- **En una mesa polaca con la lista STANDARD o BROAD, los bots solo conocen palabras comunes** ([POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP) o [POP0](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP0)); Żubr conoce la lista entera. Allí sus cifras son más bajas; véase [How the bots play](Bots) *(en inglés)*. En español no cambia nada.
- **Juega la misma partida que usted**: la misma conexión, las mismas reglas, el mismo reloj. No ve
  nada que no vea un jugador.
- **Si un bot se queda callado, se pierde su turno y no su asiento.** Tras un minuto sin jugada el
  servidor pasa por él; el bot sigue en la partida y conserva sus puntos.

### Ocho niveles

De más flojo a más fuerte. Las cifras son de partidas contra Brynhildr en una mesa en español,
porque una puntuación sin rival nombrado no dice nada. **La aplicación muestra las mismas cifras
junto al nombre del bot**; para Bà Triệu y Żubr pone en su lugar una nota breve:

| | nivel | puntos por partida contra Brynhildr |
|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 90 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 120 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 220 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 320 |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 350 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 440 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 440 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 440 |

**Żubr es el octavo nivel y ya se puede elegir.** Es el más fuerte y sigue en desarrollo; piensa
segundos en vez de un instante. Hace tantos puntos como Grażyna y aun así es más fuerte, porque
**su rival hace menos**: Brynhildr, unos 12 puntos menos por partida. Por eso Żubr gana más a
menudo: cerca del 88 % de sus partidas contra Brynhildr, frente al 85 % de Grażyna. Los demás eligen
la jugada por sus puntos y, como mucho, un vistazo rápido adelante; Żubr juega las mejores
candidatas sobre muchos atriles del rival adivinados, y en el final calcula hasta la última jugada.
Más: [How the bots play](Bots) *(en inglés)*.

> [!WARNING]
> **Estas cifras cambian de un día para otro**: en el juego se mueve mucho todavía y la tabla de
> arriba puede estar ya desfasada. **Seis de los bots llevan su cifra actual junto al nombre en la
> sala de espera**, y esa es la fuente. Bà Triệu y Żubr llevan en su lugar una nota breve, así que
> para ellas la única cifra es la de la tabla de arriba.

Esa misma Brynhildr hace **460** contra Janko y **320** contra Grażyna: el mismo bot, ciento cuarenta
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
  también desde el otro lado: Brynhildr saca contra ella unos 15 puntos más que contra otra
  Brynhildr, porque una mezcla deja más en el tablero que un jugador constante de la misma media.

> [!NOTE]
> Son bots contra bots: **nadie ha medido un bot contra una persona** y la puntuación de un jugador
> queda en algún punto entre estas filas. Cada página de idioma da las cifras de mesas en su idioma;
> estas son en español.

### Chat con bots (prueba)

*Un chat experimental con bots de IA, sin relación con el motor del juego ni con el resultado de la
partida.* Está desactivado por defecto:

- **Primero hay que inscribirse**, en **Ajustes**.
  Solo entonces aparece *Conversación con los bots* al abrir una mesa. *La conversación con los
  bots (IA) está disponible para un anfitrión con sesión iniciada.*
- **Si los bots de una mesa hablan se muestra antes de sentarse** y en la sala de espera, y el
  anfitrión puede apagarlo durante la partida.
- **El juego en sí no cambia.** *Siempre juegan con el motor de juego normal, sin IA; la IA solo se
  usa para conversar.*
- *Los bots son modelos de lenguaje, no personas que razonan. Pueden equivocarse, inventar y
  entender mal la situación.* *El chat es solo para personas mayores de edad. Todos en la mesa deben
  saber que hablan con bots y aceptar este modo.*
- **Si un bot menciona el tiempo, es el de Varsovia y nunca el suyo.** El servidor pide una
  previsión para coordenadas fijas de Varsovia a MET Norway; nunca pregunta, adivina ni guarda dónde
  está un jugador. Una previsión de más de dos horas no llega a los bots. *Datos meteorológicos: MET
  Norway* — las fuentes están en la [página de licencias](Licenses#weather).
- **Un bot recuerda sus partidas anteriores.** Para cada jugador con sesión iniciada en la mesa, el
  bot recibe sus partidas terminadas contra el mismo personaje de bot, con el nombre que tuviera
  entonces: cuántas y desde cuándo, la última (su fecha, las puntuaciones y con quién más jugaron),
  el balance de las partidas uno contra uno, los récords y la racha actual. Se omiten las partidas
  ocultas y las que usted haya quitado de su lista.

Lo que el chat envía al proveedor del modelo está en [Sus datos](#sus-datos).

## Idiomas

| | |
|---|---|
| **Interfaz** — 11 | polski · english · українська · français · deutsch · español · italiano · tiếng việt · 日本語 · 한국어 · 简体中文 |
| **Partida** — fichas y diccionario — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

El idioma de la interfaz lo elige usted y su navegador lo recuerda. El idioma de la partida se fija
al crear la mesa y vale para todos los que se sienten a ella: determina las fichas, sus valores y el
diccionario.

## De dónde salen las fichas

El reparto queda fijado **antes de que caiga la primera ficha**, y el servidor lo anuncia antes de
haber visto una sola jugada. Al terminar, su navegador lo comprueba por su cuenta.

🎲 **[Cómo se sortean las fichas](Sorteo)** — la fórmula, los algoritmos y cómo comprobar una
partida usted mismo.

## Tu foto

Una foto pertenece a una **cuenta**; un invitado no tiene. Está detrás del **engranaje** de la
esquina superior derecha, en la pantalla **Cuenta**.

**Añadir foto** abre sus imágenes. Sobre la que elija aparece un círculo, centrado, y usted lo mueve
y lo hace más pequeño: con un dedo, con el ratón, o con las flechas y el deslizador **Tamaño**. El
paso siguiente dibuja el círculo recortado al tamaño al que se verá de verdad, y no se envía nada
hasta que usted lo apruebe. **Cambiar la foto** y **Quitar la foto** están en el mismo sitio, cuando
quiera.

![Recortando la foto](images/photo-es.png)

🔴 **La ven todos los de la mesa**: aquellos con quienes juega, quienes miran, y quienes no tienen
ninguna cuenta. La aplicación dice lo mismo junto al botón: *Los demás jugadores ven esta foto en la
mesa y en tu ficha.* Conviene leerlo antes de subir una cara.

Dónde aparece:

- en la **página de inicio**, en la esquina junto a su nombre de acceso;
- en su **ficha de jugador**, donde ocupa el lugar de la ficha con letra;
- en la **tira de sitios** junto al tablero: en una pantalla ancha, todo el que la tenga; en un
  teléfono, solo el jugador a quien le toca, y con cuatro sitios ni siquiera él, porque en la casilla
  no caben a la vez una cara y un nombre legible;
- en la **sala de espera** y en la **pantalla de final de partida**.

![Una foto en la tira de sitios](images/seats-es.png)

Dos cosas sobre el archivo en sí:

- **El círculo es cómo se dibuja, no cómo se guarda.** De su navegador sale el cuadrado en el que
  está ese círculo, esquinas incluidas, y son las pantallas las que lo redondean después. La foto
  tiene además una dirección propia, y esa dirección la tiene cualquiera que haya visto su cara.
- Se guarda **en el servidor**, con la cuenta, no en este navegador. Es justo al revés que sus
  partidas guardadas, de las que la aplicación dice *guardado en este dispositivo*. Se almacena como
  una imagen de 256 × 256, y el servidor no acepta ningún otro tamaño.

## Sus datos

Se puede jugar sin cuenta, y sin ella nada de lo de aquí sobrevive a la mesa. Lo que existe en
cualquier caso:

- **el nombre que escriba** y un identificador de jugador, guardados en su propio navegador
  (`localStorage`); el nombre llega además al servidor cuando usted se sienta, y se queda en su
  registro de jugador;
- **el estado de la mesa y el chat**, en el servidor; el estado **desaparece con la mesa**, y el chat
  se borra **7 días** después de que termine la partida;
- **con el proveedor de modelos de lenguaje — solo en una mesa donde el anfitrión activó la
  conversación con bots:** los mensajes del chat de esa mesa y el estado de la partida necesario
  para la conversación se envían al servicio OpenRouter y a los proveedores de modelos a los que
  este dirige las peticiones, únicamente bajo una política de no retención de datos. Para cada
  jugador de esa mesa que haya iniciado sesión con una cuenta, también se envía el registro de sus
  partidas terminadas anteriores contra el mismo personaje de bot: fechas, puntuaciones, resultados
  y los nombres de los demás jugadores de esas partidas; se omiten las partidas que un jugador haya
  quitado de su lista. No se envían su dirección de correo, su contraseña, su identificador ni su
  dirección IP;
- su **derecho a volver** a una mesa caduca a las **48 horas**; las mesas abandonadas se limpian a
  las **72** (con un aviso 12, 4 y 1 hora antes);
- **los registros del servidor** — no se envían a ninguna parte; el alojamiento (fly.io) los
  mantiene consultables durante **7 días** y no declara una retención mayor.

**Una cuenta añade, en el servidor:**

- **su dirección, y nunca como dirección.** Se guarda plegada — HMAC-SHA-256 bajo una clave que
  tiene este servidor —, de modo que una base de datos que se filtrara no filtraría ninguna
  dirección. Sobre ese pliegue funcionan tanto la confirmación de la dirección como la carta que le
  devuelve el acceso cuando ha olvidado la contraseña;
- **su nombre de acceso**, que es el nombre con el que juega;
- **su contraseña como resumen**, nunca la contraseña;
- **su foto**, si añade una;
- el idioma en el que lee, y cuándo se creó la cuenta y cuándo se usó por última vez.

La sesión iniciada dura **30 días** en un dispositivo desde la última vez que lo usó. **Cerrar
sesión** borra lo que este navegador guardaba: la sesión, el identificador, el nombre y sus partidas
guardadas.

**Quitar la foto** retira una foto del servidor cuando usted quiera. **No hay ningún botón que borre
una cuenta entera**; si es eso lo que quiere, la dirección de abajo es donde pedirlo.

<a id="report"></a>

## Dígame qué mejorar

**La aplicación aún está en construcción y sus comentarios son bienvenidos**, no solo cuando algo
se rompe. Qué estorba, qué falta, qué no se entiende: todo sirve.

Elija lo que le resulte más cómodo:

- ✉️ **[robmar@architectureofvibes.com](mailto:robmar@architectureofvibes.com)** — lo más sencillo,
  no hay que registrarse en nada.
- 🐘 **[@robmar en techhub.social](https://techhub.social/@robmar)**
- 🐙 **[Una incidencia en GitHub](https://github.com/robmar-net/literaki/issues/new/choose)** —
  necesita cuenta, pero no se pierde y los demás jugadores pueden verla.

Escriba en polaco, inglés, español o ucraniano — como prefiera.

## Licencias

[El juego, los diccionarios y el nombre](Licenses) — en inglés.

## Contacto

[Robert Maron — cómo contactar](Contacto)

---

*El código fuente está en un repositorio privado. Este existe para la wiki y para las incidencias.*
