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
2. Configure la mesa: cinco cosas, todas en la misma pantalla:
   - **Idioma** de la partida: polski, english, español o українська;
   - **Comprobación de palabras**: *Validación automática* o *Impugnación* —
     [qué significan](Reglas#checking);
   - **Sitios**: 2, 3 o 4;
   - **Reloj**: *Sin reloj*, *Rápido* (5 min + 10 s), *Una hora* (1 h), *Por correspondencia* (24 h)
     o *Personalizado*. Es un presupuesto para **toda la partida** y por jugador, no por jugada;
   - **Su nombre** — con eso basta, no hay cuenta.
3. Pulse **Crear la mesa** y envíe el enlace a sus amigos. Quien lo abra, se sienta.

Las partidas en curso aparecen en la página de inicio y puede **verlas** sin sentarse a la mesa.
También hay un interruptor de **Notificaciones**: el navegador le avisará cuando sea su turno,
cuando alguien se siente, cuando empiece una partida y cuando caiga un reloj.

📖 **[Reglas](Reglas)** — colores, multiplicadores, bingo, cambios y final de la partida.

![Una partida en curso](images/game-es.png)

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

De más flojo a más fuerte. Medido el 2026-09-07 en una mesa de dos jugadores en polaco:

| nivel | puntos por partida | jugadas por partida | contra Grażyna |
|---|---|---|---|
| **Janko** | 149 | 64 | 86 |
| **Gniewko** | 197 | 48 | 129 |
| **Jagienka** | 281 | 35 | 234 |
| **Brynhildr** | 364 | 27 | 337 |
| **Thalia** | 431 | 23 | 406 |
| **Grażyna** | 433 | 23 | 433 |

**Un nivel no tiene una media única**, y para eso está la última columna: «puntos por partida» es el
nivel contra sí mismo y «contra Grażyna» es el mismo bot sentado frente al más fuerte. Funciona
igual en el otro sentido: Grażyna hace 433 contra sí misma y **583** contra Janko, porque un rival
más flojo le deja el tablero y las fichas. Quién gana: Grażyna vence a Thalia **60 veces de cada
100**, a Brynhildr **87 de 100**, y a Jagienka y las de abajo prácticamente siempre.

Tres cosas que la tabla no dice:

- **Janko y Gniewko son para aprender, y una partida con ellos dura dos o tres veces más**: 48 y 64
  jugadas frente a 23. Colocan menos fichas por turno, así que la bolsa se vacía despacio. Es el
  cambio que se nota de inmediato.
- **Un bot más flojo no es un bot que vea menos.** Ve todas las jugadas que ve Grażyna; lo que no
  hará es jugar la de más puntos. Un bot ajustado para «fallar de verdad» acaba jugando la *peor*
  jugada legal que encuentra, y eso parece estropeado, no principiante.
- **Thalia no es una Grażyna más floja.** Lleva exactamente la misma maquinaria debajo y cede unos
  dos puntos por partida **a propósito**, para abrir casillas de premio que los demás puedan
  alcanzar: lo hace en el **20%** de sus turnos, frente al 7% de Grażyna. Está para que el tablero
  tenga más juego.

> [!NOTE]
> **Cada bot lleva su cifra actual junto al nombre en la sala de espera**: esa es la fuente, y la
> tabla de arriba es una copia de un día concreto. Son bots contra bots: **nadie ha medido un bot
> contra una persona** y la puntuación de un jugador queda en algún punto entre estas filas. La
> medición es de una mesa en polaco; en otro idioma —sobre todo Janko y Gniewko— las cifras cambian.

## Idiomas

| | |
|---|---|
| **Interfaz** — 6 | polski · english · українська · français · deutsch · español |
| **Partida** — fichas y diccionario — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

El idioma de la interfaz lo elige usted y su navegador lo recuerda. El idioma de la partida se fija
al crear la mesa y vale para todos los que se sienten a ella: determina las fichas, sus valores y el
diccionario.

## Sus datos

No hay cuenta, y no hay nada que borrar. Lo que sí existe:

- **el nombre que escriba** y un identificador de jugador, guardados en su propio navegador
  (`localStorage`);
- **el estado de la mesa y el chat**, en el servidor, que **desaparecen con la mesa**;
- su **derecho a volver** a una mesa caduca a las **24 horas**; las mesas abandonadas se limpian a
  las **48**;
- **los registros del servidor** — no se envían a ninguna parte; el alojamiento (fly.io) los
  mantiene consultables durante **7 días** y no declara una retención mayor.

<a id="report"></a>

## ¿Algo no funciona?

Abra una incidencia: **[Issues](https://github.com/robmar-net/literaki/issues/new/choose)**.
Escriba en polaco, inglés, español o ucraniano — como prefiera.

## Licencias

[El juego, los diccionarios y el nombre](Licenses) — en inglés.

## Contacto

[Robert Maron — cómo contactar](Contacto)

---

*El código fuente está en un repositorio privado. Este existe para la wiki y para las incidencias.*
