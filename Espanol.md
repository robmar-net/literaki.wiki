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
