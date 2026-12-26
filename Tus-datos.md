# Sus datos

← [Inicio](Espanol)

Se puede jugar sin cuenta. Lo que se guarda en cualquier caso:

- **el nombre que escriba** y un identificador de jugador, guardados en su propio navegador
  (`localStorage`); el nombre llega además al servidor cuando usted se sienta, y se queda en su
  registro de jugador;
- **el estado de la mesa y el chat**, en el servidor; el estado desaparece con la mesa, pero **las partidas
  terminadas se quedan en el servidor** para que los jugadores que las jugaron puedan revisarlas; el
  chat se borra **7 días** después de que termine la partida;
- **con el proveedor de modelos de lenguaje — solo en una mesa donde el anfitrión activó la
  conversación con bots:** los mensajes del chat de esa mesa y el estado de la partida necesario
  para la conversación se envían a nuestra pasarela y, desde ella, a modelos del servicio AWS Bedrock en
  regiones de la Unión Europea. Las conversaciones con Brynhildr y con otros
  personajes de bot que hablan con un modelo Claude van en cambio a través de nuestra pasarela a
  Anthropic, cuando cada persona cuyos mensajes se envían ha dado su
  consentimiento a las conversaciones con bots y ha confirmado que es mayor de edad y está en una
  región admitida; Anthropic puede conservar lo que recibe durante un tiempo limitado y tratarlo
  fuera del Espacio Económico Europeo, incluso en los Estados Unidos; en ese caso los protegen
  las cláusulas contractuales tipo aprobadas por la Comisión Europea, y Anthropic no puede entrenar
  sus modelos con ellos. Para cada
  jugador de esa mesa que haya iniciado sesión con una cuenta, también se envía el registro de sus
  partidas terminadas anteriores contra el mismo personaje de bot: fechas, puntuaciones, resultados
  y los nombres de los demás jugadores de esas partidas; se omiten las partidas que un jugador haya
  quitado de su lista. No se envían su dirección de correo, su contraseña, su identificador ni su
  dirección IP;
- **los recuerdos de Brynhildr, buscados por su significado:** cada fragmento de sus recuerdos (de
  lugares públicos y de conversaciones privadas) se envía una sola vez, sin el login de su autor, a
  través de nuestra pasarela a un modelo en AWS Bedrock en la Unión Europea (Fráncfort), y solo
  cuando su autor — en una conversación privada, cada persona de la lista de ese recuerdo — tiene
  activadas las conversaciones con bots y aceptó las condiciones vigentes. Junto al fragmento se
  guarda una representación numérica de su significado (unos 1 KB), que se borra con él. Antes de un
  pensamiento suyo, se envían allí como mucho 2 KB de los últimos mensajes que lo provocaron, con las
  mismas condiciones;
- su **derecho a volver** a una mesa caduca a las **48 horas**; las mesas abandonadas se limpian a
  los **siete días** (con un aviso 12, 4 y 1 hora antes);
- **los registros del servidor** — no se envían a ninguna parte; el alojamiento (fly.io) los
  mantiene consultables durante **7 días** y no declara una retención mayor;
- **una copia diaria de todos los datos del servidor**, solo para restaurar el servidor tras un fallo,
  que se borra a los **45 días**; lo que se borró en el juego puede seguir en esas copias hasta 45 días.

**Una cuenta añade, en el servidor:**

- **su dirección, y nunca como dirección.** Se guarda plegada — HMAC-SHA-256 bajo una clave que
  tiene este servidor —, de modo que una base de datos que se filtrara no filtraría ninguna
  dirección. Sobre ese pliegue funcionan tanto la confirmación de la dirección como la carta que le
  devuelve el acceso cuando ha olvidado la contraseña;
- **su nombre de acceso**, que es el nombre con el que juega;
- **su contraseña como resumen**, nunca la contraseña;
- **su foto**, si añade una;
- el idioma en el que lee, y cuándo se creó la cuenta y cuándo se usó por última vez;
- **lo que Żubr sabe de cómo juega** — cuando juega con su cuenta en una mesa con Żubr, el servidor
  guarda observaciones de sus jugadas (cuánto piensa, cuántas fichas coloca, con qué frecuencia
  cambia o pasa, qué longitud tienen sus palabras), también de partidas que solo pueden ver los
  jugadores. Żubr las usa para elegir sus jugadas; solo usted las ve, en la tarjeta de Żubr. Se
  guardan mientras exista la cuenta; quitar una partida de su lista borra sus observaciones, y
  desactivar la conversación con bots no las borra;
- **los mensajes privados y las notas sobre otros jugadores** — se guardan hasta que los borre;
  **no tienen cifrado de extremo a extremo**, así que el operador y el alojamiento pueden técnicamente leerlos.

La sesión iniciada dura **30 días** en un dispositivo desde la última vez que lo usó. **Cerrar
sesión** borra lo que este navegador guardaba: la sesión, el identificador, el nombre y sus partidas
guardadas.

**Quitar la foto** retira una foto del servidor cuando usted quiera. **No hay ningún botón que borre
una cuenta entera**; si es eso lo que quiere, escríbame: las direcciones están en [Contacto](Contacto).

**Esto es un resumen.** La lista completa — también el chat de la página de inicio, el aprendizaje y
el entrenamiento, los informes y la memoria de los bots — está en las **Condiciones de uso**,
secciones 8 y 9; las bases jurídicas y sus derechos,
incluida la reclamación ante la autoridad de protección de datos, en la sección 10 (el enlace al final de la página de inicio de la aplicación). Si esta página y ellas
no coinciden, rigen las Condiciones.

### Tu foto

Dos cosas sobre el archivo en sí:

- **El círculo es cómo se dibuja, no cómo se guarda.** De su navegador sale el cuadrado en el que
  está ese círculo, esquinas incluidas, y son las pantallas las que lo redondean después. La foto
  tiene además una dirección propia, y esa dirección la tiene cualquiera que haya visto su cara.
- Se guarda **en el servidor**, con la cuenta, no en este navegador. Es justo al revés que sus
  partidas guardadas, de las que la aplicación dice *guardado en este dispositivo*. Se almacena como
  una imagen de 256 × 256, y el servidor no acepta ningún otro tamaño.
