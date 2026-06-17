# Kaosuarina — README del Proyecto

> **Kaosuarina** es un videojuego *roguelite top-down shooter* con mecánicas RPG, desarrollado en **Java 8** con el framework **LibGDX 1.14.0**. El jugador elige entre tres roles (Caballero, Mago, Tirador), sobrevive a oleadas infinitas de enemigos con disparo y apuntado automáticos, sube de nivel, elige mejoras acumulativas y derrota a una secuencia de jefes hasta la **victoria en la oleada 30**. No requiere instalación ni servidor externo.

Proyecto Fin de Ciclo (DAM) · Versión **1.0.0** · Junio 2026

---

## 1. Inicio rápido (jugar ya)

El ejecutable precompilado está en esta misma carpeta: **`Kaosuarina.jar`**.

```bash
java -jar Kaosuarina.jar
```

O simplemente **doble clic** sobre `Kaosuarina.jar` si Java está asociado a los ficheros `.jar`.

Requiere **Java 8 o superior** instalado. Comprobar con:

```bash
java -version
```

Si no está instalado, descargar desde https://adoptium.net

> El JAR es *fat jar*: incluye LibGDX, las librerías nativas de LWJGL3, SQLite, Gson y todos los assets (sprites y JSON de datos). No necesita ningún otro fichero para arrancar.

---

## 2. Requisitos del sistema

| Componente | Mínimo |
|---|---|
| Sistema operativo | Windows 10 / macOS 12 / Linux (Ubuntu 20.04+) |
| Java | **JRE 8** o superior (JDK si se compila desde fuente) |
| RAM | 512 MB libres |
| GPU | OpenGL 2.0 (cualquier equipo de 2012 en adelante) |
| Disco | ~80 MB (JAR + base de datos generada) |

---

## 3. Tecnología utilizada

| Capa | Tecnología | Versión |
|---|---|---|
| Lenguaje | Java | **8** (source/target 1.8) |
| Framework de juego | **LibGDX** | 1.14.0 |
| Plataforma escritorio | LWJGL3 (vía LibGDX) | 1.14.0 |
| Física | Box2D | 1.14.0 |
| Base de datos | **SQLite** embebido | — |
| Driver JDBC | `org.xerial:sqlite-jdbc` | 3.45.3.0 |
| Parsing de datos | Google Gson | 2.10.1 |
| Build | **Gradle** (wrapper incluido) | 8.x |
| Scaffolding | gdx-liftoff | 1.14.0 |
| Sprites | PixelLab (generación de pixel art) | — |

> No usa Unity ni Unreal. LibGDX es un framework Java puro; todas las dependencias se resuelven por Gradle desde Maven Central. No hay servidor externo: la persistencia es **SQLite embebido**.

---

## 4. Estructura de la entrega

```
TFG_FINAL_MILWAR/
│
├── Kaosuarina.jar                                   ← Ejecutable (listo para jugar)
├── README.md                                        ← Este documento
│
├── Plantilla_Memoria_Proyecto-Fin-Ciclo_GDD_MILWAR.docx   ← Memoria técnica (Word)
├── Plantilla_Memoria_Proyecto-Fin-Ciclo_GDD_MILWAR.pdf    ← Memoria técnica (PDF)
├── Presentaci_n_TFG_PowerPoint.pptx                       ← Presentación de defensa
│
└── PROYECTO_TFG_KAUSARINA/        ← Workspace completo del proyecto
    ├── A_Game_Kaosuarina/         ← Código fuente del juego (LibGDX/Java)
    │   ├── core/                  ← Toda la lógica del juego
    │   │   └── src/main/java/com/milwar/kaosuarina/
    │   ├── lwjgl3/                ← Módulo de escritorio (launcher)
    │   ├── assets/                ← Sprites + game_data_json/ (config data-driven)
    │   ├── gradlew / gradlew.bat  ← Wrapper Gradle (Linux-mac / Windows)
    │   └── settings.gradle
    ├── Kausarina_Vault/           ← Base de conocimiento Obsidian (GDD + sesiones)
    ├── Code_Game/                 ← Framework de agentes de desarrollo
    └── *.md                       ← Documentos de apoyo (GDD, sprints, diagramas, anexos)
```

---

## 5. Compilar desde el código fuente

Todo el código está en `PROYECTO_TFG_KAUSARINA/A_Game_Kaosuarina/`. No hace falta instalar Gradle: el proyecto incluye el *wrapper*.

```bash
cd PROYECTO_TFG_KAUSARINA/A_Game_Kaosuarina
```

| Acción | Windows | Linux / macOS |
|---|---|---|
| Ejecutar el juego | `gradlew.bat lwjgl3:run` | `./gradlew lwjgl3:run` |
| Generar el JAR | `gradlew.bat lwjgl3:jar` | `./gradlew lwjgl3:jar` |
| Solo compilar | `gradlew.bat core:compileJava` | `./gradlew core:compileJava` |
| Limpiar build | `gradlew.bat clean` | `./gradlew clean` |

