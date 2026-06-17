# Guion v1 — Defensa TFG · KAOSUARINA

> **Cómo usar este guion.** Sigue tu PowerPoint (8 diapositivas). El texto en prosa es lo
> que **dices**; los bloques `▶ EJEMPLO (alargar)` son frases para extenderte mencionando
> un sistema concreto; los bloques `⏱` son notas de tiempo/ritmo; el bloque grande
> **DEMO** es la narración de qué hacer y qué explicar a fondo cuando cada cosa aparezca
> en pantalla.
>
> **Idea clave (la que pediste):** casi todo lo "de explicar" va **antes** de la demo
> (diapos 3-5). En la demo solo profundizas lo que va saliendo en pantalla.
>
> Basado en el contenido entregado a los jueces (memoria Word/PDF) — no menciono nada
> que no esté en esos documentos. Duración objetivo: **12-15 min** + preguntas.

---

## ÍNDICE RÁPIDO — qué toco en cada diapo (solo temas, sin explicación)

> Para repasar de un vistazo y saber **de qué hablo en cada diapositiva**. El desarrollo
> completo está más abajo.

**DIAPO 1 — Portada · Kaosuarina** ⏱ ~30 s
- Quién soy + título del TFG
- Qué es en una frase: roguelite top-down shooter 2D con RPG, en Java + LibGDX
- Engancha con el índice

**DIAPO 2 — Índice** ⏱ ~20 s
- Enumerar el recorrido: contexto → tecnologías → objetivos → demo → futuro → conclusiones
- Avisar: "primero la teoría, luego la demo"

**DIAPO 3 — Contexto del proyecto** ⏱ ~3-4 min *(aquí te alargas)*
- Estado del arte: 4 referentes (Vampire Survivors, Brotato, Hades, Elden Ring: Nightreign)
- Mecánicas (acciones del jugador): movimiento/apuntado, ataque por rol, habilidades Q/E, gestión de equipo, cofres, mejoras, esquiva, pausa
- Dinámicas (lo que emerge): build, sinergias, kiting, maná/cooldowns, apuesta del cofre
- Loop jugable + objetivo (sobrevivir y matar al Devastador en oleada 30; 4 jefes)
- Los 3 roles: Caballero / Mago / Tirador

**DIAPO 4 — Tecnologías y herramientas** ⏱ ~2-3 min
- Presentación: LibGDX, LWJGL3, gdx-freetype, PixelLab
- Lógica y datos: Java 8, SQLite + JDBC (DAO), Gson (JSON)
- Desarrollo: IntelliJ, Gradle, Git, DBeaver, Obsidian
- Los 7 patrones de diseño (por encima) + Object Pool como ejemplo
- (Si preguntan) por qué LibGDX y no Unity/Godot

**DIAPO 5 — Objetivos del proyecto** ⏱ ~2 min
- Prototipo jugable completo (JAR + condición de victoria)
- Rejugabilidad y builds (roles, armas, inscripciones, amuletos, mejoras, dificultades)
- Rendimiento estable (60 FPS, object pooling, rejilla espacial)
- Arquitectura mantenible (patrones + contenido en JSON)
- Persistencia (SQLite + DAO)
- Validación por datos
- Puente a la demo

**DIAPO 6 — DEMO** ⏱ ~4-5 min *(el corazón)*
- Aviso: tengo vídeo de respaldo
- Paso 1: menú y selección de personaje → *a fondo: stats en JSON (data-driven)*
- Paso 2: movimiento, auto-apuntado, oleadas → *a fondo: Strategy + 17 enemigos*
- Paso 3: subir de nivel, armas, inscripciones, equipo → *a fondo: tiers T1-T5, afijos, evolución*
- Paso 4: cofre, jefe (cambia la música), persistencia → *a fondo: SQLite + bug de balance con datos*

**DIAPO 7 — Trabajo futuro** ⏱ ~1-1:30 min
- Corto plazo: Constants a JSON, animaciones, atributo de suerte
- Medio plazo: más contenido, árbol de habilidades, escenarios/modo infinito
- Largo plazo: playtests externos, pruebas JUnit

