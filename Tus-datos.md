# Sus datos

← [Inicio](Espanol)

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
  los **siete días** (con un aviso 12, 4 y 1 hora antes);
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
una cuenta entera**; si es eso lo que quiere, escríbame: las direcciones están en [Contacto](Contacto).

### Tu foto

Dos cosas sobre el archivo en sí:

- **El círculo es cómo se dibuja, no cómo se guarda.** De su navegador sale el cuadrado en el que
  está ese círculo, esquinas incluidas, y son las pantallas las que lo redondean después. La foto
  tiene además una dirección propia, y esa dirección la tiene cualquiera que haya visto su cara.
- Se guarda **en el servidor**, con la cuenta, no en este navegador. Es justo al revés que sus
  partidas guardadas, de las que la aplicación dice *guardado en este dispositivo*. Se almacena como
  una imagen de 256 × 256, y el servidor no acepta ningún otro tamaño.
