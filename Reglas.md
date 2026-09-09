# Reglas

Literaki es un juego de palabras cruzadas en un tablero de 15×15. Una cosa lo distingue: **la
bonificación la lleva el color de la casilla, y lo que cuenta es la coincidencia** —
no la casilla sola ni la letra.

## Los colores: de esto va el juego

Una ficha colocada en una casilla de color vale **el triple** si **su color coincide con el de la
casilla**. Una ficha de otro color puntúa normal: **no hay ninguna penalización**.

El color de una ficha no es arbitrario: se deriva de su valor.

| Valor | Color | Cuántas | Fichas |
|---|---|---|---|
| **1** | amarillo | **70** | ![A E I L N O R S T U](images/tiles-es-yellow.png) |
| **2** | verde | **18** | ![B C D G M P](images/tiles-es-green.png) |
| **3** | azul | **6** | ![F H Q V Y](images/tiles-es-blue.png) |
| **5** | rojo | **4** | ![J Ñ X Z](images/tiles-es-red.png) |
| **0** | blanco | **2** | ![blank](images/tiles-es-white.png) El comodín: sin color, así que nunca recibe la bonificación de letra. |

**100 en total.** No hace falta llevar la cuenta de memoria: el botón **Restantes** muestra todas
las fichas, menos el tablero y su atril.

Estas son **todas** las fichas que contiene la bolsa española. Las letras **k** y **w** no están
en ella: el diccionario español no las necesita, así que no tienen ficha y no se pueden jugar.

## Casillas de palabra

Las casillas marcadas **2×** y **3×** multiplican **la palabra entera**, sea cual sea el color. Si
una palabra cubre dos casillas 2×, los multiplicadores **se componen**: la palabra va ×4, no ×2.

La bonificación de una casilla cuenta **una sola vez**, en la jugada que la cubrió. Las palabras
posteriores que pasen por una casilla ocupada puntúan sin ella.

## Atril, bolsa y bingo

- Atril: **7 fichas**, repuesto hasta siete tras cada jugada mientras quede bolsa.
- En la bolsa al empezar: las **100 fichas** de la tabla anterior.
- Usar **todo el atril** en una jugada es un **bingo**: **+50 puntos**, sumados **después** de los
  multiplicadores de palabra. Con el atril lleno son siete fichas.

## Cambiar fichas

Un cambio es una **jugada**, no un turno saltado gratis: cuesta el turno igual que colocar una
palabra. Tiene dos límites:

- como máximo **3 cambios por partida** y por jugador;
- la bolsa debe tener **al menos 7 fichas**, o el cambio no está disponible.

<a id="checking"></a>

## Comprobación de palabras

Al crear una mesa elija uno de los dos modos; rige para todos los que se sienten a ella.

**Validación automática** — *una palabra fuera del diccionario no se puede jugar*. Los avisos de
validez están activos, así que verá si la palabra pasa antes de confirmarla.

**Impugnación** — *el siguiente jugador puede impugnar la palabra*. Una impugnación errónea cuesta
un turno. Los avisos de validez están desactivados: el riesgo corre en ambos sentidos, como en una
mesa con fichas de verdad.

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
| **⚑ Impugnar** | impugna la palabra del jugador anterior. Es el único dibujado con contorno en vez de relleno, y solo funciona con [comprobación de palabras](#checking) |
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

## Cómo termina la partida y el recuento final

La partida termina de dos maneras:

1. **alguien se queda sin fichas** — juega todas las de su atril con la bolsa ya vacía;
2. **silencio** — todos los jugadores que siguen en la partida han pasado dos veces seguidas.

Después se ajusta el resultado:

- cada jugador **resta** el valor de las fichas que le quedan en el atril;
- quien se quedó sin fichas **suma** el total de las fichas que les quedan a los demás.

Quedarse sin tiempo no es pasar y no cuenta para la regla del silencio. Quien **agota su reloj** no
puede ganar la partida, ni tampoco quien se **retira** — aunque fuera por delante.

---

¿Empieza ahora? [Página de inicio](Espanol). ¿Algo aquí no concuerda con lo que hace el juego?
[Avísenos](https://github.com/robmar-net/literaki/issues/new/choose) — una página de reglas también
puede equivocarse.