**DIAPO 8 — Conclusiones y preguntas** ⏱ ~1 min
- Objetivos cumplidos (jugable, completable, 60 FPS, persistencia)
- Matiz honesto: el alcance fue creciendo + 3 lecciones (datos, bugs silenciosos, IA)
- Agradecimientos + abrir preguntas

---

## DIAPOSITIVA 1 — Portada · KAOSUARINA

⏱ ~30 s. Saludo y encuadre, sin prisa.

"Buenos días. Soy Milwar Chapi y os presento mi Trabajo Fin de Ciclo: **Kaosuarina**, un
videojuego de acción 2D del género *roguelite top-down shooter* con mecánicas de RPG,
desarrollado íntegramente en **Java 8** con el framework **LibGDX**.

La idea, en una frase: el jugador elige uno de tres campeones, sobrevive en una arena a
oleadas cada vez más duras, construye una build distinta en cada partida y, si llega lo
suficientemente lejos, se enfrenta al jefe final."

⏱ No te quedes en la portada: enlaza ya con el índice.

---

## DIAPOSITIVA 2 — Índice

⏱ ~20 s. Solo enumerar, da seguridad y mapa al tribunal.

"La presentación sigue este recorrido: primero el **contexto** del proyecto, después las
**tecnologías** que he usado, los **objetivos**, una **demostración en directo** del juego, el
**trabajo futuro** y, para cerrar, las conclusiones y vuestras preguntas."

> Truco: di "voy a explicar primero los sistemas y el diseño, y después lo veréis todo
> funcionando en la demo" — así justificas concentrar la teoría antes y la demo fluye.

---

## DIAPOSITIVA 3 — Contexto del proyecto (AQUÍ EMPIEZAS A ALARGAR)

⏱ ~3-4 min. Es el bloque donde más te extiendes con el "qué es y cómo está pensado".

### 3.1 Qué es y de dónde viene (estado del arte)

"El género roguelite vivió un gran auge entre 2018 y 2025 demostrando que una sola persona
puede crear un juego rejugable y viable. Kaosuarina bebe de cuatro referentes:"

▶ EJEMPLO (alargar) — di cada uno con lo que toma:
- "De **Vampire Survivors** toma el **disparo automático** y la mejora al subir de nivel."
- "De **Brotato**, la **selección de personaje** con estadísticas propias y varias armas equipables."
- "De **Hades**, la **diferenciación de estilos de juego**, que inspira mis tres roles: cuerpo a cuerpo, distancia y magia."
- "Y de **Elden Ring: Nightreign**, la **capa RPG**: armas con efectos pasivos y builds según el tipo de daño."

### 3.2 Mecánicas (las acciones del jugador)

"Las **mecánicas** son las acciones básicas que el jugador ejecuta directamente. Las principales son:"

▶ EJEMPLO (alargar) — menciónalas en cadena, son muchas y suman tiempo:
- "**Movimiento y apuntado**: te mueves con WASD por una arena circular y apuntas con el ratón; el borde te empuja suavemente al centro."
- "**Ataque según el rol**: el Caballero pega cuerpo a cuerpo, el Mago lanza proyectil o explosión de área con maná, y el Tirador dispara automáticamente. Además, **las armas equipadas auto-apuntan al enemigo más cercano**, estilo Brotato, y las habilidades Q y E van hacia el cursor."
- "**Habilidades de arma** con Q y E, que consumen maná y tienen enfriamiento."
- "**Gestión del equipo**: recoger, guardar, intercambiar o descartar armas; 2 ranuras activas y 4 de almacén, 3 de amuleto, más pergaminos de inscripción."
- "**Apertura de cofres**, **elección de mejora al subir de nivel**, **esquiva** con invulnerabilidad breve tras un golpe, y **pausa e inventario**."

### 3.3 Dinámicas (lo que emerge)

"Si las mecánicas son las acciones, las **dinámicas** son los comportamientos que emergen al
combinarlas; no se programan como tal, surgen de las decisiones del jugador. Las cinco principales:"

