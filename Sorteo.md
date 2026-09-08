# Cómo se sortean las fichas

Las fichas no se eligen sobre la marcha. **Todo el reparto queda fijado antes de que caiga la
primera ficha**, y el servidor lo anuncia públicamente antes de haber visto una sola jugada. Al
terminar la partida enseña los números con los que lo calculó, y entonces cualquiera puede
comprobar que por el camino no cambió nada.

Esta página dice exactamente de dónde sale el azar, con qué fórmula se calcula el reparto y cómo
comprobar una partida por su cuenta.

## Qué se ve en el juego

**Durante la partida**, en la tarjeta de la mesa, está **«Compromiso de este reparto»**: 64
caracteres. Es el resumen [SHA-256](https://es.wikipedia.org/wiki/SHA-2) de los números de los que
salió el reparto, y el servidor lo publicó **antes de repartir una sola ficha**. Cópielo si piensa
comprobarlo: es la única copia que es realmente suya.

**Al terminar**, en la pantalla del resultado, está **«La prueba de que el reparto estaba fijado
antes de repartirse»**. Allí el servidor revela el **material** —los números de partida— y **su
propio navegador** calcula el resumen y lo compara con el compromiso. El «Cuadra» es la respuesta
del navegador, no una afirmación nuestra.

Esto es un [esquema de compromiso](https://es.wikipedia.org/wiki/Esquema_de_compromiso): un sobre
cerrado, anunciado antes del reparto y abierto después.

## De dónde sale el azar

Tres ingredientes, y **ninguna de las partes los tiene todos**:

| ingrediente | cuánto | de dónde |
|---|---|---|
| el secreto del servidor | 32 bytes | el generador criptográfico del sistema, sorteado **al crear la mesa**, antes de que llegue la primera semilla de un jugador |
| la semilla del jugador | 16 bytes **de cada asiento** | su navegador, [`crypto.getRandomValues`](https://developer.mozilla.org/es/docs/Web/API/Crypto/getRandomValues), nueva cada vez que se sienta |
| el identificador de la mesa | 16 bytes | el UUID de la mesa |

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

En un cambio **primero se roba y solo después vuelven las fichas entregadas al final de la bolsa**,
así que no se puede recuperar la ficha que se acaba de dejar.

**No entra nada más que el material.** Ni el reloj, ni la dirección, ni el orden de los clics: los
mismos bytes dan exactamente la misma secuencia de fichas, ficha por ficha.

## Cómo comprobar una partida por su cuenta

El navegador hace la cuenta por usted, pero no hace falta creerle:

1. **Durante la partida**, copie el compromiso de la tarjeta de la mesa (64 caracteres).
2. **Al terminar**, copie «Material, revelado al final».
3. Calcule el resumen usted mismo, en un terminal de macOS o Linux:

```
echo -n MATERIAL | xxd -r -p | shasum -a 256
```

El resultado tiene que ser idéntico al compromiso del paso 1. Si lo es, el reparto no pudo elegirse
a la medida del resultado: estaba decidido antes de que nadie hubiera visto una sola ficha.

## Lo que esto **no** demuestra

Conviene saber dónde acaba la prueba:

- **Que el compromiso del final sea el mismo que había al principio.** Eso no lo comprueba nada
  salvo su propia copia, y por eso la aplicación le pide que la haga.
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
