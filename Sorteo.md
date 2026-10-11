# Cómo se sortean las fichas

**Todo el flujo aleatorio que usa la partida queda fijado antes de que se saque la primera ficha**, y
el servidor lo anuncia públicamente antes de haber visto una sola jugada. No puede, después, cambiar
el resultado de un sorteo según cómo vaya el juego.

Qué fichas salen realmente depende de dos cosas: de ese flujo y del estado actual de la bolsa — y la
bolsa depende también de los jugadores, porque las fichas cambiadas vuelven a ella. **Lo que está
fijado de antemano es el flujo, no el orden completo de las fichas.**

Esta página dice de dónde sale el azar, con qué fórmula se calcula el reparto, cómo comprobar una
partida por su cuenta — y qué **no** cubre esa comprobación.

## Qué se ve en el juego

**Durante la partida**, en la tarjeta de la mesa, está **«Compromiso de este reparto»**: 64
caracteres. Es el resumen [SHA-256](https://es.wikipedia.org/wiki/SHA-2) de los números con los que
se calcula el reparto, y el servidor lo publicó **antes de repartir una sola ficha**. Cópielo si
piensa comprobarlo: es la única copia que es realmente suya.

**Al terminar**, en la pantalla del resultado, está **«La prueba de que el reparto estaba fijado
antes de repartirse»**. Allí el servidor revela el **material** —los números de partida— y **su
propio navegador** calcula el resumen y lo compara con el compromiso. El «Cuadra» es la respuesta
del navegador, no una afirmación nuestra.

Esto es un [esquema de compromiso](https://es.wikipedia.org/wiki/Esquema_de_compromiso): un sobre
cerrado, anunciado antes del reparto y abierto después. ⚠️ **El sobre dice qué había dentro; no dice
qué hizo el servidor con ese contenido.** Esa diferencia importa, y la última sección de esta página
trata de ella.

## De dónde sale el azar

El material se forma con tres clases de datos, y **ninguna de las partes controla todas**:

| ingrediente | cuánto | de dónde |
|---|---|---|
| el secreto del servidor | 32 bytes | el generador criptográfico del sistema, sorteado **al crear la mesa**, antes de que llegue la primera semilla de un jugador |
| la semilla del jugador | 16 bytes **de cada asiento** | su navegador, [`crypto.getRandomValues`](https://developer.mozilla.org/es/docs/Web/API/Crypto/getRandomValues), nueva cada vez que se sienta; en el asiento de un bot, el servidor |
| el identificador de la mesa | 16 bytes | el UUID de la mesa |

**La imprevisibilidad viene de los dos primeros.** El identificador de la mesa no es aquí una fuente
de azar: es predecible y público. Cumple el papel de sal: separa unas partidas de otras, de modo que
dos mesas que por algún milagro coincidieran en todo lo demás repartirían igualmente distinto.

## La fórmula

El material son esos bytes unidos en un orden fijo, por asientos ascendentes:

```
material   = secreto_servidor(32) ‖ semilla[0](16) ‖ … ‖ semilla[n−1](16) ‖ id_mesa(16)

compromiso = SHA-256(material)                      ← publicado antes del reparto
semilla_de_partida = HKDF-SHA-256(material, sal = id_mesa, etiqueta = "literaki-v1", 32 bytes)
generador  = ChaCha8(semilla_de_partida)
```

Con dos asientos el material ocupa 80 bytes (160 caracteres hexadecimales); con tres, 96; con
cuatro, 112.

La bolsa empieza **sin barajar**: las copias de cada letra una tras otra, en el mismo orden en todas
las partidas. El azar empieza al robar ficha, y es el
[algoritmo de Fisher-Yates](https://es.wikipedia.org/wiki/Algoritmo_de_Fisher-Yates):

```
al sacar la siguiente ficha, con m aún en la bolsa:
    j = (generador.Uint64() >> 32) mod m
    intercambiar bolsa[j] y bolsa[m−1]
    la ficha sacada = bolsa[m−1]
```

Una palabra de 64 bits del generador por ficha, los 32 bits altos, módulo simple. Todas las demás
extracciones de la partida salen de ese mismo generador, una tras otra.

> [!NOTE]
> **Esto no es pseudocódigo simplificado.** Lo escrito arriba es exactamente la aritmética que
> ejecuta el servidor: para eso se publica, para que pueda reproducirse byte a byte en otro
> lenguaje. Por eso también se describe abajo su debilidad conocida, en lugar de redondearla.

**El módulo simple es levemente desigual, y es una decisión consciente.** Como 2³² no se divide de
forma exacta entre `m`, unos pocos índices salen mínimamente más a menudo que el resto. El exceso
está acotado por **2,2 × 10⁻⁸** — menos de uno entre cuarenta millones, sobre un centenar de
extracciones en toda la partida.

Existe un método sin ese sesgo (rejection sampling) y **no lo hemos usado a propósito**: es
bastante más difícil de reproducir byte a byte en otro lenguaje, y la reproducibilidad es justamente
la propiedad por la que se publica esta fórmula. La regla está **congelada**: cambiarla cambiaría
todas las partidas jugadas hasta hoy.

En un cambio **primero se roba y solo después vuelven las fichas entregadas al final de la bolsa**,
así que no se puede recuperar la ficha que se acaba de dejar. Es también la razón por la que el
orden de las fichas no está fijado de antemano: los cambios alteran el contenido de la bolsa durante
el juego.

**No entra nada más que el material.** Ni el reloj, ni la dirección, ni el orden de los clics: el
mismo material y las mismas jugadas dan exactamente la misma secuencia de fichas.

## Cómo comprobar una partida por su cuenta

El navegador hace la cuenta por usted, pero no hace falta creerle:

1. **Durante la partida**, copie el compromiso de la tarjeta de la mesa (64 caracteres).
2. **Al terminar**, copie «Material, revelado al final».
3. Calcule el resumen usted mismo, en un terminal de macOS o Linux:

```
echo -n MATERIAL | xxd -r -p | shasum -a 256
```

El resultado tiene que ser idéntico al compromiso del paso 1. Eso comprueba una cosa concreta: **el
material revelado tras la partida es el mismo al que el servidor se comprometió antes de repartir.**

## Lo que esto **no** demuestra

Conviene saber dónde acaba la prueba. Cuatro cosas, la primera la más importante:

- 🔴 **Que el servidor repartiera realmente las fichas a partir de este material y con este
  algoritmo.** El compromiso acredita que el material no cambió; **no reconstruye el reparto**. Un
  servidor que anunciara un compromiso y luego sacara fichas de otra parte superaría igualmente esta
  comprobación.
  El material **basta** para rehacer la partida entera desde cero, junto con la lista de jugadas, y
  compararla con lo que realmente salió — pero **hoy nada en la aplicación lo hace**. La herramienta
  para ello está prevista y no existe, y mientras no exista este punto se queda aquí.
- **Que el compromiso del final sea el mismo que había al principio.** El navegador ya comprueba
  una parte: fija el primer compromiso que ve en una mesa y, si más tarde llega otro distinto, lo
  señala como fallo en vez de adoptarlo. La comprobación es más estrecha de lo que parece, y
  conviene saber dónde acaba:
  - lo que se fija es **el primero que vio este navegador**, no el del principio de la partida:
    quien se sienta en la jugada veinte fija el compromiso de la jugada veinte;
  - vive **en el almacenamiento de este navegador**: borrar los datos del sitio, cerrar sesión o
    abrir el resumen en otro dispositivo no deja nada con qué comparar, y entonces la pantalla se
    comporta como antes.

  Por eso **su propia copia sigue siendo lo único que cubre el resto**, y por eso la aplicación le
  pide que la haga.
- **Que el servidor no probara muchos secretos antes de anunciar el compromiso.** Lo que lo impide
  es el orden: el secreto del servidor se sortea al crear la mesa, antes de que llegue la primera
  semilla de un jugador, así que el servidor tendría que adivinar bytes que aún no existen. Pero
  **ese orden está en el código, no en nada que se vea en el resumen**, y el código está en un
  repositorio privado.
- **Que sus propios 16 bytes estén en el material.** Están, pero el navegador no los guarda, de modo
  que por ahora no hay con qué compararlos.

Preferimos escribirlo a prometer más de lo que el mecanismo da.

## Los algoritmos

Todo lo anterior es material estándar y publicado, nada propio:

- **Esquema de compromiso** — [Wikipedia](https://es.wikipedia.org/wiki/Esquema_de_compromiso)
- **SHA-256** — [Wikipedia](https://es.wikipedia.org/wiki/SHA-2)
- **HKDF**, que estira el material hasta la semilla del generador —
  [Wikipedia](https://en.wikipedia.org/wiki/HKDF) (en inglés),
  [RFC 5869](https://datatracker.ietf.org/doc/html/rfc5869)
- **ChaCha** — [Wikipedia](https://en.wikipedia.org/wiki/Salsa20) (en inglés),
  [RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439); usamos el generador ChaCha8 de la
  biblioteca estándar de Go — [cómo funciona](https://go.dev/blog/chacha8rand) (en inglés)
- **Algoritmo de Fisher-Yates** —
  [Wikipedia](https://es.wikipedia.org/wiki/Algoritmo_de_Fisher-Yates)

---

⬅️ [Inicio](Espanol) · 📖 [Reglas](Reglas)