▶ EJEMPLO (alargar) — explica al menos dos a fondo:
- "**Construcción de la build**: como los slots son limitados y cada nivel obliga a elegir, cada partida moldeas un personaje distinto."
- "**Sinergias**: por ejemplo, el **amuleto de crítico** combinado con la mejora **Crítico Encadenado** —que amplifica cada crítico consecutivo— genera rachas que disparan el daño; por separado, cada uno aporta poco."
- "**Kiting y control del espacio**, **gestión de maná y enfriamientos**, y **la apuesta del cofre**: si ninguna recompensa convence, puedes rebarajar gastando fichas."

### 3.4 Loop jugable y personajes

"El **objetivo** es sobrevivir a oleadas cada vez más numerosas y derrotar al jefe final, el
**Devastador del Caos**, que aparece en la **oleada 30**. Antes hay otros tres jefes, en las
oleadas 10, 14 y 16 — en total **cuatro jefes**."

▶ EJEMPLO (alargar) — los tres roles, una frase cada uno:
- "El **Caballero** es el tanque cuerpo a cuerpo: mucha vida y una pasiva que acumula armadura al recibir daño."
- "El **Mago** es frágil pero versátil: ataca con maná y sus proyectiles rebotan al enemigo más cercano."
- "El **Tirador** es el más rápido: dispara automáticamente y acumula combo con las bajas encadenadas."

"El núcleo del bucle es la tensión entre dos fuerzas que crecen a la vez: **tu poder**, que sube
con el nivel y el equipo, y **la amenaza**, que escala con cada oleada."

---

## DIAPOSITIVA 4 — Tecnologías y herramientas

⏱ ~2-3 min. Aquí demuestras competencia técnica; menciona el "por qué" de cada elección.

"Todo el proyecto gira en torno a Java y su ecosistema, por la familiaridad del ciclo y el
control que da sobre el código."

▶ EJEMPLO (alargar) — agrupa en tres bloques como en la memoria:
- "**Presentación**: **LibGDX 1.14.0** para el renderizado 2D con SpriteBatch y cámaras; **LWJGL3** como backend de escritorio; **gdx-freetype** para las fuentes con soporte de español; y **PixelLab** para generar los sprites de los personajes y los enemigos en pixel art."
- "**Lógica y datos**: **Java 8** como lenguaje; **SQLite** embebido vía **sqlite-jdbc** con patrón DAO; y **Gson** para leer los catálogos de contenido en JSON."
- "**Desarrollo y documentación**: **IntelliJ IDEA**, **Gradle** con gdx-liftoff para generar el JAR, **Git**, **DBeaver** para inspeccionar la base de datos y **Obsidian** como base de conocimiento."

▶ EJEMPLO (alargar) — el dato que impresiona, los patrones:
"A nivel de arquitectura he aplicado **siete patrones de diseño** documentados: Factory,
Strategy, Facade, DAO, Object Pool, Singleton y una máquina de estados. Por ejemplo, el
**Object Pool** es el que me permite tener cientos de balas y enemigos a 60 FPS sin tirones,
porque no creo ni destruyo objetos dentro del bucle de juego."

> Por qué LibGDX y no Unity/Godot (por si lo preguntan o para alargar): "Es un framework, no
> un motor con editor, así que controlo cada línea del bucle, el render y las colisiones —
> justo lo que quería demostrar en un TFG de programación."

---

## DIAPOSITIVA 5 — Objetivos del proyecto

⏱ ~2 min. Recorre los objetivos enlazándolos a sistemas reales (para que no suene a lista).

"Me marqué seis objetivos, y cada uno se traduce en un sistema del juego:"

▶ EJEMPLO (alargar) — di el objetivo + su prueba:
- "**Prototipo jugable completo**: un JAR multiplataforma con un bucle cerrado y condición de victoria, derrotar al Devastador en la oleada 30."
- "**Rejugabilidad y builds**: 3 roles, 30 armas en cinco niveles de calidad, 9 inscripciones, 12 amuletos, 29 mejoras y 3 dificultades — una build distinta cada partida."
- "**Rendimiento estable**: 60 FPS con cientos de entidades, gracias al object pooling y a una **rejilla espacial** que optimiza las colisiones."
- "**Arquitectura mantenible**: responsabilidad única, los siete patrones y el contenido externalizado en JSON, que permite añadir armas o enemigos sin tocar la lógica."
- "**Persistencia de datos**: SQLite con patrón DAO para el historial, el ranking y la meta-progresión."
- "**Validación por datos**: probar con evidencia objetiva de la base de datos, no con impresiones."

