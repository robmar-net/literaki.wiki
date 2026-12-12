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
en ella: no tienen ficha, así que no se pueden jugar, ni siquiera con el comodín.

## Casillas de palabra

Las casillas marcadas **2×** y **3×** multiplican **la palabra entera**, sea cual sea el color. Si
una palabra cubre dos casillas 2×, los multiplicadores **se componen**: la palabra va ×4, no ×2.

La bonificación de una casilla cuenta **una sola vez**, en la jugada que la cubrió. Las palabras
posteriores que pasen por una casilla ocupada puntúan sin ella.

## Atril, bolsa y bingo

- Atril: **7 fichas**, repuesto hasta siete tras cada jugada mientras quede bolsa.
- En la bolsa al empezar: las **100 fichas** de la tabla anterior.
- Colocar **las siete fichas** en una jugada es un **bingo**: **+50 puntos**, sumados **después** de los
  multiplicadores de palabra.

## Cambiar fichas

Un cambio es una **jugada**, no un turno saltado gratis: cuesta el turno igual que colocar una
palabra. Tiene dos límites:

- como máximo **3 cambios por partida** y por jugador;
- la bolsa debe tener **al menos 7 fichas**, o el cambio no está disponible.

<a id="checking"></a>

## Comprobación de palabras

Al crear una mesa elija uno de los dos modos; rige para todos los que se sienten a ella.

**Validación automática** — *una palabra fuera del diccionario no se puede jugar*,
salvo que la acepte el siguiente jugador (más abajo). Los avisos de
validez están activos, así que verá si la palabra pasa antes de confirmarla.

**Impugnación** — *el siguiente jugador puede impugnar la palabra*. Una impugnación errónea cuesta
un turno. Los avisos de validez están desactivados: el riesgo corre en ambos sentidos, como en una
mesa con fichas de verdad.

### Una palabra fuera de la lista

Con validación automática, si no hay ningún bot en la mesa, una palabra que no está en la lista no
tiene por qué perderse. El juego pregunta si dejar la decisión al siguiente jugador. Cuando el
siguiente jugador abre el tablero, ve una ventana: quién jugó, qué palabras se formaron y cuáles no
están en la lista. Puede aceptar la palabra o no.

- **Acepto:** la palabra se queda con sus puntos y el siguiente jugador juega su turno. Si con esa
  palabra quien la jugó se queda sin fichas con la bolsa vacía, la partida termina.
- **No acepto:** la jugada vuelve y quien la jugó juega otra cosa. Todos en la mesa ya han visto
  sus letras.
- En un turno se puede hacer como máximo 2 veces. En el turno siguiente la cuenta empieza de nuevo.
- Quien crea la mesa elige en **Palabras fuera de la lista**: «Decide el siguiente jugador» (por
  defecto) o «Rechazadas al instante».

### Qué diccionario decide

Para el polaco, al crear una mesa eliges una de tres listas de palabras. La predeterminada es
**STANDARD**, junto a **BROAD**; las dos las construimos nosotros: STANDARD sin formas arcaicas,
BROAD con ellas. La tercera es **SJP**, la lista de sjp.pl, y sigue disponible. La pantalla de crear
mesa recuerda la lista de su última mesa, y los Salones juegan con STANDARD. Una mesa conserva su
lista durante toda la partida. Las palabras las comprueba la lista de la mesa; los bots, salvo
Żubr, solo juegan palabras comunes de ella — [más en la página de los bots](Jugar-con-bots).

Cómo se construyeron nuestras listas, y los criterios con los que se juzgó cada palabra, está
documentado en la [wiki del proyecto del diccionario](https://github.com/robmar-net/literaki-slownik/wiki).
Las condiciones de licencia están en la pantalla de licencias de la aplicación.

## Reloj

Una mesa puede tener reloj o no. Si lo tiene, cada jugador recibe un tiempo para toda la partida, y
el reloj lo descuenta solo durante sus turnos. Quien se queda sin tiempo sale de la partida y no
puede ganarla: sus puntos se mantienen, pero ya no puede ganar.

Con los relojes más largos hay además un límite aparte para cada jugada, independiente de ese
tiempo. Las variantes y sus tiempos se ven al crear una mesa y en la ayuda, en el tema «Reloj»: ahí
siempre están al día.

## Cómo termina la partida y el recuento final

La partida termina de tres maneras:

1. **alguien se queda sin fichas** — juega todas las de su atril con la bolsa ya vacía;
2. **silencio** — todos los jugadores que siguen en la partida han pasado dos veces seguidas;
3. **queda un solo jugador** — todos los demás se han retirado o han agotado su reloj.

Después se ajusta el resultado:

- cada jugador **resta** el valor de las fichas que le quedan en el atril;
- quien se quedó sin fichas **suma** el total de las fichas que les quedan a los demás.

Quedarse sin tiempo no es pasar y no cuenta para la regla del silencio. Quien **agota su reloj** no
puede ganar la partida, ni tampoco quien se **retira** — aunque fuera por delante.

---

¿Empieza ahora? [Página de inicio](Espanol). ¿Algo aquí no concuerda con lo que hace el juego?
[Avísenos](https://github.com/robmar-net/literaki/issues/new/choose) — una página de reglas también
puede equivocarse.