La primera ejecución descarga las dependencias de Maven Central (~50 MB); las siguientes son inmediatas (`--offline` si ya están en caché).

El JAR generado aparece en:

```
lwjgl3/build/libs/KAOSUARINA-1.0.0.jar
```

Para distribuirlo, renombrar a `Kaosuarina.jar` (es el que está en la raíz de esta entrega).

---

## 6. Controles

| Entrada | Acción |
|---|---|
| `WASD` | Mover personaje |
| `Ratón` | Apuntar |
| `Clic izquierdo` | Ataque ligero (Caballero / Mago) |
| `Clic derecho` | Ataque pesado (Caballero / Mago) |
| `Q` / `E` | Activar skill del arma del slot 1 / slot 2 (apunta al cursor) |
| `TAB` | Abrir / cerrar inventario |
| `X` | Descartar arma nueva |
| `1` / `2` / `3` | Elegir mejora al subir de nivel / slot de equipamiento |
| `ENTER` / `SPACE` | Confirmar |
| `R` | Jugar de nuevo · `L` Clasificación · `C` Créditos · `ESC` Menú |

> **Apuntado automático:** las armas **equipadas** disparan solas al enemigo más cercano dentro de su rango (estilo *Brotato*); el ratón solo se usa si no hay enemigos en rango. Las skills `Q`/`E` se lanzan hacia el cursor.

---

## 7. Contenido del juego

- **3 roles jugables:** Caballero (HP 200, Def 20, arco melee), Mago (HP 85, regen maná 3,5/s, bolt + blast), Tirador (HP 80, vel 340, disparo doble auto).
- **3 dificultades:** Normal / Brutal / Caos (escalado de profundidad e intensidad de oleadas; los modos altos arrancan élites antes).
- **17 tipos de enemigo** + jefes en oleadas **10, 14, 16 y 30** (victoria al derrotar el último de la oleada 30).
- **30 armas** en 6 cadenas de evolución, con tiers T1–T5 y 9 inscripciones acumulables.
- **29 mejoras** roguelite (4 sinergias, 1 reroll por run) y **12 amuletos** (3 ranuras).
- **Meta-progresión:** fichas (tokens) ganadas al final de cada run y persistidas en SQLite.
- Arena circular con empuje suave en el borde, invulnerabilidad post-golpe de 1 s con parpadeo.

---

## 8. Base de datos

| Parámetro | Valor |
|---|---|
| Motor | SQLite (embebido, sin servidor) |
| Driver | `org.xerial:sqlite-jdbc:3.45.3.0` |
| Fichero | `kaosuarina.db` (junto al ejecutable / raíz del proyecto) |
| Creación | Automática al primer arranque |
| Datos | runs, kills, upgrades, reliquias, armas y fichas de meta-progresión |

Si se borra `kaosuarina.db`, se regenera vacío en el siguiente arranque (se pierde la clasificación). El fallo de BD es silencioso: el juego sigue funcionando aunque no pueda guardar.

---

## 9. Solución de problemas

| Síntoma | Solución |
|---|---|
| `UnsupportedClassVersionError` | El JAR requiere JRE 8+. Actualizar Java (https://adoptium.net). |
| Doble clic no abre el JAR | Windows: clic derecho → *Abrir con* → Java Platform SE Binary. Linux: `sudo apt install default-jre`. |
| Pantalla negra al arrancar | GPU sin OpenGL 2.0: `java -jar Kaosuarina.jar -Dorg.lwjgl.opengl.Display.allowSoftwareOpenGL=true` |
| `UnsatisfiedLinkError` | Usar el JAR de `lwjgl3:jar` (fat jar con nativos), no el del módulo `core`. |
| Gradle descarga lento | Normal la primera vez (~50 MB). Después `gradlew --offline`. |
| No guarda la partida | El directorio de ejecución debe tener permisos de escritura para crear `kaosuarina.db`. |

---

## 10. Información de versión

| Campo | Valor |
|---|---|
| Nombre | Kaosuarina |
| Versión | 1.0.0 |
| Build | Junio 2026 |
| Paquete raíz | `com.milwar.kaosuarina` |
| Autor | MILWAR — *(completar nombre del alumno)* |
| Centro | IES Virgen de la Paloma — CFGS DAM |
| Licencia | Uso educativo (TFG) |

---

*Documentación técnica completa en `PROYECTO_TFG_KAUSARINA/` (GDD en `Kausarina_Vault/Proyectos/Kaosuarina.md`) y en la memoria `Plantilla_Memoria_Proyecto-Fin-Ciclo_GDD_MILWAR.pdf`.*