> Frase puente hacia la demo: "Y todo esto se entiende mejor viéndolo, así que paso a la
> **demostración en directo**."

---

## DIAPOSITIVA 6 — DEMO (aquí PROFUNDIZAS lo que aparece)

⏱ ~4-5 min. Es el corazón. Ya has explicado los sistemas; ahora los señalas funcionando.
**Regla:** explica cada sistema **en el momento exacto** en que aparece en pantalla.

> [!warning] Antes de empezar
> "Tengo un **vídeo de respaldo** preparado por si fallara algo técnico." (Dilo, da tranquilidad.)

### Paso 1 — Menú y selección de personaje
*(Al mostrar la pantalla de selección)*
"Aquí elijo rol y dificultad. Fijaos en las **tres cartas**: cada rol muestra sus estadísticas
base y su **reliquia**, la pasiva única. Voy a coger al **[Tirador/Mago/Caballero]** en dificultad
**[Normal]**." 

▶ A FONDO (al elegir): "Los stats de cada personaje no están escritos en el código, salen de
un **fichero JSON** que carga el juego al arrancar — esto es parte del diseño data-driven."

### Paso 2 — Gameplay base: movimiento, ataque y oleadas
*(Ya en la arena)*
"Me muevo con WASD y, como veis, el arma **auto-apunta** sola al enemigo más cercano. Las
oleadas van llenando la arena de enemigos cada vez más numerosos."

▶ A FONDO (cuando haya varios enemigos): "Cada tipo de enemigo se comporta distinto —unos
persiguen, otros mantienen distancia y disparan, otros se teletransportan—. Eso está
implementado con el patrón **Strategy**: cada enemigo tiene su propio comportamiento, sin un
único condicional gigante. En total hay **17 tipos** de enemigo."

### Paso 3 — Subir de nivel, armas, inscripciones y equipo
*(Al subir de nivel — aparece el panel de mejoras)*
"Al subir de nivel elijo una de **tres mejoras**, y si ninguna me convence puedo **rebarajar** una
vez por partida. Aquí se construye la build."

*(Al recoger un arma)*
"Esto es un **drop** de arma. Tengo 2 ranuras activas y 4 de almacén, accesibles con TAB."

▶ A FONDO (al recoger): "Las armas salen con **niveles de calidad T1 a T5** y **afijos**
aleatorios, y hay un **sesgo de rol**: al Tirador le caen más armas a distancia. Si recojo un
arma igual a una que ya tengo, **evoluciona** a una versión mejorada. Y los **pergaminos de
inscripción** —por ejemplo la ígnea, que aplica quemadura— le dan efectos pasivos."

### Paso 4 — Cofre, jefe y persistencia
*(Al abrir un cofre)*
"El **cofre del Caos** ofrece tres recompensas mixtas; puedo rebarajar gastando **fichas de
meta-progresión**, que se conservan entre partidas."

*(Al aparecer un jefe — cambia la música)*
"Atentos a la **música**: cambia automáticamente al aparecer un jefe. Este es el **[Guardián /
Arquero / Fragmentado]**; tiene **fases** que se aceleran al perder vida."

▶ A FONDO (al morir el jefe o al terminar): "Cuando termina una partida, todo queda
registrado en la **base de datos SQLite**: rol, puntuación, tiempo, nivel y las bajas por tipo
de enemigo. Esto no es solo para el ranking — me sirvió para **detectar bugs de balance con
datos**. Por ejemplo, un patrón de muertes en las oleadas 7 a 10 me reveló que la dificultad
escalaba mal, lo corregí y lo reverifiqué con nuevas partidas."

