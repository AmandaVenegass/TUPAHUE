# TUPAHUE

**Juego ubicuo interactivo que promueve comunidades**

Tupahue es un juego colaborativo web y móvil que transforma el espacio público en una aventura colaborativa, conectando a grupos de amigos y turistas que recorren el Cerro San Cristóbal.

---

## Acerca del proyecto

- **Grupo:** 04
- **Curso:** Taller 4: Problema y concepto, DIS09221_C07, 2026-2
- **Docentes:** Carolina Pino y Felipe Roa
- **Ayudante:** Santiago Gaete
- **Tema asignado:** Juego Urbano
- **Lugar asignado:** Cerro San Cristóbal

### Integrantes

| Nombre | GitHub | Rol |
|---|---|---|
| Ariad Guerra S. | [github.com/riuzeint](https://github.com/riuzeint) | Código y electrónica |
| Ailen Vargas | [github.com/aileenvargas-star](https://github.com/aileenvargas-star) | Prototipo |
| Amanda Venegas | [github.com/AmandaVenegass](https://github.com/AmandaVenegass) | Diseño gráfico |
| Javiera Zapata | [github.com/javierazzapata](https://github.com/javierazzapata) | Investigación |

### Entregables

- Video
- Ficha tabloide
- Código

## Concepto

El concepto principal de nuestra plataforma es «el juego como forma de habitar y dar sentido al espacio compartido» (Huizinga, Homo ludens). El juego no es solo un pasatiempo infantil, sino que genera cultura y comunidad. Dialogamos con el espacio, dándole sentido y convirtiéndolo en una extensión de nuestra propia experiencia.

Tupahue, antiguo nombre del Cerro San Cristóbal, significa «Centinela». Esta idea se relaciona con nuestra propuesta, ya que buscamos transformar la relación de las personas con el territorio, pasando de una ocupación pasiva a una experiencia de conexión, observación y exploración. Así, buscamos innovar en la forma de interactuar y habitar los espacios, considerando sus dinámicas cotidianas y cómo, a través de un territorio compartido, se forman comunidades.

## Descripción

Tupahue es un juego colaborativo web y móvil que transforma el espacio público en una misión en grupo. Al escanear un tótem en la entrada, cada integrante recibe un rol que usa un sensor distinto del celular, por lo que las misiones solo se logran trabajando en equipo. Siguiendo pistas, el grupo recorre la ruta desde la entrada Pedro de Valdivia del cerro hasta la meta, La Cascada, resolviendo retos y capturando momentos del camino. Al final recibe una postal y una pieza audiovisual para recordar lo vivido.

## Cómo se usa

**Paso a paso**

1. El grupo llega a la entrada Pedro de Valdivia y ve el tótem.
2. Escanean el tótem con el celular y entran al juego.
3. Crean o ingresan a una sala con un código, y cada integrante recibe un rol.
4. Siguiendo las pistas del Profeta y la flecha de la brújula, el grupo camina hacia el primer punto.
5. En cada punto escanean el NFC correspondiente, respetando el turno de quien debe hacerlo.
6. Resuelven la misión en equipo, cada quien con el sensor de su rol (por ejemplo, tomar una foto que el juego valida).
7. Repiten el proceso hasta llegar a la meta, La Cascada.
8. Al terminar, reciben las estadísticas, una postal y una pieza audiovisual para recordar lo vivido.

**Input**

- El escaneo del tótem y de los NFC.
- El código de la sala.
- Los sensores de cada celular (brújula, cámara, micrófono, acelerómetro y giroscopio).

**Procesamiento**

El juego valida cada acción contra sus reglas:

- Decide si el NFC escaneado corresponde al punto actual y si le toca el turno a esa persona. Si no, avisa y no avanza.
- Asigna a cada integrante su rol y sensor.
- Valida las fotos de las misiones: por color (comparando el tono) o por objeto (reconocimiento de imágenes con COCO-SSD).
- Decide cuándo una misión se completa, cuándo cuenta un error y cuándo el grupo pasa al siguiente punto o al cierre.
- Sincroniza a todos los celulares de la sala para que vean el mismo estado de la partida.

**Output**

- Las pistas del Profeta.
- La flecha y el sonido de la brújula.
- Los avisos de misión.
- Las estadísticas.
- La postal y la pieza audiovisual.
---

## Fundamentación 

Buscamos contar con panoramas entretenidos y gratuitos que aprovechen los espacios públicos como el Cerro San Cristóbal, transformando su recorrido en una experiencia lúdica donde las personas puedan reunirse, colaborar y construir comunidad a través del juego, sin necesidad de pagar por ello.

---

## Persona usuaria objetivo

Tupahue está pensado para grupos de personas que habitan el Cerro San Cristóbal y quienes quieran experimentarlo de una forma distinta, jugando y colaborando.

- **Jóvenes y adultos de 18 a 35 años** que buscan panoramas distintos los fines de semana.
- **Turistas y visitantes:** viajeros nacionales y extranjeros que prefieren descubrir la ciudad a su propio ritmo de forma interactiva.
- **Empresas:** equipos corporativos que buscan dinámicas de integración, liderazgo y comunicación fuera de la oficina.
- **Instituciones educativas:** colegios y universidades que desean realizar salidas pedagógicas dinámicas y evaluables.

---

## Contexto y problema

### Trabajo de campo

El 24 de octubre de 2026, alrededor de las 13:00 hrs, realizamos nuestra primera visita al Cerro San Cristóbal. Recorrimos el sector desde la entrada de Pedro de Valdivia y observamos cómo las personas utilizan el cerro y sus distintos espacios. Identificamos distintos perfiles de usuarios habituales: deportistas, ciclistas, grupos de scouts, turistas y visitantes locales.

Durante el recorrido, observamos que las actividades se desarrollan principalmente de manera individual o dentro de grupos ya establecidos. Algunas personas utilizan el cerro para hacer deporte, otras para descansar, pasear o recorrer sus senderos. También identificamos que existen espacios de encuentro, pero estos no necesariamente generan interacción entre personas.

Nuestro principal descubrimiento fue que el cerro funciona como un lugar de recreación y tránsito donde cada persona o grupo realiza sus propias actividades. Lo cual identificamos una oportunidad: utilizar el juego como una herramienta para fomentar la interacción, la colaboración y la construcción de comunidad dentro del espacio público.

### Problema u oportunidad 

En el Cerro San Cristóbal hay un flujo constante de personas todos los días, pero la mayoría lo usa solo para hacer deporte, pasear o descansar. Esto afecta a quienes lo visitan, tanto habitantes de la ciudad como turistas, que recorren el cerro y no tienen oportunidades de experimentar el espacio de forma colectiva. A esto se suma que muchas de las actividades recreativas disponibles son de pago, lo que limita las opciones gratuitas para quienes buscan algo distinto. Esto se refleja en que la oferta de actividades del parque se concentra en atracciones de pago (como el teleférico, el funicular o el zoológico), dejando escasas alternativas gratuitas y participativas para activar el recorrido.

---

## Objetivos

1. Transformar el recorrido del Cerro San Cristóbal en una experiencia de juego colaborativo donde cada uno tiene un rol y se necesite resolver las misiones en equipo.
2. Promover el encuentro y la construcción de la comunidad entre las personas.

### Objetivos de Desarrollo Sostenible

- **ODS 11: Ciudades y comunidades sostenibles.** Tupahue promueve el uso colectivo del espacio público.
- **ODS 3: Salud y bienestar.** Recorrer la ruta caminando y jugando en grupo fomenta la actividad física al aire libre y el bienestar social.

---

## Sistema

### Esquema general

![mapa de conceptos clave de Tupahue](img/mapa.png)

### Bill of materials

| Componente | Valor o modelo | Cantidad | Precio unitario | Subtotal | Link de compra |
|---|---|---|---|---|---|
| NFC | Ntag213 | 5 | $700 | $3.500 |[link](https://afel.cl/products/usable-capacity-504-bytes-protocol-iso-14443a?variant=49426959564952&country=CL&currency=CLP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_term=&utm_campaign=@+Smart+Shopping+2&utm_source=adwords&utm_medium=ppc&hsa_acc=1808722794&hsa_cam=19569174895&hsa_grp=&hsa_ad=&hsa_src=x&hsa_tgt=&hsa_kw=&hsa_mt=&hsa_net=adwords&hsa_ver=3&gad_source=1&gad_campaignid=19560974580&gbraid=0AAAAADBMsFRXd-DPEb_qcYcwjaS2RuF9h&gclid=CjwKCAiAoL_YBhAnEiwADSU8Ep8GxxXLjQtikhhPeASfuo3az17D4VeTDUESlLGLUf4qp6i1t4s3hxoC4CMQAvD_BwE) |
| Impresión 3D | $10.084 | 5 | $10.084 | $13.584 | [link](https://www.lab3dchile.com/) |
| Tarugos | $1000 | 25 | $40 | $14.584 |  [link](https://www.mercadolibre.cl/tarugos-madera-estriados-6mm-universal-espigas-resistentes/up/MLCU368369536)|
| Madera | $5490 | 1 | $5.490 | $19.074 | [link](https://ferromarco.cl/producto/pino-cepillado-1x6x3-20-mts?gad_source=1&gad_campaignid=24355034319&gbraid=0AAAABE7See5yhyjvuhhkpHpLogGaezTId&gclid=CjwKCAiAoL_YBhAnEiwADSU8Emz1IBmV1j1N49rAE2Z7m0YvH3HC2dZWylhXQmoPu2xMw3nYz8h_whoCvEoQAvD_BwE) |
| Pasto sintético | $5990 | 1 | $5.990 | $25.064 | [link](https://multipisos.cl/products/pasto-sintetico-30mm-linea-premium-4m-de-ancho?variant=44997644812339&country=CL&currency=CLP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gad_source=1&gad_campaignid=24548449601&gbraid=0AAAAAol7UnAhzhIasbVzOr35P7UzaYU8g&gclid=CjwKCAiAoL_YBhAnEiwADSU8Eja7xdpUqMyv8oeMGiT2xbuH5wnBwcWwfEKDLsqmX5KxNV0GRcLLGBoCxM0QAvD_BwE) |
| **Total** | | | | **$25.064** | |

### Software

| Parte | Dónde corre | Lenguaje o herramienta |
| :--- | :--- | :--- |
| Interfaz, lógica y sensores | Navegador del celular | HTML, CSS y JavaScript |
| Reconocimiento de imagen | Navegador del celular | JavaScript (TensorFlow.js y COCO-SSD) |
| Comunicación entre celulares | Navegador del celular y servidor MQTT en internet | JavaScript (mqtt.js) |

### Dependencias

| Librería o programa | Versión | Para qué se usa |
|---|---|---|
| Visual Studio Code | 1.148 | Editar el código del juego |
| NFC Tools | 9.8 | Configurar los NFC |
| mqtt.js | 5.10.1 | Conectar los celulares de la sala entre sí (MQTT) |
| TensorFlow.js | 4.20.0 | Ejecutar el reconocimiento de imagen en el celular |
| COCO-SSD | 2.2.3 | Reconocer objetos en las fotos de las misiones |
| Tailwind CSS | CDN (sin versión fija) | Estilos de la interfaz |
| GitHub Pages | – | Publicar el juego en internet |
| GitHub Desktop | – | Subir los cambios del código al repositorio |

### Diagrama de flujo
![Diagrama de flujo describiendo pasos de acción de Tupahue](<img/DIAGRAMA DE FLUJO.png>)


## Explicación del código

### Bloque 1

Es el puente entre el HTML y los sensores del celular.

```js
document.querySelectorAll('[data-montar]').forEach(el=>MONTAJES[el.dataset.montar](el));
```

### Bloque 2

Valida cada acción contra las reglas del juego: quién tiene el turno del NFC, quién tiene qué rol, cuándo se completa una misión, cuándo cuenta un error.

```js
case 'nfc':
  if (a.n!==cp.nfc) { aviso('Ese NFC no es el de este punto...'); break; }
  if (id!==S.nfcTurno) { aviso('¡No! Le toca a '+nombre(S.nfcTurno)...); break; }
  ...
  if (cp.final) S.fase='cierre'; else { S.fase='mision'; S.mision=prepararMision(cp); }
```

### Bloque 3

Es la validación de fotos. Según el modo de la tarea, decide si la foto cuenta.

```js
if (T.modo==='color'){ ...convierte píxeles a HSL y compara contra el rango de tono... }
if (T.modo==='objeto'){ const mo = await Promise.race([cargarIA(), timeout 12s]); ... mo.detect(c,10,0.2) ... }
```

---

## Proceso

### Etapa inicial

Nuestras primeras ideas consistían en desarrollar una aplicación con una estética más mística, que permitiera descubrir lugares extraños o poco conocidos del Cerro San Cristóbal y entregar información sobre ellos. Sin embargo, esta propuesta terminó descartándose, ya que la experiencia que queríamos transmitir no se relacionaba tanto con la búsqueda de información, sino con generar una experiencia de exploración, juego y poder generar una nueva comunidad dentro del cerro.

### Imágenes
* [Ver imágenes del proyecto](Imagenes.md)
![Collage](img/collage.png)

---

## Resultado

### Juego accesible sin instalar nada

Funciona en el navegador del celular y se publica con GitHub Pages. Es gratuito y se accede escaneando el tótem. Responde a la falta de panoramas sin costo en el cerro.

### Roles por sensor

Cada integrante recibe un rol que usa un sensor distinto del celular. Ninguna misión se resuelve en solitario.

### Conexión entre lo físico y lo digital

La partida parte cuando el grupo escanea el tótem ubicado en la entrada. A lo largo del recorrido, los tags NFC Ntag213 señalan cada punto de control y el sistema verifica que el tag leído sea el correcto. Ancla el juego al espacio real del Cerro San Cristóbal.

### Sala compartida en tiempo real

Los celulares del grupo se sincronizan mediante MQTT (mqtt.js) con un código de sala, y todos ven el mismo estado de la partida. Esto da una experiencia de grupo.

### Orientación del recorrido

Pistas del Profeta, flecha y sonido de la brújula guían el recorrido. Convierte un paseo pasivo en una ruta con sentido y meta.

### Recompensa

Al llegar al último punto, el juego entrega estadísticas, una postal y una pieza audiovisual. Deja una memoria colectiva del lugar.

### Prototipo físico de bajo costo

Soportes con madera, impresión 3D, tarugos, pasto sintético y NFC. Es fácil de replicar o escalar.

---

## Conclusiones

### Distancia entre premisa y resultado

El resultado mantiene la idea inicial del juego como forma de habitar el espacio compartido, mediante un recorrido gratuito y colaborativo donde cada integrante cumple un rol. Sin embargo, cambiamos el enfoque de una aplicación mística e informativa a una experiencia de exploración y juego. Además, la interacción se logró principalmente dentro de cada grupo, sin alcanzar del todo la conexión entre grupos distintos.

### Cosas no conseguidas

El juego presenta algunas limitaciones. No logramos generar interacción entre grupos distintos, ya que la colaboración se da principalmente dentro de cada equipo. También existen dificultades técnicas con el reconocimiento de imágenes COCO-SSD, que detecta solo ciertos objetos y puede fallar, y con la activación de sensores en algunos dispositivos, especialmente iPhone. Para esto último, contamos con la alternativa de transferir el rol a otro jugador.

Por otro lado, el juego solo cuenta con un recorrido de prueba en la universidad, sin llegar a desarrollar la ruta del Cerro San Cristóbal. Además, aunque los turistas extranjeros forman parte del público objetivo, el juego está disponible únicamente en español. Finalmente, no se consideraron opciones de inclusión para personas con movilidad reducida o dificultades visuales y auditivas.

### Descubrimientos al trabajar

Aprendimos que el juego puede transformar un recorrido cotidiano en una experiencia de exploración y colaboración. También identificamos la importancia de probar la tecnología en distintos dispositivos y considerar las necesidades de diferentes usuarios.

Como proyección a futuro, ampliaremos el recorrido a distintos lugares de Santiago, mejoraríamos el reconocimiento de imágenes e incorporaremos opciones de accesibilidad y otros idiomas para llegar a más personas.

---

## Uso de IA

| IA | Licencia | Problema a resolver | Qué usamos o descartamos |
|---|---|---|---|
| Claude | Tanto versión gratuita como la de pago | Funcionamiento del código | Estructura y estética de la página |

### Prompts utilizados

**Prompt 1**

```
QUIÉN SOY Y CÓMO TRABAJAMOS

- Soy parte de un grupo universitario de 4 personas (Taller IV: Problema y concepto, FaAAD UDP, Diseño). Integrantes: Ariad Guerra, Javiera Zapata, Amanda Venegas, Aileen Vargas. Docentes: Carolina Pino y Felipe Roa. Ayudante: Santiago Gaete.
- No sé programar: tú escribes el código y yo pruebo y decido. Estoy aprendiendo con GitHub Desktop y VS Code.
- Mi forma de escribir es informal. Antes de hacer algo, dime en pocas líneas lo que entendiste.
- Tengo créditos limitados: responde completo y eficiente, con pocas preguntas y muchos pasos por mensaje.
- Todo tiene que ser gratis.
- NO cambies la identidad visual (título "Tupahue", tipografía Fredoka, colores, portada) sin preguntarme. Una vez cambiaste la tipografía del título y no debió pasar.
- Mi grupo también edita el index.html en GitHub: antes de modificar, revisa la última versión del repositorio y conserva sus cambios.

QUÉ ES TUPAHUE

- Plataforma web (idealmente app a futuro) de juego urbano colectivo. Grupos de hasta 6 personas recorren un lugar y resuelven misiones que nadie puede hacer solo.
- Concepto: comunidad + juego urbano, entendiendo el juego en su sentido original (Huizinga), no como algo infantil.
- Referentes: Huizinga (Homo ludens), Caillois, Debord (Teoría de la deriva), Lefebvre (El derecho a la ciudad), Montola/Stenros/Waern (Pervasive Games), McGonigal, Byung-Chul Han.
- El nombre: Tupahue es el nombre antiguo del Cerro San Cristóbal. Los puntos de la ruta se llaman "centinelas" (postes con un NFC).
- Rutas: "Taller" (demo en la facultad, la que está programada) y "La Cascada" en el cerro (próximamente): Acceso Pedro de Valdivia → Mirador Mapulemu → Jardín Mapulemu → Jardín Japonés → Paseo Metropolitano → La Cascada (Canal El Carmen).
- Estética: paleta poppy #D6533F, terracotta #87332B, whitesand #E5C1A1, ashwagandha #5C4E16, grass #84752F, wine #863B56, elderberry #5B1B3A. Tipografías Fredoka (títulos) y Nunito (texto). Montañas, teleférico, nubes, postes de centinela. Tenemos un PPT en Canva con esta estética.

QUIÉN SOY Y CÓMO TRABAJAMOS

- Soy parte de un grupo universitario de 4 personas (Taller IV: Problema y concepto, FaAAD UDP, Diseño). Integrantes: Ariad Guerra, Javiera Zapata, Amanda Venegas, Aileen Vargas. Docentes: Carolina Pino y Felipe Roa. Ayudante: Santiago Gaete.
- No sé programar: tú escribes el código y yo pruebo y decido. Estoy aprendiendo con GitHub Desktop y VS Code.
- Mi forma de escribir es informal. Antes de hacer algo, dime en pocas líneas lo que entendiste.
- Tengo créditos limitados: responde completo y eficiente, con pocas preguntas y muchos pasos por mensaje.
- Todo tiene que ser gratis.
- NO cambies la identidad visual (título "Tupahue", tipografía Fredoka, colores, portada) sin preguntarme. Una vez cambiaste la tipografía del título y no debió pasar.
- Mi grupo también edita el index.html en GitHub: antes de modificar, revisa la última versión del repositorio y conserva sus cambios.

QUÉ ES TUPAHUE

- Plataforma web (idealmente app a futuro) de juego urbano colectivo. Grupos de hasta 6 personas recorren un lugar y resuelven misiones que nadie puede hacer solo.
- Concepto: comunidad + juego urbano, entendiendo el juego en su sentido original (Huizinga), no como algo infantil.
- Referentes: Huizinga (Homo ludens), Caillois, Debord (Teoría de la deriva), Lefebvre (El derecho a la ciudad), Montola/Stenros/Waern (Pervasive Games), McGonigal, Byung-Chul Han.
- El nombre: Tupahue es el nombre antiguo del Cerro San Cristóbal. Los puntos de la ruta se llaman "centinelas" (postes con un NFC).
- Rutas: "Taller" (demo en la facultad, la que está programada) y "La Cascada" en el cerro (próximamente): Acceso Pedro de Valdivia → Mirador Mapulemu → Jardín Mapulemu → Jardín Japonés → Paseo Metropolitano → La Cascada (Canal El Carmen).
- Estética: paleta poppy #D6533F, terracotta #87332B, whitesand #E5C1A1, ashwagandha #5C4E16, grass #84752F, wine #863B56, elderberry #5B1B3A. Tipografías Fredoka (títulos) y Nunito (texto). Montañas, teleférico, nubes, postes de centinela. Tenemos un PPT en Canva con esta estética.

CÓMO FUNCIONA EL JUEGO (versión v7)

1. Un tótem con QR abre la página. El registro (nombre, correo, mayor de 18) se pide solo la primera vez y se guarda en el celular.
2. Quien crea la sala es el Profeta (anfitrión) y comparte un código de 4 letras. Hay un modo con "jugadores simulados" para probar sola.
3. Los 6 roles se reparten solos (con menos de 6 personas, alguien tiene 2): Profeta (lee la historia, las pistas y las instrucciones), Navegador (brújula), Fotógrafo/a (cámara + IA), Agitador (acelerómetro y toques), Sonidista (micrófono, antes se llamaba "Micrófono") y Equilibrista (giroscopio).
4. El Profeta lee los roles en voz alta y después cada uno ve el suyo. Todo lo que el Profeta debe leer aparece en un recuadro claro, grande y con alto contraste.
5. En cada centinela, el sistema elige al azar quién toca el NFC. Hay respaldos: votación para pasarlo a otra persona, comodín inmediato del Profeta y botón "El sticker no respondió · ya lo toqué". En Android el NFC se lee dentro de la página; en iPhone abre una pestaña nueva, que se reconecta sola.
6. Misiones de la ruta Taller (6 NFC):
   1 Entrada (torniquetes): Equilibrio en orden. Todos presionan su número en orden mientras el Equilibrista mantiene el celular plano.
   2 Espacio libre: Cazadores de color. Tareas simultáneas por rol: el Agitador carga el flash, el Fotógrafo fotografía el color, el Equilibrista hace de trípode, el Sonidista graba un poema al color y el Navegador apunta a un punto cardinal.
   3 Escalera del fondo: Retrato colectivo. Cadena de turnos sin reloj: Navegador → Equilibrista → Agitador (cuenta 3-2-1) → Sonidista graba el grito GRITO_RETRATO → Fotógrafo dispara.
   4 Auditorio (3er piso): Colección de sonidos, con tareas simultáneas.
   5 LID: Simón dice por roles. El Profeta nombra roles en orden y cada uno hace su gesto. Secuencias de 3, 4 y 5 pasos.
   6 Sala del Taller de Interacción Digital: cierre.
   Reglas: las grabaciones valen si suenan fuerte, sin aprobación del Profeta. Si la IA no reconoce una foto 2 veces, se regala. Todos ven la lista del equipo con ✓, … y ▶️.
7. Final: pieza audiovisual en grande (fotos y audios del recorrido, se reproduce en el celular del Profeta), insignias por rol con nivel Oro, Plata o Bronce (quedan guardadas en el celular) y estadísticas (tiempo, errores, ayudas, clima, roles). La postal dibujada a mano se entrega en físico.
8. Si la página se recarga, vuelve sola a la sala.

TÉCNICA

- Un solo archivo index.html: HTML + JavaScript + Tailwind (CDN). Repositorio: https://github.com/riuzeint/TUPAHUE. Publicado en https://riuzeint.github.io/TUPAHUE/
- Salas en tiempo real con MQTT, conectado a 2 servidores públicos a la vez (HiveMQ y EMQX). Modelo anfitrión: el Profeta guarda el estado (procesar) y lo envía a todos (publicar); cada celular dibuja su pantalla (render).
- Sensores: deviceorientation, devicemotion, getUserMedia y MediaRecorder, Web NFC (Android), IA COCO-SSD (TensorFlow.js), detección de color propia y clima con Open-Meteo.
- Secciones del código: 1 contenido editable (rutas, roles, misiones, GRITO_RETRATO, SIMON_LARGOS, GESTOS, colores, sonidos, umbrales), 2 ilustraciones, 3 memoria local, 4 conexión, 5 lógica, 6 bots, 7 avisos, 8 sensores, 9 pantallas, 10 botones.
- Dibujos a mano opcionales en la carpeta img/ (logo, rol-.png, insignia-.png, arbol.png…): si el archivo existe se usa, si no aparece el dibujo por defecto. Mi grupo incrustó su propia portada (FONDO_INICIO + teleférico).
- Stickers NFC grabados con la app NFC Tools: https://riuzeint.github.io/TUPAHUE/?nfc=1 hasta ?nfc=6 (sin bloquear).
- Limitaciones: en iPhone no hay vibración ni lectura de NFC dentro de la página. El broker MQTT público es solo para pruebas.

HISTORIAL RESUMIDO

v1: exploración urbana creepy en el cerro (descartada).
v2: GPS, sonido y 5 checkpoints.
v3: salas y misiones colectivas (nombre provisorio "Arreboles").
v4: 6 roles, NFC y el diseño del grupo.
v5: textos más grandes, NFC en Android y arreglo de salas. v6: tareas por rol, comodín NFC, reconexión automática e insignias.
v7: Retrato colectivo, Simón dice, Sonidista y centinelas. Hubo un testeo en terreno con profesores. Los problemas que salieron: roles sin nada que hacer, Profeta sobrecargado, IA poco confiable y NFC trabado. Todos se corrigieron en la v6 y la v7
```

### Código entregado por IA
* [Código HTML](./htmlCode.md)
* [Código script JS ](./scriptjsCode.md)
* [CSS](./CssCode.md)

---

## Referentes y bibliografía

[Leer la investigación](./Investigacion.md)

- **Huizinga, J. (1938). *Homo ludens*. Alianza Editorial.**

Huizinga define el juego como una acción libre, ejecutada "como si" y sentida como situada fuera de la vida corriente. Es anterior a la cultura y, de hecho, la produce. Introduce el concepto central del "círculo mágico": un espacio (físico o ideal) con reglas propias, separado de lo cotidiano, donde las jerarquías normales se suspenden.

- **Montola, M., Stenros, J., & Waern, A. (2009). *Pervasive games: Theory and design*. Morgan Kaufmann.**

Definen los juegos omnipresentes como aquellos que expanden las fronteras espaciales, temporales y sociales del juego clásico, integrando el mundo físico, elementos cotidianos y a personas que no son jugadoras (non-players).

Tomamos: los checkpoints con stickers NFC en espacios públicos del Cerro San Cristóbal (como el trayecto de La Cascada) y el uso de sensores del celular, que difuminan la línea entre realidad urbana y ficción. El cerro funciona como "tablero".

En qué nos diferenciamos: el celular es solo un puente. La atención debe quedar en los compañeros y en el entorno, no en la pantalla.

- **Debord, G. (1958). Teoría de la deriva. *Internationale Situationniste*, (2).**

La deriva es una forma de tránsito continuo por el espacio urbano que invita a abandonar las motivaciones habituales de desplazamiento (trabajo, consumo, utilidad) y a dejarse llevar por el terreno y los encuentros fortuitos.

Tomamos: en lugar de un mapa exacto, el juego usa las pistas narradas por el Profeta y las direcciones generales de la brújula del Navegador. El mapa se va desbloqueando al completar retos. Esto lleva al grupo a perderse sutilmente, observar y escuchar el lugar.

En qué nos diferenciamos: la deriva original es libre y sin estructura. La nuestra es colaborativa y guiada por roles y misiones.

- **Lefebvre, H. (1968). *El derecho a la ciudad*. Ediciones Península.**

La ciudad no es un producto ni un espacio funcional, sino una "obra" que sus habitantes deben reapropiarse, resignificar y vivir. El derecho a la ciudad es el derecho a transformar el espacio urbano y a participar en su creación.

Tomamos: el juego permite reapropiarse del espacio público y dotarlo de nuevos significados mediante la experiencia compartida, fuera de las lógicas capitalistas de tránsito.

En qué nos diferenciamos: no buscamos transformar físicamente el espacio. La resignificación ocurre desde la experiencia lúdica y comunitaria.

- **Caillois, R. (1958). *Los juegos y los hombres: La máscara y el vértigo*. Fondo de Cultura Económica.**

Clasifica los juegos en cuatro categorías: Agon (competencia), Alea (azar), Mimicry (simulación/roles) e Ilinx (vértigo).

Tomamos: Mimicry como dinámica principal, con roles como el Fotógrafo o el Micrófono que dictan el comportamiento de cada jugador. También Alea, mediante el sistema que elige al azar quién escanea el sticker NFC, para que nadie domine la experiencia ni quede aislado. Las misiones exigen cooperación (la foto del Fotógrafo solo es válida si el Equilibrista mantiene el celular nivelado).

En qué nos diferenciamos: descartamos por completo el Agon. No hay competencia, solo interdependencia.

- **McGonigal, J. (2011). *Reality is broken: Why games make us better and how they can change the world*. Penguin Press.**

Plantea que la realidad cotidiana (aislamiento, estrés, falta de recompensas intrínsecas) está "rota", y que los juegos, al ofrecer trabajo significativo, metas claras y sentido de pertenencia, pueden reparar esas fracturas sociales y mejorar el bienestar.
 
Tomamos: Tupahue como herramienta reparadora. Cada persona es indispensable para alcanzar una meta común, lo que genera recompensas intrínsecas y conexión social real.

**En qué nos diferenciamos:** usamos la tecnología para revertir la hiperindividualización que ella misma fomenta, y no para captar la atención del usuario como lo hacen las aplicaciones convencionales.

- **Han, B.-C. (2020). *La desaparición de los rituales: Una tipología del presente*. Herder Editorial.**

Sostiene que la sociedad contemporánea vive una crisis provocada por el neoliberalismo. Los rituales generan comunidad mediante prácticas simbólicas compartidas que trascienden al individuo, mejoran la salud mental y la concentración, dan arraigo y seguridad, y regulan los impulsos para una convivencia basada en el respeto.

Tomamos: entender Tupahue como un nuevo ritual, un tiempo festivo y compartido que se opone al consumo digital superficial y sin fin, y que ofrece una experiencia física, comunitaria y memorable.
 
En qué nos diferenciamos: Han analiza el ritual como fenómeno social amplio. Nosotros lo diseñamos de forma deliberada en una plataforma interactiva y de duración acotada.

### Bibliografía

- Caillois, R. (1958). *Los juegos y los hombres: La máscara y el vértigo*. Fondo de Cultura Económica.
- Debord, G. (1958). Teoría de la deriva. *Internationale Situationniste*, (2).
- Han, B.-C. (2020). *La desaparición de los rituales: Una tipología del presente*. Herder Editorial.
- Huizinga, J. (1938). *Homo ludens*. Alianza Editorial.
- Lefebvre, H. (1968). *El derecho a la ciudad*. Ediciones Península.
- McGonigal, J. (2011). *Reality is broken: Why games make us better and how they can change the world*. Penguin Press.
- Montola, M., Stenros, J., & Waern, A. (2009). *Pervasive games: Theory and design*. Morgan Kaufmann.
