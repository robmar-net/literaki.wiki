# Literaki

> [!WARNING]
> **Proyecto en construcción.** Literaki todavía se está haciendo: algo puede fallar y
> el aspecto cambiará. Disculpe las molestias — y gracias por la paciencia.

Un juego de palabras cruzadas en el que la bonificación la lleva el **color de la casilla, no la
letra** — y lo que cuenta es que el color de su ficha **coincida** con el de la casilla. De dos a
cuatro jugadores, reloj de ajedrez y cuatro idiomas jugables. **Sin registro.**

### ▶ [Jugar](https://literaki.fly.dev)

![Página de inicio](images/home-es.png)

## Cómo empezar

1. Abra **[literaki.fly.dev](https://literaki.fly.dev)** y pulse **Mesa nueva**.
2. Prepárela. Cada opción se explica sola en la pantalla, y el formulario se abre donde lo dejó su
   mesa anterior, salvo las dos preguntas sobre desconocidos, que siempre vuelven a su respuesta
   prudente.

   - **Idioma**: a lo que juega *este servidor*, que el cliente le pregunta en vez de decidirlo por
     su cuenta: hoy polski, english, español y українська.
   - **Diccionario**: no es una elección. *Se elige con el idioma: cada uno tiene exactamente uno.*
   - **Sitios**: dos, tres o cuatro.
   - **Reloj**: *Rápido*, *Una hora*, *Por correspondencia*, *Sin reloj* o *Personalizado*, en ese
     orden, con su presupuesto escrito al lado. *Un presupuesto para toda la partida, por jugador, y el incremento
     que añade cada jugada.* *Personalizado* son minutos enteros, de un minuto a veinticuatro horas.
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

![Preparando una mesa](images/create-es.png)

**No necesita una cuenta**; con una, sus partidas le acompañan en otro dispositivo.

La página de inicio muestra las partidas en curso —puede **verlas** sin sentarse— y las mesas que
esperan jugadores. También hay un interruptor de **Notificaciones**: el navegador le avisará
cuando sea su turno, cuando alguien se siente, cuando empiece una partida y cuando caiga un reloj.

📖 **[Reglas](Reglas)** — colores, multiplicadores, bingo, cambios y final de la partida.

![Una partida en curso](images/game-es.png)

## Los botones debajo del tablero

En una pantalla estrecha **cinco de los seis botones son solo signos, sin rótulo**: las palabras
aparecen junto a ellos únicamente en una ventana ancha. La excepción es el botón verde
**Confirmar**, que siempre lleva su texto. De ahí esta lista.

![Los botones debajo del tablero](images/actions-es.png)

En este orden, de izquierda a derecha:

| | qué hace |
|---|---|
| **Confirmar** | juega la palabra que ha compuesto. ⚠️ **El rótulo no siempre es ese verbo**: cuando la disposición no es una jugada válida, el botón dice *Jugada no válida*, y cuando alguna de las palabras no está en el diccionario — *No es una palabra:*, y la nombra. Cuando todo está bien, muestra los puntos. |
| **↺ Retirar** | quita del tablero **toda la disposición de una vez** — véase abajo |
| **⇄ Cambiar** | cambia fichas. Las que va a entregar se señalan **en el atril**, no colocándolas en el tablero. Mientras se envía, el botón muestra **…** |
| **⇥ Pasar** | cede el turno sin jugar |
| **⚑ Impugnar** | impugna la palabra del jugador anterior. Es el único dibujado con contorno en vez de relleno, y solo funciona con [comprobación de palabras](Reglas#checking) |
| **⚄ Barajar** | reordena su atril al azar. **No es una jugada**: no cuesta turno y funciona también cuando no es su turno |

> [!NOTE]
> **Cuatro de ellos preguntan antes de gastar el turno**: Confirmar, Cambiar, Pasar e Impugnar.
> **Retirar, Devolver y Barajar no preguntan nada**, porque no envían nada: solo cambian lo que
> usted tiene delante, y siempre puede deshacerlo.

### Quitar letras del tablero: Retirar y Devolver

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

## Bots

¿Faltan jugadores? **El anfitrión puede sentar una máquina en un asiento libre**: el botón
**Añadir un bot** está en la sala de espera y solo lo ve el anfitrión.

- **Un bot solo juega con validación automática.** No impugna palabras y no se le puede sentar en
  una mesa con impugnación: la sala de espera lo dice donde estaría el botón.
- **Alguien en la mesa tiene que ser una persona.** Una mesa de solo bots no arranca.
- **Juega la misma partida que usted**: la misma conexión, las mismas reglas, el mismo reloj. No ve
  nada que no vea un jugador.
- **Si un bot se queda callado, se pierde su turno y no su asiento.** Tras un minuto sin jugada el
  servidor pasa por él; el bot sigue en la partida y conserva sus puntos.

### Seis niveles

De más flojo a más fuerte. Son **las mismas cifras que la aplicación muestra junto al nombre del
bot**: de partidas contra Brynhildr, en una mesa en polaco, porque una puntuación sin rival nombrado
no dice nada:

| nivel | puntos por partida contra Brynhildr |
|---|---|
| **Janko** | ≈ 100 |
| **Gniewko** | ≈ 140 |
| **Jagienka** | ≈ 250 |
| **Brynhildr** | ≈ 360 |
| **Thalia** | ≈ 440 |
| **Grażyna** | ≈ 440 |

> [!WARNING]
> **Estas cifras cambian de un día para otro**: en el juego se mueve mucho todavía y la tabla de
> arriba puede estar ya desfasada. **Cada bot lleva su cifra actual junto al nombre en la sala de
> espera**, y esa es la fuente.

Esa misma Brynhildr hace **500** contra Janko y **330** contra Grażyna: el mismo bot, ciento setenta
puntos de diferencia. **Un nivel no tiene una media única**: un rival más fuerte se lleva el tablero
y las fichas.

Tres cosas que la tabla no dice:

- **Janko y Gniewko son para aprender, y una partida con ellos dura bastante más.** Colocan menos
  fichas por turno, así que la bolsa se vacía despacio y hay muchas más jugadas. Es el cambio que se
  nota de inmediato.
- **Un bot más flojo no es un bot que vea menos.** Ve todas las jugadas que ve Grażyna; lo que no
  hará es jugar la de más puntos. Un bot ajustado para «fallar de verdad» acaba jugando la *peor*
  jugada legal que encuentra, y eso parece estropeado, no principiante.
- **Thalia y Grażyna llevan la misma cifra, y no es un error.** Grażyna es un poco más fuerte, pero
  lo que de verdad las separa es la intención: Thalia deja libres casillas de premio de palabra **a
  propósito**, unas tres veces más a menudo que Grażyna, y paga unos pocos puntos por partida por
  ello. Su ficha en la aplicación lo dice junto al nombre.

> [!NOTE]
> Son bots contra bots: **nadie ha medido un bot contra una persona** y la puntuación de un jugador
> queda en algún punto entre estas filas. La medición es de una mesa en polaco; en otro idioma
> —sobre todo Janko y Gniewko— las cifras cambian.

## Idiomas

| | |
|---|---|
| **Interfaz** — 6 | polski · english · українська · français · deutsch · español |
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

Una foto pertenece a una **cuenta**; un invitado no tiene. Está en la página de inicio, en la sección
**Cuenta**.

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

- en la **página de inicio**, en la esquina junto a su nombre de acceso, que es por donde se entra
  a su propia ficha;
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
- **el estado de la mesa y el chat**, en el servidor, que **desaparecen con la mesa**;
- su **derecho a volver** a una mesa caduca a las **24 horas**; las mesas abandonadas se limpian a
  las **48**;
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