> Si el tiempo aprieta: salta a mostrar la **pantalla de récords** (lee de la BD) y cierra.

---

## DIAPOSITIVA 7 — Trabajo futuro

⏱ ~1-1:30 min. Demuestra que conoces los límites del proyecto.

"De cara al futuro contemplo varias líneas:"

▶ EJEMPLO (alargar) — agrupa en plazos como la diapo:
- "**Corto plazo**: externalizar la configuración de `Constants` a JSON para ajustar el balance sin recompilar, animaciones por acción para los personajes y un atributo de **suerte** que influya en el botín."
- "**Medio plazo**: más contenido —enemigos, roles, jefes y armas—, un **árbol de habilidades** persistente y nuevos escenarios como mapas procedurales o un modo infinito."
- "**Largo plazo**: playtests con jugadores externos y una **suite de pruebas automatizadas con JUnit** para el daño, el escalado y la lógica de inventario."

---

## DIAPOSITIVA 8 — Conclusiones, agradecimientos y preguntas

⏱ ~1 min. Cierre firme y honesto.

"Para cerrar: **los objetivos se han cumplido**. El juego es jugable y completable, con
partidas registradas hasta la oleada 30, rendimiento estable a 60 FPS y persistencia
funcionando de principio a fin."

▶ EJEMPLO (alargar) — el matiz honesto y las lecciones (queda muy bien ante un tribunal):
"El único matiz honesto es que **el alcance fue creciendo** durante el desarrollo: alcancé pronto
un producto mínimo viable y, al ver que funcionaba, fui ampliando. Tres lecciones que me llevo:
los **datos** son la mejor herramienta para ajustar el balance; los bugs más peligrosos son los
**silenciosos**, los que no dan aviso; y la **IA** acelera el desarrollo pero no sustituye la
validación del diseñador."

"Y poco más. Gracias por vuestra atención. **Quedo a vuestra disposición para las preguntas.**"

---

## CHULETA RÁPIDA (mirar de reojo)

| Dato | Valor |
|---|---|
| Roles | 3 (Caballero, Mago, Tirador) |
| Enemigos | 17 tipos + **4 jefes** (oleadas 10/14/16/30) |
| Armas | 30 (T1–T5) · 6 evoluciones |
| Inscripciones / Amuletos / Mejoras | 9 / 12 / 29 |
| Dificultades | 3 (Normal, Brutal, Caos) |
| Victoria | derrotar al Devastador en la **oleada 30** |
| Patrones | 7 (Factory, Strategy, Facade, DAO, Object Pool, Singleton, FSM) |
| Stack | Java 8 · LibGDX 1.14.0 · LWJGL3 · SQLite/JDBC · Gson · Gradle |

### Frases-salvavidas si te bloqueas
- *Transición:* "Y esto enlaza con el siguiente punto…"
- *Si falla la demo:* "Para no perder tiempo, paso al vídeo de respaldo que tengo preparado."
- *Si no sabes una respuesta:* "Es una muy buena observación; en la versión actual lo resolví así… y como mejora futura se podría…"

---

## ANEXO — LOS 7 PATRONES DE DISEÑO (para explicarlos con TUS palabras)

> Esto **no se recita** en la exposición; es para que los entiendas y, si el tribunal
> pregunta, los expliques con naturalidad. Para cada uno: **qué es** (en cristiano),
> **dónde está en Kaosuarina** y una **frase modelo** que puedes soltar tal cual.
> Si solo te aprendes uno bien, que sea **Object Pool** (es el que más impresiona y el
> que justifica los 60 FPS).

### 1) Object Pool (agrupación de objetos) — *el estrella*
- **Qué es:** en lugar de crear y destruir objetos constantemente, los **creo todos una vez
  al principio** y los voy **reciclando**. Cada objeto tiene un flag `active`: cuando una bala
  "muere", no la destruyo, la marco como inactiva y la reutilizo para el siguiente disparo.
- **Por qué:** crear y destruir objetos en cada frame haría trabajar al **recolector de basura
  de Java**, y eso provoca tirones. Con el pool, **cero recolección de basura dentro del bucle**.
- **Dónde:** todas las clases `*Pool` — balas, enemigos, zonas de daño, partículas y armas.
- **Frase modelo:** *"Para mantener 60 FPS con cientos de balas y enemigos en pantalla, no
  creo ni destruyo objetos dentro del bucle: los pre-creo al arrancar y los reciclo con un
  flag de activo. Así el recolector de basura de Java no se dispara y no hay tirones."*

### 2) Strategy (estrategia) — *comportamiento intercambiable*
- **Qué es:** en vez de un `if/switch` gigante que diga "si el enemigo es de tipo A haz esto,
  si es B haz lo otro", cada comportamiento es **un objeto aparte** y al enemigo le **asigno**
  el que toque. El enemigo no sabe qué hace, solo ejecuta la estrategia que tiene puesta.
- **Dónde:** `EnemyBehavior` / `EnemyBehaviors` (la IA de los 17 enemigos: unos persiguen,
  otros mantienen distancia, otros se teletransportan), y también en las **reliquias**, las
  **inscripciones** y el modo de ataque de cada **rol**.
- **Frase modelo:** *"Cada tipo de enemigo tiene su propio comportamiento como objeto
  independiente; se lo asigno al activarlo. Así evito un condicional enorme por frame y añadir
  un enemigo nuevo es escribir su estrategia, sin tocar el resto."*

### 3) Factory (factoría) — *crear objetos complejos de forma uniforme*
- **Qué es:** un sitio único y con un nombre claro que se encarga de **construir** objetos que
  por dentro son complicados, para no repetir esa lógica por todas partes.
- **Dónde:** `Role` (métodos `caballero()`, `mago()`, `shooter()`), `WeaponDropper` y
  `WeaponInstanceFactory` (que fabrica un arma con su daño y sus afijos aleatorios al caer).
- **Frase modelo:** *"Cuando cae un arma, una factoría se encarga de montarla: tira su nivel
  de calidad, sus afijos y su daño efectivo. El resto del código pide 'dame un arma' sin
  preocuparse de cómo se construye."*

### 4) Facade (fachada) — *un punto único por subsistema*
- **Qué es:** una **puerta de entrada única** a un subsistema complejo. El resto del juego
  habla con esa puerta, no con las tripas de dentro.
- **Dónde:** `CollisionManager` (todas las colisiones pasan por aquí), `AudioManager` (toda la
  música y sonido) y `DBManager` (toda la base de datos).
- **Frase modelo:** *"Todas las colisiones del juego pasan por una única clase fachada. Si
  mañana cambio cómo detecto colisiones por dentro, solo toco ahí; el resto del código ni se
  entera."*

### 5) DAO + VO (objeto de acceso a datos) — *aislar el acceso a la base de datos*
- **Qué es:** separo la lógica del juego del **acceso a la base de datos**. El DAO es el que
  sabe de SQL y JDBC; el juego solo le dice "guarda esta partida" o "dame los récords".
- **Dónde:** `RunDAO` (el contrato/interfaz), `RunDAOImpl` (la implementación con JDBC) y
  `RunVO` (el objeto que transporta los datos de una partida).
- **Frase modelo:** *"El juego nunca escribe SQL directamente: se lo pide al DAO. Si cambiara
  de SQLite a otra base de datos, solo reescribo la implementación del DAO, no el juego."*

### 6) Singleton (instancia única) — *un recurso global compartido*
- **Qué es:** una clase de la que **solo existe una instancia** en todo el programa, accesible
  desde cualquier sitio. Útil para recursos que deben ser únicos y compartidos.
- **Dónde:** `DataManager` (carga todos los catálogos JSON una vez y los sirve), `FontManager`
  (las 5 fuentes, generadas una sola vez) y `WeaponInstanceFactory`.
- **Frase modelo:** *"Las fuentes y los catálogos de contenido se cargan una sola vez al
  arrancar y se comparten en todo el juego mediante un singleton; no tiene sentido tener
  copias duplicadas de algo que es global."*

### 7) State / FSM (máquina de estados) — *un solo estado activo a la vez*
- **Qué es:** la partida está siempre en **un único estado** (jugando, subiendo de nivel,
  inventario, pausa, game over…) y solo puede pasar de uno a otro por transiciones definidas.
  Sustituí varios booleanos sueltos (que podían contradecirse) por un único enum de estado.
- **Dónde:** el enum `GameState`, y a nivel de pantallas el patrón `Screen` de LibGDX.
- **Frase modelo:** *"Antes tenía varios booleanos para saber si estaba en pausa, en el panel
  de mejoras, etc., y podían entrar en conflicto. Lo unifiqué en una máquina de estados: solo
  hay un estado activo a la vez, lo que elimina bugs de overlays superpuestos."*

> **Si te preguntan "¿por qué tantos patrones?":** *"No los metí por meter; cada uno resuelve
> un problema real que me apareció: el pool por el rendimiento, Strategy por la variedad de
> enemigos sin condicionales, el DAO por aislar la base de datos… Son la forma estándar de
> resolver esos problemas y hacen el código más mantenible y ampliable."*

---

## ANEXO — RESPUESTAS A PREGUNTAS PROBABLES (apoyo, no se recita)

> Material para responder con soltura si el tribunal pregunta. No forma parte del discurso.

### ¿Qué es el SpatialGrid? (la rejilla espacial)
- **No es un patrón de diseño**, es una **estructura de datos** para optimizar las colisiones
  — lo que en motores se llama **fase amplia / *broad-phase***.
- **Cómo va:** divido la arena en **celdas de 200 unidades**; cada frame coloco a cada enemigo
  en su celda (un `HashMap` celda → lista de enemigos). Cuando una bala comprueba colisión, en
  vez de mirar a **todos** los enemigos solo mira los de **su celda y las de alrededor** (un
  vecindario de 3×3 como mucho). El `CollisionManager` hace el chequeo fino (círculo vs
  círculo) solo sobre esos pocos candidatos.
- **Idea clave:** *el SpatialGrid descarta rápido, el CollisionManager confirma.*
- **Por qué importa:** sin rejilla, N balas × M enemigos son decenas de miles de comprobaciones
  por frame; con ella el coste pasa de **cuadrático a casi lineal**. Junto al object pooling, es
  lo que sostiene los **60 FPS** con la pantalla llena.
- **Frase salvavidas:** *"Es una rejilla que agrupa a los enemigos por zona para que cada bala
  solo compruebe colisión con los que tiene cerca, no con todos."*

### ¿Qué metodología seguiste? (Kanban + WIP 1 + devlog + Git)
- **Kanban, no Scrum:** flujo **continuo** de tareas que avanzan por estados
  (`backlog → en progreso → revisión → hecha`), priorizadas en *imprescindible / recomendable /
  deseable*. Sin sprints de duración fija — en mis ficheros "sprint" significa **iteración**.
- **WIP 1 (Work In Progress = 1):** límite de **una sola tarea en progreso a la vez**. Al ser
  **un único desarrollador**, cierro una antes de abrir la siguiente; evita dispersión.
- **Devlog en Obsidian:** diario por sesión con decisiones y pendientes, junto al tablero y
  `sprint-status.yaml`. Una tarea se daba por **hecha** solo cuando *compilaba + estaba
  verificada (jugando o con datos de la BD) + anotada en el devlog*.
- **Control de versiones:** **Git** — historial de commits, poder volver atrás, registro de
  cada cambio.
- **Frase modelo:** *"Trabajé con Kanban, no Scrum: flujo continuo de tareas por estados, con
  un límite WIP de 1 al ser un solo desarrollador; tablero y devlog en Obsidian, y el código
  bajo control de versiones con Git. Una tarea solo se cerraba al compilar, verificarla y
  anotarla."*
- **Si preguntan "¿por qué Kanban y no Scrum?":** *"Scrum está pensado para equipos con roles
  y ceremonias; siendo una sola persona esa estructura sobra. Kanban con WIP 1 me daba control
  del flujo sin la burocracia de un equipo."*

---

*Guion v1 — alineado con el PowerPoint (8 diapos) y el contenido de la memoria Word/PDF.*
