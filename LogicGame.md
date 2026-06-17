# LogicGame — Lógica completa de Kaosuarina

> Documento técnico de referencia generado a partir del **código fuente real** del proyecto
> (`A_Game_Kaosuarina/core/src/main/java/com/milwar/kaosuarina/` + `lwjgl3/`).
> Fiel al código: nombres de paquetes, clases y métodos respetados. Lo que no esté en el
> código se marca como **[NO DOCUMENTADO]**.
>
> Versión del análisis: 2026-06-15 · Java 8 · LibGDX 1.14.0 · LWJGL3 · SQLite (sqlite-jdbc) · Gson

---

## 1. ÁRBOL DEL PROYECTO

```
A_Game_Kaosuarina/
├── lwjgl3/  (módulo de escritorio)
│   └── com.milwar.kaosuarina.lwjgl3
│       ├── Lwjgl3Launcher          ← main(): arranca Lwjgl3Application
│       └── StartupHelper           ← relanza la JVM (-XstartOnFirstThread macOS / fix Windows)
│
└── core/  (módulo de juego)  com.milwar.kaosuarina
    ├── KaosuarinaGame              ← extends Game; setScreen(LoadingScreen)
    │
    ├── screens
    │   ├── GameScreen              ← bucle principal del juego (1755 líneas)
    │   ├── LevelUpScreen           ← overlay de selección de mejora
    │   ├── CharacterSelectScreen   ← selección de rol + dificultad
    │   ├── MainMenuScreen          ← menú principal
    │   ├── LoadingScreen           ← carga por pasos (barra de progreso)
    │   ├── WinScreen               ← pantalla de victoria
    │   ├── GameOverScreen          ← pantalla de derrota
    │   ├── LeaderboardScreen       ← marcador de récords (top 10)
    │   ├── CreditsScreen           ← créditos
    │   ├── Difficulty              ← enum NORMAL / BRUTAL / CAOS
    │   ├── GameState               ← snapshot del estado de la partida
    │   └── managers
    │       ├── SpawnManager        ← spawning de oleadas + escalado por profundidad
    │       └── BossManager         ← lógica de jefes (oleadas 10/14/16/30)
    │
    ├── entities
    │   ├── Player                  ← jugador (movimiento, ataques, stats, upgrades)
    │   ├── Enemy                   ← enemigo (17 tipos + jefes; IA, daño, estados)
    │   ├── EnemyBehavior           ← interfaz Strategy de IA de enemigo
    │   ├── EnemyBehaviors          ← factoría/registro de comportamientos
    │   ├── Bullet / BulletPool     ← balas del jugador + pool
    │   ├── EnemyBullet / EnemyBulletPool ← balas enemigas + pool
    │   ├── Enemy ... EnemyPool     ← pool de enemigos
    │   ├── Projectile / ProjectilePool   ← proyectil genérico base + pool
    │   └── DamageZone / DamageZonePool   ← zonas de daño persistentes + pool
    │
    ├── systems
    │   ├── UpgradeManager          ← 29 mejoras, sinergias, reroll, filtro por rol
    │   ├── Upgrade                 ← definición de una mejora
    │   └── PlayerStats             ← DTO de estadísticas del jugador
    │
    ├── roles
    │   └── Role                    ← factoría de roles (caballero/mago/tirador)
    │
    ├── reliquias
    │   ├── Reliquia                ← clase base de reliquia (pasiva de rol)
    │   ├── ReliquiaCaballero       ← Fortaleza Reactiva
    │   ├── ReliquiaMago            ← Resonancia Caótica
    │   └── ReliquiaTirador         ← Momentum de Combate
    │
    ├── weapons
    │   ├── Weapon                  ← clase base de arma
    │   ├── WeaponNormal            ← arma de ataque básico (auto-fire/melee/bolt)
    │   ├── WeaponSkill             ← arma de habilidad (Q/E, maná + cooldown)
    │   ├── WeaponPool              ← pool de armas
    │   ├── WeaponDropper           ← generación T1–T5 con afijos y sesgo por rol
    │   ├── WeaponEvolutionCatalog  ← cadenas de evolución
    │   ├── WeaponType / WeaponCategory ← enums de tipo/categoría
    │   ├── Inscription             ← interfaz de inscripción (efecto pasivo)
    │   ├── InscriptionPool         ← pool de las 9 inscripciones
    │   └── inscriptions
    │       ├── InscripcionIgnea          (IGN — quemadura)
    │       ├── InscripcionVampirica      (VAM — robo de vida)
    │       ├── InscripcionVampiricaMana  (VMP_MANA)
    │       ├── InscripcionDelEco         (ECO) + EchoQueue
    │       ├── InscripcionDeVacio        (VAC)
    │       ├── InscripcionSismica        (SIS — aturdimiento)
    │       ├── InscripcionDelCaos        (CAO)
    │       ├── InscripcionResonante      (RES — rebote)
    │       └── InscripcionEspectral      (ESP)
    │
    ├── items
    │   ├── AmuletType              ← enum de 12 amuletos
    │   └── AmuletPool              ← pool/registro de amuletos
    │
    ├── ui
    │   ├── HUD                     ← HUD + todos los overlays (1458 líneas)
    │   ├── HudWidgets              ← widgets reutilizables (barras de estado)
    │   └── FontManager             ← singleton de fuentes (FreeType)
    │
    ├── utils
    │   ├── Constants               ← todas las constantes de gameplay
    │   ├── CollisionManager        ← fachada estática de colisiones (usa SpatialGrid)
    │   ├── SpatialGrid             ← rejilla espacial hash (broad-phase O(n))
    │   ├── DamageType              ← enum FISICO/MAGICO/A_DISTANCIA/FUEGO/VENENO/CAOS
    │   ├── StatusEffect            ← BURN / POISON
    │   ├── Movement                ← helpers de movimiento (seek/flee/orbit)
    │   ├── AutoAim                 ← auto-apuntado por rango (reutilizable)
    │   ├── RNG                     ← generador aleatorio con semilla
    │   ├── RenderCull              ← culling de render
    │   ├── Particle / ParticlePool ← partículas + pool
    │   ├── Assets                  ← carga de assets por pasos
    │   ├── AudioManager            ← música y SFX
    │   ├── AnimationSheets / SpriteSheets / SharedTextures ← sprites y texturas
    │   ├── EnemySprites / ItemSprites ← sprites procedurales/cargados
    │
    ├── data
    │   ├── DataManager             ← carga de catálogos JSON (Gson)
    │   ├── WeaponInstance          ← instancia de arma generada
    │   ├── WeaponInstanceFactory   ← factoría de instancias de arma
    │   ├── RolledAffix             ← afijo tirado para una instancia
    │   └── model                   ← POJOs de los catálogos JSON
    │       ├── EnemyData, EnemyAttackData, EnemyAttackPoolData, EnemyLootData,
    │       │   EnemyImmunityData, EnemyResistanceData, LootTableEntryData,
    │       │   DepthScalingData, BossPhaseData
    │       ├── WeaponData, WeaponTypeData, WeaponAffixData, TierData, SkillData,
    │       │   EffectData, DamageTypeData, CharacterData, PlayerAttributeData
    │       └── AmuletData
    │
    └── db
        ├── DBConnection            ← factoría de conexión SQLite (ruta única)
        ├── DBManager               ← persistencia (runs, kills, tokens)
        ├── dao/RunDAO              ← interfaz DAO
        ├── dao/impl/RunDAOImpl     ← implementación JDBC
        └── vo/RunVO               ← value object de una partida
```

---

## 2. ÍNDICE

1. **Árbol del proyecto**
2. **Índice**
3. **Desglose por paquetes**
   - 3.1. Raíz — `com.milwar.kaosuarina` (`KaosuarinaGame`)
   - 3.2. `lwjgl3` — arranque de escritorio
   - 3.3. `screens` — pantallas y máquina de pantallas
   - 3.4. `screens.managers` — spawning y jefes
   - 3.5. `entities` — entidades y pools
   - 3.6. `systems` — mejoras y estadísticas
   - 3.7. `roles` — factoría de roles
   - 3.8. `reliquias` — pasivas de rol
   - 3.9. `weapons` — armas, dropper y evolución
   - 3.10. `weapons.inscriptions` — inscripciones
   - 3.11. `items` — amuletos
   - 3.12. `ui` — HUD y fuentes
   - 3.13. `utils` — colisiones, rejilla, RNG, partículas, audio, sprites
   - 3.14. `data` + `data.model` — catálogos JSON
   - 3.15. `db` — persistencia SQLite (DAO)
4. **Desarrollo en profundidad de los sistemas clave**
   - 4.1. Bucle de juego (game loop) y máquina de pantallas
   - 4.2. Object pooling
   - 4.3. Detección de colisiones + rejilla espacial (SpatialGrid)
   - 4.4. Spawning de oleadas y escalado por profundidad
   - 4.5. Sistema de jefes (BossManager + fases)
   - 4.6. Sistema de loot / drops (WeaponDropper + tiers + afijos)
   - 4.7. Inventario y equipo (armas, amuletos, inscripciones)
   - 4.8. Mejoras roguelite y sinergias (UpgradeManager)
   - 4.9. Roles y reliquias (pasivas)
   - 4.10. Tipos de daño, resistencias y efectos de estado
   - 4.11. IA de enemigos (Strategy + Movement)
   - 4.12. Contenido data-driven (DataManager + Gson)
   - 4.13. Persistencia (DAO + SQLite) y meta-progresión
   - 4.14. Renderizado, cámara y HUD
   - 4.15. Audio
   - 4.16. Patrones de diseño empleados (resumen transversal)
5. **Preguntas de defensa**

---

## 3. DESGLOSE POR PAQUETES

<!-- SECCIONES RELLENADAS INCREMENTALMENTE -->

### 3.1. Raíz — `com.milwar.kaosuarina`

**Propósito:** punto de entrada del módulo de juego; arranca el ciclo de vida de LibGDX.

**Clases (por importancia):**

1. **`KaosuarinaGame`** — *la más importante: es el `Game` raíz de LibGDX; todo el juego cuelga de aquí.*

#### `KaosuarinaGame extends com.badlogic.gdx.Game`
- **Responsabilidad:** representa la aplicación. Gestiona la pantalla activa (delega `render`/`resize` en la `Screen` actual vía la clase `Game` de LibGDX).
- **Sistema/metodología:** patrón **State/pantallas** de LibGDX (`Game` + `Screen`); cada estado del juego es una `Screen`.
- **Métodos:**
  - `void create()` — *override*. Se ejecuta una vez al arrancar la aplicación (lo llama LWJGL3). Establece la pantalla inicial: `setScreen(new LoadingScreen(this))`. La carga real de assets ocurre por pasos en `LoadingScreen`.
  - `void dispose()` — *override*. Se ejecuta al cerrar la aplicación. Llama a `super.dispose()` y a `Assets.dispose()` para liberar texturas/fuentes/audio globales.

---

### 3.2. `lwjgl3` — arranque de escritorio

**Propósito:** módulo de escritorio (LWJGL3): configura la ventana y relanza la JVM si el SO lo requiere.

**Clases (por importancia):**

1. **`Lwjgl3Launcher`** — *la más importante: contiene el `main()`; es el verdadero punto de arranque del ejecutable.*
2. **`StartupHelper`** — utilidad de compatibilidad de arranque (macOS/Windows).

#### `Lwjgl3Launcher`
- **Responsabilidad:** punto de entrada del JAR; crea la `Lwjgl3Application` con `KaosuarinaGame` y su configuración.
- **Sistema/metodología:** configuración de ventana LWJGL3.
- **Métodos:**
  - `static void main(String[] args)` — entry point. Si `StartupHelper.startNewJvmIfRequired()` devuelve `true` (se relanzó la JVM) retorna sin hacer nada; si no, llama a `createApplication()`.
  - `static void createApplication()` *(private)* — crea `new Lwjgl3Application(new KaosuarinaGame(), getDefaultConfiguration())`.
  - `static Lwjgl3ApplicationConfiguration getDefaultConfiguration()` *(private)* — configura: título `"KAOSUARINA"`, **Vsync activado**, FPS objetivo = refresh del monitor +1, **modo ventana 1920×1080**, iconos de ventana, y emulación OpenGL **ANGLE_GLES20** (compatibilidad con drivers OpenGL problemáticos). Devuelve la configuración.

> **Nota de coherencia:** la ventana se crea a **1920×1080** aquí, aunque la resolución lógica de diseño en `Constants` es 1280×720 (viewports escalan). El TFG cita 1280×720 como resolución de diseño.

#### `StartupHelper`
- **Responsabilidad:** asegurar que la JVM arrancó con `-XstartOnFirstThread` (obligatorio en macOS para LWJGL3) y aplicar un *workaround* en Windows cuando el nombre de usuario tiene caracteres no latinos (causa habitual de crash al cargar las `.dll` nativas). Código de terceros (Apache 2.0, damios).
- **Sistema/metodología:** relanzado de proceso (`ProcessBuilder`) e interop nativa macOS (Objective-C runtime vía LWJGL JNI).
- **Métodos:**
  - `static boolean startNewJvmIfRequired(boolean redirectOutput)` — comprueba el SO. En Windows: extrae nativos a `ProgramData` y enmascara `user.name`. En macOS sin `-XstartOnFirstThread`: relanza la JVM con ese flag mediante `ProcessBuilder` (opcionalmente redirigiendo la salida). Devuelve `true` si se lanzó una nueva JVM (el llamador debe abortar).
  - `static boolean startNewJvmIfRequired()` — sobrecarga que llama a la anterior con `redirectOutput=true`.
  - Constructor `private StartupHelper()` — lanza `UnsupportedOperationException` (clase de utilidad, no instanciable).

---

### 3.3. `screens` — pantallas y máquina de pantallas

**Propósito:** todas las pantallas del juego (patrón `Screen` de LibGDX) más la FSM de la partida. Cada pantalla gestiona su propio `render`, input y `dispose`.

**Clases (por importancia):**

1. **`GameScreen`** — *la más importante con diferencia: es el bucle de juego (1755 líneas). Orquesta input, update, colisiones, spawning, jefes, loot, overlays y persistencia.*
2. **`LevelUpScreen`** — overlay de subida de nivel (elección de mejora); central en el roguelite.
3. **`CharacterSelectScreen`** — elige rol + dificultad; construye el `GameScreen`.
4. **`GameState`** *(enum)* — FSM explícita de la partida; elimina los 6 booleanos de overlay.
5. **`MainMenuScreen`**, **`WinScreen`**, **`GameOverScreen`**, **`LeaderboardScreen`**, **`CreditsScreen`** — pantallas de menú/resultado.
6. **`LoadingScreen`** — carga por pasos con barra de progreso.
7. **`Difficulty`** *(enum)* — parámetros de dificultad.

#### `GameState` *(enum)*
- **Responsabilidad:** estados de la partida. Sustituye 6 booleanos de overlay cruzados a mano (garantiza por construcción un único estado activo).
- **Sistema/metodología:** **máquina de estados (FSM)** explícita.
- **Valores:** `PLAYING`, `PAUSED`, `INVENTORY`, `SWAP_WEAPON`, `SWAP_AMULET`, `SCROLL`, `CHEST` (almacenados en el campo `state`); `LEVEL_UP`, `GAME_OVER` (derivados, calculados en `resolveState()`); `WON` (almacenado, lo fija `BossManager`).

#### `Difficulty` *(enum)*
- **Responsabilidad:** parámetros de dificultad NORMAL/BRUTAL/CAOS.
- **Campos públicos:** `label`, `desc`, `initialDepth` (profundidad inicial de drops), `eliteWaveStart` (oleada en que empiezan los elites), `intensityMult` (multiplicador de cadencia de spawn).
- **Valores:** `NORMAL`(depth 1, elites desde ol.4, ×1.0), `BRUTAL`(depth 3, elites desde ol.1, ×1.0), `CAOS`(depth 5, elites desde ol.1, ×1.2).
- Constructor privado del enum que asigna los campos.

#### `GameScreen implements Screen`
- **Responsabilidad:** el bucle de juego completo. Posee todas las entidades, pools, managers, HUD y el estado de la run; orquesta el ciclo update→colisiones→render cada frame.
- **Sistemas/metodología:** **game loop** (LibGDX `render(delta)`), **FSM** (`GameState`), **object pooling** (balas/enemigos/zonas), **fachada de colisiones** (`CollisionManager`), **Strategy** (auto-aim, comportamientos de enemigo), delegación a **managers** (`SpawnManager`, `BossManager`). Mapas estáticos `WEAPON_NAMES` y `SKILL_NAMES` para nombres mostrados.
- **Métodos (agrupados por fase del bucle):**

  *Ciclo de vida / setup:*
  - `GameScreen(KaosuarinaGame game, Role role, Difficulty difficulty)` — constructor; guarda rol y dificultad elegidos en `CharacterSelectScreen`.
  - `void show()` — *override*; llama a `inicializar()` al entrar a la pantalla.
  - `void inicializar()` *(private)* — siembra el RNG (`RNG.reseed()`, guarda `runSeed`), crea cámara/viewport, `Player`, los 4 pools (balas, enemigos, balas enemigas, zonas), HUD, `UpgradeManager` (filtrado por rol), `LevelUpScreen`, `BossManager`, `SpawnManager` (con parámetros de dificultad), e inicializa los temporizadores de cofre/scroll/amuleto. Resetea `EchoQueue`, `ParticlePool` y arranca la música.
  - `void resize(int w, int h)` — *override*; actualiza viewport, HUD y `levelUpScreen`.
  - `void liberarRecursos()` *(private)* — `dispose()` de player, pools, hud, levelUpScreen, shapeRenderer y batch.
  - `void dispose()` / `pause()` / `resume()` / `hide()` — *override* del ciclo de vida `Screen`.

  *Núcleo del bucle:*
  - `GameState resolveState()` *(private)* — devuelve el estado efectivo con prioridad: `WON` → `LEVEL_UP` (si `levelUpScreen.isActive()`) → `GAME_OVER` (si el jugador muere) → estado de overlay almacenado.
  - `void render(float delta)` — *override*. **El corazón.** Según `resolveState()`: estados terminales (`WON`/`LEVEL_UP`/`GAME_OVER`) dibujan y salen; si no, gestiona F1 (god mode), TAB (inventario) y ESC (pausa), y según `state` ejecuta el update correspondiente. En `PLAYING` encadena `procesarInput()` → `actualizarJuego(delta)` → `procesarColisiones()` → `detectarLevelUp()`. Luego `actualizarAffixBonuses()`, `actualizarHudSlots()`, `renderizar()` y los overlays (inventario/pausa).
  - `void procesarInput()` *(private)* — lee WASD (fija `player.velocity` normalizada a la velocidad actual), calcula `aimAngle` desde el ratón, gestiona el temporizador de "ratón activo" y captura clics izquierdo/derecho. Llamado en `PLAYING`.
  - `void actualizarJuego(float delta)` *(private)* — avanza el mundo: tiempo de supervivencia, `EchoQueue`, partículas, `player.update`, contraataques Aegis, regen de HP, ataques manuales (Caballero/Mago), auto-fire de armas en slots con auto-aim por rango, auto-fire del Tirador, cooldowns de skill, activación Q/E, update de todos los pools, señales de enemigos Sprint-4, HUD, spawning de oleadas (con doble profundidad: drops por nivel, enemigos por oleada), proximidad de cofre, loot drops, colisiones de recogida, y `bossManager.update` (reacciona a victoria/muerte de jefes). Es el método más largo.
  - `void procesarColisiones()` *(private)* — `CollisionManager.rebuildGrid(poolEnemigos)` y luego balas-vs-enemigos, explosiones de Malditos, jugador-vs-enemigos (daño de contacto) y balas enemigas-vs-jugador. Marca `damageTakenThisWave`.
  - `void recompensarKills(int n)` *(private)* — por cada kill: +10 score, +25 XP, `player.onKill()`, maná por kill (+ Sed de Sangre si aplica).
  - `void detectarLevelUp()` *(private)* — si el nivel del HUD subió, encola level-ups, aplica crecimiento de stats por rol (`applyLevelStatGrowth`) y, si hay pendientes, pide 3 upgrades al `UpgradeManager` y muestra `LevelUpScreen`.
  - `void renderizar()` *(private)* — cámara sigue al jugador, frustum culling (`RenderCull`), dibuja suelo/borde de arena, efectos de ataque, zonas AoE de enemigos (relleno + línea), efectos de jefe, partículas, y con el `batch`: balas, enemigos, jugador, drops, cofre; luego el HUD y los menús modales activos (swap arma, scroll, swap amuleto, cofre).
  - `void onWaveFired()` *(private)* — callback de `SpawnManager` al disparar una oleada: bonus de maná Guardián de Arena, y spawn de cofre/scroll/amuleto si toca por intervalo.

  *Level-up y upgrades:*
  - `void procesarLevelUp()` *(private)* — gestiona input de `LevelUpScreen`, reroll (gasta token) y aplicación de la mejora elegida (`applyUpgrade` + `aplicarBonusUpgrade`).
  - `void aplicarBonusUpgrade(Upgrade u)` *(private)* — gran `switch` que traduce cada tipo de mejora a cambios en `PlayerStats` (vida, daño melee, defensa, maná, radio de explosión, cadencias, regen, y flags de las mejoras de contenido por rol).

  *Skills y armas:*
  - `void actualizarHudSlots()` *(private)* — vuelca a HUD el estado de los 6 slots (nombre, tier, inscripciones, fracción de cooldown, bloqueo por maná, icono).
  - `static String weaponIdOf(Weapon w)` *(private)* — devuelve el `W_*`/id de icono del arma (del drop o del arma base del rol).
  - `void activarSkill(int slot)` *(private)* — Q/E: valida que el arma sea `WeaponSkill`, comprueba cooldown y consume maná; desproyecta el ratón a coordenadas de mundo y llama `sk.activate(...)`; notifica el blast al `BossManager` para el anillo visual.
  - `float calcCooldownEfectivo(Weapon w)` *(private)* — delega en `Weapon.effectiveCooldown(player)` (fuente única de cadencia).
  - `void fireAegisCounters()` *(private)* — Aegis del Kaos: por cada golpe bloqueado, lanza una bola de contraataque (tipo de daño e inscripción aleatorios) al enemigo más cercano.
  - `void actualizarAffixBonuses()` *(private)* — recalcula cada frame el lifesteal y mp_regen aportados por los afijos de las armas activas.

  *Inventario:*
  - `void procesarClickInventario(int clicked)` *(private)* — lógica de selección/intercambio entre los 6 slots del inventario (activo↔activo, activo↔almacén, almacén↔almacén).

  *Loot / drops de arma:*
  - `Weapon generarDrop()` *(private)* — genera un drop con sesgo de rol vía `WeaponDropper`, bloqueando armas de skill si el jugador ya tiene una.
  - `void procesarLootDrops()` *(private)* — por cada enemigo con `pendingLootDrop`, tira `dropChancePor(tipo)` y, si acierta, coloca un arma en el pool de drops (con posible inscripción si es elite/boss).
  - `boolean esElite(Enemy.Tipo)` / `float dropChancePor(Enemy.Tipo)` *(private)* — clasificación de elites/bosses y tabla de probabilidad de drop por tipo.
  - `void updateDropTimers(float delta)` *(private)* — caduca drops por tiempo (`DROP_LIFETIME=30s`) o por distancia.
  - `void checkPlayerDropCollision()` *(private)* — recoge el drop al entrar en el radio de pickup → `triggerWeaponPickup`.
  - `void renderDrops(SpriteBatch b)` *(private)* — dibuja los drops con color por tier y fundido smoothstep.
  - `Color tierColor(Weapon w)` *(private)* — color por tier (T2 verde, T3 cian, T4 violeta, T5 oro).
  - `void triggerWeaponPickup(Weapon w)` *(private)* — comprueba **evolución** (si recoge un arma igual a una equipada que tiene evolución, la fusiona heredando inscripciones); si no, equipa en slot activo libre, o almacena, o abre el menú de swap si todo está lleno.
  - `void updateSwapMenu(float)` / `void closeSwapMenu()` *(private)* — menú de intercambio de arma activa (1/2/X).
  - `String specificWeaponName(Weapon)` / `HUD.WeaponCard buildWeaponCard(Weapon)` / `String buildAffixLabel(Weapon)` / `String affinityLabel(Weapon)` *(private)* — construyen los textos/tarjetas de arma para el HUD (nombre mostrado, afijos formateados, afinidad de rol).

  *Cofre del Caos:*
  - `void spawnChest()` / `void spawnChestAt(float x, float y)` *(private)* — coloca un cofre (aleatorio o garantizado por muerte de boss).
  - `void checkChestProximity()` *(private)* — muestra prompt y abre el cofre con F.
  - `void abrirCofre()` / `void generarCartasCofre()` *(private)* — genera 3 cartas mixtas (45% arma, 30% amuleto, 25% mejora) y lee tokens.
  - `void updateChestMenu()` *(private)* — input del cofre: elegir carta (1/2/3), reroll (R, gasta tokens), cerrar (X/ESC).
  - `void elegirCartaCofre(int i)` *(private)* — aplica la carta elegida (arma→pickup, amuleto→equip/swap, mejora→apply).

  *Scroll de inscripción:*
  - `void spawnScroll()` / `void spawnScrollAt(float,float)` *(private)* — coloca un pergamino (aleatorio o por muerte del Guardián).
  - `void checkPlayerScrollCollision()` / `void triggerScrollPickup(Inscription)` / `void updateScrollMenu(float)` / `void closeScrollMenu()` *(private)* — recogida y aplicación de la inscripción (directa si solo hay 1 arma; menú si hay 2).

  *Amuletos:*
  - `void spawnAmulet()` / `void checkPlayerAmuletCollision()` / `void updateAmuletSwapMenu(float)` / `void closeAmuletSwapMenu()` *(private)* — colocación, recogida y menú de swap de amuleto (3 slots).

  *Señales de enemigos / relic display:*
  - `void procesarSeñalesEnemigosSprint4(float delta)` *(private)* — procesa flags publicados por `Enemy`: stomp del Tanque (AoE), split del Splitter (2 copias), cura del Healer, invocación del Elite_Summon y zona ralentizadora del Elite_Zone.
  - `void actualizarRelicDisplay()` *(private)* — vuelca a HUD el contador de reliquia (Armadura del Caballero, Combo del Tirador con floater y flash a combo 10).

  *Fin de partida / persistencia:*
  - `void renderGameOver()` *(private)* — guarda la run, calcula y suma tokens, construye leaderboard y transiciona a `GameOverScreen`.
  - `void renderVictoria()` *(private)* — guarda la run (completada=true) y transiciona a `WinScreen`.
  - `DBManager.RunData construirRunData(boolean completada)` *(private)* — empaqueta los datos de la run (rol, score, tiempo, nivel, maná total, semilla, kills por tipo, armas e inscripciones equipadas).
  - `String[] buildLeaderboard(List<RunVO>)` / `static String rolAbrev(int)` / `static int personajeIdDe(Role.Tipo)` *(private)* — helpers de formato de marcador e id de personaje.

#### `LevelUpScreen implements Disposable`
- **Responsabilidad:** overlay de subida de nivel: muestra 3 cartas de mejora, navegación, selección y botón de reroll. No es un `Screen`; lo dibuja `GameScreen` por encima del juego.
- **Sistema/metodología:** overlay propio con cámara/viewport `FitViewport`; hit-test de cartas por geometría compartida render↔ratón.
- **Métodos:**
  - `LevelUpScreen(int screenWidth, int screenHeight)` — crea shapeRenderer/cámara/viewport.
  - `void show(Array<Upgrade> upgrades)` — activa el overlay con las 3 opciones.
  - `void hide()` / `boolean isActive()` — control de visibilidad.
  - `void setRerollsLeft(int n)` / `boolean isRerollRequested()` — gestión del reroll (la segunda consume el flag).
  - `void handleInput()` — navegación A/D/flechas, R (reroll), hover y clic de ratón; lo llama `GameScreen.procesarLevelUp()`.
  - `Upgrade getSelectedUpgrade()` — devuelve la mejora confirmada (ENTER/SPACE/1-2-3/clic) o `null`.
  - `void updateMouse()` / `int cardAt(float x,float y)` *(private)* — desproyección del cursor e índice de carta bajo el ratón.
  - `void render(SpriteBatch batch)` / `void renderCards(SpriteBatch)` *(private)* — overlay oscuro + 3 cartas (nombre, descripción, tag de rol, nivel actual/máximo) + título y botón [R].
  - `void resize(int w,int h)` / `void dispose()` — ciclo de vida.

#### `CharacterSelectScreen implements Screen`
- **Responsabilidad:** selección de rol (3 cards) y dificultad; al confirmar crea el `GameScreen`.
- **Sistema/metodología:** `Screen` con render por `ShapeRenderer`+`SpriteBatch`; cards con sprite idle animado vía `AnimationSheets`; hit-test de cards.
- **Métodos:** `show()`, `render(delta)`, `handleInput()`/`handleMouse()`/`cardAt(x,y)` (navegación A/D/W/S, 1-2-3, hover/clic), `confirmar()` (→ `new GameScreen(...)`), `renderCards()`/`renderDifficulty()`/`renderTitle()`/`renderHint()` (dibujo), `accentColor(int)` (color por rol), y ciclo de vida `resize/pause/resume/hide/dispose`.

#### `MainMenuScreen implements Screen`
- **Responsabilidad:** menú principal (Jugar/Records/Créditos/Salir).
- **Métodos:** `show()` (arranca música), `optionAt(x,y)` (opción bajo cursor), `render(delta)` (input por teclado/ratón → navega a CharacterSelect/Leaderboard/Credits o `Gdx.app.exit()`; dibuja fondo, anillos decorativos, título y opciones), ciclo de vida.

#### `WinScreen implements Screen`
- **Responsabilidad:** pantalla de victoria con resumen de la run y top scores.
- **Métodos:** constructor (recibe score/tiempo/nivel/oleada/personaje/armas/leaderboard), `optionAt(x,y)`, `render(delta)` (R=jugar de nuevo, ESC=menú), `renderLeaderboard(...)`, `static rolNombreDe(int)`, `static reliquiaNombreDe(int)`, ciclo de vida.

#### `GameOverScreen implements Screen`
- **Responsabilidad:** pantalla de derrota con resumen, kills por tipo, tokens ganados y top 3.
- **Métodos:** dos constructores (sobrecarga con/sin tokens), `optionAt(x,y)`, `render(delta)` (R=jugar, L=records, ESC=menú), `buildKillsTotal()`/`buildKillsDetalle()` (texto de bajas por tipo, usa array `TIPO_NOMBRES`), `renderLeaderboardCompact(...)`, `static rolNombreDe(int)`, ciclo de vida.

#### `LeaderboardScreen implements Screen`
- **Responsabilidad:** marcador de récords (top 10 desde la BD).
- **Métodos:** `show()` (lee `DBManager.getTop10()` y formatea filas), `render(delta)` (cualquier tecla/clic vuelve al menú; dibuja tabla con colores oro/plata/bronce), `static rolNombreDe(int)`, ciclo de vida.

#### `CreditsScreen implements Screen`
- **Responsabilidad:** créditos del proyecto.
- **Métodos:** `render(delta)` (cualquier tecla/clic vuelve al menú; dibuja secciones), `section(cx,y,title)`/`line(cx,y,text)` (helpers de dibujo), ciclo de vida.

#### `LoadingScreen implements Screen`
- **Responsabilidad:** ejecuta los pasos de carga de `Assets` de uno en uno (un paso por frame) con barra de progreso, evitando el congelado de arranque. Al terminar entra al menú principal.
- **Sistema/metodología:** carga incremental paso-a-paso (`Assets.runStep`); dibuja con `ShapeRenderer` (no necesita fuentes hasta el paso 0).
- **Métodos:** constructor, `render(delta)` (dibuja barra; ejecuta un `Assets.runStep` por frame; al completar → `MainMenuScreen`), `resize`, y resto del ciclo de vida.

---

### 3.4. `screens.managers` — spawning y jefes

**Propósito:** extraen del `GameScreen` la lógica de aparición de oleadas y el ciclo de vida de los jefes.

**Clases (por importancia):**

1. **`SpawnManager`** — *la más importante: controla el ritmo y composición de TODAS las oleadas; sin él no hay enemigos.*
2. **`BossManager`** — ciclo de vida de los 4 jefes y la barra de HP de jefe.

#### `SpawnManager`
- **Responsabilidad:** temporización de oleadas, escalado de cadencia, goteo de relleno, y spawn de enemigos normales, elites y jefes. La cantidad escala con el **número de oleada** (no con el nivel) para que subir de nivel nunca penalice.
- **Sistema/metodología:** temporizadores acumulados; tabla de roll de elites por tramo de oleada; lee constantes de `Constants`.
- **Métodos:**
  - `SpawnManager(Player, EnemyPool)` — constructor por defecto (elites desde `Constants.SPAWN_ELITE_WAVE_START`, intensidad 1.0).
  - `SpawnManager(Player, EnemyPool, int eliteWaveStart, float intensityMult)` — constructor con parámetros de dificultad; fija el intervalo de spawn y el respiro inicial (`FIRST_WAVE_DELAY`).
  - `int getWaveCount()` — oleada actual.
  - `boolean update(float delta)` — avanza timers; sube la dificultad cada `DIFICULTAD_RAMP_INTERVAL` (reduce el intervalo); aplica el **goteo de relleno** (si quedan pocos enemigos, mete un grupo); y al vencer el timer de oleada incrementa `waveCount`, llama `spawnBossesForWave()` **antes** que `spawnEnemies()` (el boss nunca se queda sin slot) y devuelve `true`. El llamador (`GameScreen.onWaveFired`) reacciona.
  - `void spawnEnemies()` *(private)* — calcula la cantidad (`SPAWN_BASE + waveCount*SPAWN_PER_WAVE + random`), spawnea en círculo alrededor del jugador; a partir de `eliteWaveStart` añade elites (cambia a música de elites y usa `eliteTipo(wave)`).
  - `Enemy.Tipo eliteTipo(int wave)` *(private)* — tabla de probabilidad de tipo de elite por tramo de oleada (<5, <10, <16, ≥16).
  - `void spawnBossesForWave()` *(private)* — spawnea Guardián (ol.10), Arquero (ol.14), Fragmentado (ol.16) y Devastador (ol.30) según `Constants`.
  - `void spawnBoss(Enemy.Tipo, float dist)` *(private)* — coloca el boss en círculo y reproduce música de jefe.

#### `BossManager`
- **Responsabilidad:** ciclo de vida completo de Guardián / Arquero / Fragmentado / Devastador: detecta su muerte, gestiona fases (Devastador fase 2, Fragmentado), aplica el daño de sus ondas expansivas al jugador, controla la barra de HP de jefe del HUD y el cambio de música jefe↔fondo. Publica **flags por frame** que `GameScreen` lee tras `update()`.
- **Sistema/metodología:** patrón de **flags de evento por frame** (campos públicos `guardianDied`, `victoryTriggered`, etc.); referencias cacheadas a cada boss; estado de efectos visuales (anillo de blast, espiral).
- **Métodos:**
  - `BossManager(Player, EnemyPool, HUD)` — constructor.
  - `void update(float delta)` — resetea flags, decrementa timers de efecto, actualiza cada boss (`updateDevastador/Guardian/Arquero/Fragmentado`) y fija/borra la barra de HP de jefe en el HUD (volviendo a música de fondo si no queda ninguno).
  - `void updateDevastador()` *(private)* — detecta muerte (suma score+XP, dispara `victoryTriggered`), transición a fase 2 (invoca espectrales), y aplica daño de shockwave/espiral al jugador con su efecto visual.
  - `void updateGuardian()` *(private)* — detecta muerte (`guardianDied`+posición) y aplica el daño de su onda expansiva.
  - `void updateArquero()` / `void updateFragmentado()` *(private)* — detectan muerte y publican posición (el Fragmentado además spawnea partículas de explosión).
  - `void notifySkillBlast(float x,float y,float radius,boolean isCaos)` — llamado desde `GameScreen.activarSkill()` para dibujar el anillo de un blast de skill (Martillo/Tomo).
  - `void renderEffects(ShapeRenderer sr)` — dibuja el anillo de blast y la espiral del Devastador (con color por tipo de fuente).

---

### 3.5. `entities` — entidades y pools

**Propósito:** todas las entidades del mundo (jugador, enemigos, proyectiles, zonas de daño) y sus pools de objetos. Es el paquete del estado de combate.

**Clases (por importancia):**

1. **`Player`** — *la más importante: es el avatar del jugador; concentra movimiento, ataques de los 3 roles, stats, slots de armas/amuletos y la integración con reliquia y upgrades.*
2. **`Enemy`** — los 17 tipos de enemigo + jefes; IA, daño, estados y fases. (Empata en peso con Player.)
3. **`Projectile`** *(abstract)* — base cinemática común de balas.
4. **`Bullet`** / **`EnemyBullet`** — balas del jugador / de los enemigos.
5. **`ProjectilePool<T>`** *(abstract)*, **`BulletPool`**, **`EnemyBulletPool`**, **`EnemyPool`** — pools de objetos.
6. **`DamageZone`** / **`DamageZonePool`** — zonas de daño persistentes.
7. **`EnemyBehavior`** *(interface)* / **`EnemyBehaviors`** — patrón Strategy de IA de enemigo.

#### `Player`
- **Responsabilidad:** el avatar jugable. Gestiona posición/velocidad, vida e invulnerabilidad, los 3 estilos de ataque (melee Caballero, bolt/blast Mago, auto-fire Tirador), los 6 slots de arma (2 activos + 4 almacén), 3 slots de amuleto, animación, veneno de contacto, escudo Aegis, y el recálculo limpio de stats.
- **Sistemas/metodología:** **patrón `recalcStats()`** (reconstruye stats desde valores BASE para evitar bonus fantasma); composición con `Role`, `PlayerStats`, `Reliquia`, `UpgradeManager`; **Strategy** vía `AttackMode` del rol; auto-aim vía `AutoAim`; colisiones vía `CollisionManager` (melee/blast).
- **Métodos (agrupados):**

  *Ciclo de vida / setters:*
  - `Player(float x, float y, Role role)` — toma stats/reliquia del rol, fija color e invulnerabilidad por rol, hace **snapshot de los stats base** (hpBase, defBase, etc.), inicializa vida y maná al máximo.
  - `void setUpgradeManager(UpgradeManager)` / `void setZonePool(DamageZonePool)` / `DamageZonePool getZonePool()` — inyección de dependencias.
  - `void update(float delta, BulletPool, float aimAngle)` — por frame: maná infinito si god mode, decremento de Aegis e invulnerabilidad (con maná de Cicatriz al expirar el i-frame en Caballero), regen de maná, `reliquia.onUpdate`, **empuje suave del borde de la arena**, integración de posición, animación, veneno de contacto (ignora i-frames), y cooldowns de ataque manual.

  *Daño y vida:*
  - `void takeDamage(int damage)` — aplica reducción de reliquia + Aegis, actualiza reliquia, resta vida, fija i-frame; gestiona el **Escudo Temporal** (sobrevive una vez por run a 1 HP) o muere.
  - `void onKill()` — notifica `reliquia.onKill`.
  - `void heal(int amount)` — cura sin superar máximo.
  - `void applyPoison(float duration, int dps)` — aplica/extiende veneno de contacto (MALDITO).
  - `void activateAegis(float seconds)` / `boolean isAegisActive()` / `int consumeAegisCounters()` — escudo del Kaos.

  *Ataques:*
  - `int triggerLightAttack(BulletPool, float aimAngle, EnemyPool)` — ataque ligero: Caballero=arco melee (`CollisionManager.checkMelee`), Mago=bolt con maná; devuelve kills.
  - `int triggerHeavyAttack(...)` — ataque pesado: Caballero=arco amplio, Mago=blast de área (`checkBlast`); devuelve kills.
  - `void lanzarBoltMago(BulletPool, float aimAngle, EnemyPool, boolean heavy)` *(private)* — proyectil mágico con auto-aim (`AutoAim.angle`) y rebotes de reliquia.
  - `void updateShooterAutoFire(float delta, BulletPool, EnemyPool, float mouseAngle, boolean mouseActive)` — auto-fire del Tirador: apunta al cursor si el ratón está activo, si no al enemigo más cercano en rango; dispara 2+extra balas en abanico con daño escalado por upgrades/reliquia.
  - `void flashWeaponSwing(float angle)` — activa el arco visible de un arma melee equipada (lo llama `WeaponNormal`).
  - `void activarVisualAtaque(float aimAngle, boolean heavy)` *(private)* — fija el efecto visual y la animación de ataque.
  - `void renderAttackEffect(ShapeRenderer sr)` — dibuja el arco de espada (Caballero) o el círculo mágico (Mago) y el swing de arma melee, con fundido smoothstep.

  *Animación y render:*
  - `void updateAnimation(float delta)` *(private)* — avanza frames; transiciones WALK↔IDLE↔ATTACK.
  - `void render(SpriteBatch)` — parpadeo durante i-frame; elige dirección por velocidad dominante; dibuja el sprite animado (`AnimationSheets`) con tinte de veneno, o fallback procedural coloreado.

  *Slots de arma:*
  - `void updateWeaponCooldowns(float delta)` — decrementa el cooldown de las armas equipadas.
  - `void equipWeapon(int slot, Weapon)` / `void unequipWeapon(int slot)` / `Weapon getWeaponAtSlot(int)` — gestión de slots activos (con `recalcStats()`).
  - `boolean storeWeapon(Weapon)` / `boolean isStorageFull()` / `Weapon getStorageWeapon(int)` — almacén de 4.
  - `void swapActiveWithStorage(int active, int storage)` / `void swapStorageSlots(int a, int b)` — intercambios de inventario.
  - `Inscription getInscriptionForWeaponType(WeaponType)` — inscripción del arma de ese tipo.

  *Stats / amuletos / reliquia:*
  - `void recalcStats()` — **patrón clave**: reconstruye maxHealth, defensa, resistencia, maná, velocidad, regen y lifesteal sumando bonus de armas + amuletos a los valores BASE (cero bonus fantasma). Llama a `recalcAmuletBonuses()`.
  - `void recalcAmuletBonuses()` *(private)* — resetea y recalcula los bonus de amuletos (stats planos desde `amulets.json` vía `DataManager`; flags de proc por tipo).
  - `boolean equipAmulet(AmuletType)` / `AmuletType swapAmulet(int slot, AmuletType)` / `AmuletType getAmuletAtSlot(int)` / `boolean isAmuletSlotsFull()` — slots de amuleto.
  - `void increaseMaxHealth(int bonus)` — sube vida máxima (también hpBase, para sobrevivir a recalcStats).
  - `void applyLevelStatGrowth()` — crecimiento automático por nivel, reforzando el stat insignia del rol (modifica los campos BASE).
  - `int getReliquiaBounces()` / `float getReliquiaDamageMult()` / `int getReliquiaStacks()` / `int getComboCount()` — delegan en la reliquia.
  - Getters varios: `getCurrentHealth`, `getMaxHealth`, `getMana`, `getManaMax`, `gainMana`, `consumeMana`, `isAlive`, `getRadio` (32f), `getRole`, `getStats`, `getCurrentSpeed` (aplica multiplicadores de upgrade y armas), `getUpgradeManager`. Campo público `godMode`.

#### `Enemy`
- **Responsabilidad:** una entidad enemiga de cualquiera de los 17 tipos (incluidos los 4 jefes). Gestiona stats (cargados de `enemies.json`), IA por tipo, efectos de estado (BURN/POISON), stun/slow, fases de jefe, escalado por profundidad, daño recibido y render animado. Publica **flags por frame** que `GameScreen`/`BossManager` consumen (stomp, split, heal, summon, shockwave, spiral…).
- **Sistemas/metodología:** **patrón Strategy** (`EnemyBehavior` asignado en `activate()`, evita el `switch(tipo)` por frame); datos externalizados (`DataManager`/`EnemyData`); **object pooling** (recicla por `active`); helpers de `Movement` (seek/flee/orbit).
- **Métodos:**
  - `Enemy()` — constructor vacío (pool pre-aloca inactivos).
  - `void activate(float x, float y, Tipo tipo)` — resetea TODOS los campos, asigna el `behavior` (`EnemyBehaviors.forType`), carga stats base de `enemies.json`, inicializa cooldowns/fases por tipo (con RNG/constantes) y aplica la escala de tamaño (boss vs normal).
  - `void update(float delta, Vector2 playerPos, EnemyBulletPool)` — si stun, salta; tick de efecto de estado (daño por BURN/POISON, muerte → explota si MALDITO); invoca `behavior.update(...)`; aplica slow; integra posición; actualiza `facing` y `animTimer`.
  - **17 métodos `behaviorXXX(float, Vector2, EnemyBulletPool)`** *(package-private)* — la IA de cada tipo, referenciada por `EnemyBehaviors`:
    - `behaviorBASICO` — persigue (seek) con embestida periódica (lunge).
    - `behaviorRAPIDO` — aproximación en zigzag errático.
    - `behaviorTANQUE` — seek + pisotón AoE (`stompThisFrame`).
    - `behaviorMALDITO` — seek + nova de veneno periódica a corta distancia.
    - `behaviorESPECTRAL` — seek + teletransporte de flanqueo cuando el jugador está cerca.
    - `behaviorGUARDIAN` — seek + onda expansiva periódica (`shockwaveThisFrame`).
    - `behaviorSHOOTER` — huir/acercar/orbitar según distancia + disparo cada 2s.
    - `behaviorARQUERO` — strafe a rango óptimo + teletransporte + flecha de boss destacada.
    - `behaviorDEVASTADOR` — seek (velocidad por fase) + shockwave + ráfaga en espiral; parámetros por fase.
    - `behaviorBERSERKER` — seek; entra en rabia (más rápido) bajo 20% HP.
    - `behaviorSPLITTER` — seek simple (al morir deja 2 copias vía `pendingSplit`).
    - `behaviorHEALER` — huye y cura aliados en radio cada segundo (`healThisFrame`).
    - `behaviorSHIELDER` — seek + embestida de escudo periódica (bash).
    - `behaviorELITE_CHARGE` — orbitar → telegrafiar → cargar (3 estados).
    - `behaviorELITE_SUMMON` — huye e invoca 3 básicos periódicamente.
    - `behaviorELITE_ZONE` — seek lento; la zona ralentizadora viaja con él.
    - `behaviorFRAGMENTADO` — 3 fases (umbrales de HP cambian def/res/velocidad) + shockwave; fase 3 añade espirales.
  - `void applyDepthScaling(DepthScalingData d)` — aplica el escalado de HP/velocidad/daño por profundidad (bonus extra a jefes y elites).
  - `void takeDamage(int damage)` — resta vida (snapshot previo para overkill); al morir marca `debeExplotar` (Maldito) o `pendingSplit` (Splitter).
  - `void render(SpriteBatch)` — tinte por % de vida y por efecto de estado; sprite animado (`EnemySprites`) o fallback procedural; el Devastador en fase 2 se tiñe de rojo.
  - `float getRadio()` / `Tipo getTipo()` / `void dispose()` — utilidades.
  - `enum Tipo` — los 17 valores (BASICO…FRAGMENTADO).

#### `Projectile` *(abstract)*
- **Responsabilidad:** base cinemática común de `Bullet` y `EnemyBullet`: posición, velocidad, estado activo, punto de origen y avance por frame con despawn por distancia máxima.
- **Sistema/metodología:** clase base abstracta (primer escalón del "ProjectileSystem").
- **Métodos:** `void step(float delta)` *(protected)* — avanza y desactiva al superar `maxDst`; `void deactivate()`; abstractos `update(float)` y `render(SpriteBatch)`; `dispose()`.

#### `Bullet extends Projectile`
- **Responsabilidad:** bala del jugador. Lleva daño, tipo de daño, arma origen, pierce, bounces, procs (quemadura/veneno/lifesteal/slow/armor-break/caos), inscripción directa (contraataque Aegis) y opción de soltar una `DamageZone` al expirar (cañones).
- **Sistema/metodología:** entidad pooled; render por tipo de daño (color/tamaño/oscilación); haz especial para el Láser Perforador.
- **Métodos:** varios `activate(...)` sobrecargados (con/sin tipo, velocidad, maxDst, source), `configZoneOnExpire(...)` (configura la zona al expirar), `update(float)` (avanza; suelta zona si procede), `boolean onHit()` (consume pierce; devuelve si sigue viva), `bounce(float tx, float ty)` (rebote a un objetivo), `render(SpriteBatch)`/`renderLaser`/`drawBeam` (dibujo).

#### `EnemyBullet extends Projectile`
- **Responsabilidad:** proyectil enemigo. Daño propio y modo "destacada" (flechas de boss / espirales del Devastador) con halo brillante.
- **Métodos:** `activate(...)` (con/sin daño), `update(float)`, `render(SpriteBatch)` (halo pulsante si destacada), `int getDamage()`.

#### `ProjectilePool<T extends Projectile>` *(abstract)*
- **Responsabilidad:** base genérica de pools de proyectiles: pre-aloca, recorre update/render (con culling) y dispose, y el patrón "obtener el primer inactivo".
- **Sistema/metodología:** **object pool genérico** (con `Supplier<T>` como factoría).
- **Métodos:** constructor `(int size, Supplier<T> factory)`, `T obtain()` *(protected)*, `update(float)`, `render(SpriteBatch)` (frustum culling vía `RenderCull`), `dispose()`. Campo público `Array<T> bullets` para los recorridos de colisión.

#### `BulletPool extends ProjectilePool<Bullet>`
- **Responsabilidad:** pool de 500 balas del jugador.
- **Métodos:** varios `spawn(...)` sobrecargados y `Bullet spawnReturning(...)` (devuelve la bala creada, para configurarla — p.ej. inscripción Aegis).

#### `EnemyBulletPool extends ProjectilePool<EnemyBullet>`
- **Responsabilidad:** pool de 200 balas enemigas.
- **Métodos:** `spawn(...)`, `spawnWithDamage(...)`, `spawnBoss(...)` (proyectil destacado).

#### `EnemyPool`
- **Responsabilidad:** pool de 150 enemigos + contador de kills por tipo + profundidad actual. Spawnea enemigos normales (tabla de tipos aleatoria) y jefes (con **spawn garantizado**: si está lleno, recicla el enemigo no-boss más lejano).
- **Sistema/metodología:** object pool; aplica escalado por profundidad al spawnear.
- **Métodos:** `setCurrentDepth(int)`, `spawn(x,y,tipo)` / `spawn(x,y)` / `randomType()`, `spawnBoss(x,y,tipo)` (+`isBossType`), `getActiveCount()`, `getActiveOfType(tipo)` y atajos `getActiveGuardian/Arquero/Devastador/Fragmentado`, `update(...)`, `render(...)` (con culling), `registerKill/getKillsByType/resetKills`, `getEnemies()`, `dispose()`.

#### `DamageZone` / `DamageZonePool`
- **Responsabilidad:** zona de daño persistente en el suelo (grimorios skill, impacto de cañones, lanzagranadas, AoE de amuleto). Aplica daño por ticks en un radio durante una duración, con slow opcional. `DamageZonePool` pre-aloca 32 y recicla.
- **Sistema/metodología:** object pool; colisión vía `CollisionManager.checkZone`.
- **Métodos `DamageZone`:** `activate(owner,x,y,radius,duration,dmgPerTick,type,slows,r,g,b)`, `update(float, EnemyPool)` (tick de daño), `render(ShapeRenderer)` (círculo con alpha smoothstep). **`DamageZonePool`:** `spawn(...)`, `update(...)`, `render(...)`, `clear()`.

#### `EnemyBehavior` *(interface)* / `EnemyBehaviors`
- **Responsabilidad:** patrón **Strategy** de IA de enemigo. `EnemyBehavior` es la interfaz funcional (`update(Enemy, delta, playerPos, bulletPool)`); `EnemyBehaviors` es el registro `EnumMap<Tipo, EnemyBehavior>` que mapea cada tipo a su `Enemy::behaviorXXX` (method reference).
- **Métodos:** `EnemyBehaviors.forType(Enemy.Tipo)` → devuelve el behavior; constructor privado (clase de utilidad).

---

### 3.6. `systems` — mejoras y estadísticas

**Propósito:** el sistema de mejoras roguelite y el DTO de estadísticas del jugador.

**Clases (por importancia):**

1. **`UpgradeManager`** — *la más importante: posee TODO el catálogo de mejoras, el filtrado por rol, las sinergias, el reroll y los multiplicadores que consultan Player/combate.*
2. **`PlayerStats`** — DTO con todas las estadísticas del jugador.
3. **`Upgrade`** — definición de una mejora individual.

#### `UpgradeManager`
- **Responsabilidad:** dueño único del estado de mejoras. Inicializa el catálogo de **29 mejoras** (genéricas + por rol), ofrece selecciones aleatorias filtradas por rol, aplica mejoras, gestiona el **reroll** (1 por run) y expone **multiplicadores y sinergias** que el resto del combate consulta.
- **Sistema/metodología:** patrón "manager central" (ADR-004, sin lógica de upgrade dispersa); RNG con semilla (`RNG`); sinergias **MEC-05**.
- **Métodos:**
  - `UpgradeManager()` — crea las listas y llama a `initializeUpgrades()`.
  - `void setRole(Role.Tipo)` — fija el rol para el filtrado.
  - `void initializeUpgrades()` *(private)* — registra las 29 `Upgrade` con nombre, descripción, nivel máximo y roles permitidos (genéricas, Tirador, Caballero, Mago, y el bloque CNT-03).
  - `int getRerollsLeft()` / `Array<Upgrade> reroll(int cantidad)` — reroll (consume 1; devuelve nuevas opciones).
  - `boolean hasUpgrade(Upgrade.Tipo)` / `int getUpgradeLevel(Upgrade.Tipo)` — consulta de estado.
  - `Array<Upgrade> getRandomUpgrades(int cantidad)` — N mejoras aleatorias mejorables y disponibles para el rol (sin repetir, vía `RNG.nextInt`).
  - `int applyUpgrade(Upgrade)` — sube nivel, registra como activa/aplicada; devuelve +20 si es VIDA_MAXIMA_UP.
  - Getters de multiplicador: `getDamageMultiplier()` (+40%/nivel + sinergia con Crít. Encadenado), `getAttackSpeedMultiplier()`, `getSpeedMultiplier()`, `getExtraBullets()`, `getPerforationLevel()`, `getNivelDanio()`, `getElementalOnHit()` (FUEGO/VENENO on-hit), `getLifeStealPercent()`.
  - Sinergias **MEC-05**: `hasVampirismoSinergia()` (Vampirismo + Vida Máx 3), `getSinergiaPierceBonus()` (Bala Extra + Perforación), `getPoisonStackMultiplier()` (Cuchilla Venenosa + Cadencia 3).
  - `Array<Upgrade> getActiveUpgrades()` / `List<Upgrade> getAppliedUpgrades()` — listas de consulta.

#### `Upgrade`
- **Responsabilidad:** definición de una mejora: tipo, nombre, descripción, nivel actual/máximo y roles permitidos.
- **Sistema/metodología:** value object + `enum Tipo` (29 valores).
- **Métodos:** dos constructores (con/sin roles), `boolean isAvailableFor(Role.Tipo)`, `boolean puedeMejorar()`, `void mejorar()` (sube nivel). `enum Tipo` con los 29 tipos.

#### `PlayerStats`
- **Responsabilidad:** DTO mutable con TODAS las estadísticas del jugador: combate base, RPG (defensa/resistencia/rango), maná, snapshots base inmutables (para `recalcStats`), ataques manuales, lifesteal, bonus de amuletos (planos y flags de proc), y los flags de estado de las mejoras CNT-03.
- **Sistema/metodología:** **DTO** (campos públicos); separa valores base (`hpBase`, `defBase`…) de los efectivos para el patrón `recalcStats()`.
- **Métodos:** dos constructores (por defecto / con stats de rol), `void addMana(float)` (sin pasar del máximo), `boolean consumeMana(float)` (resta si hay suficiente; acumula `totalManaSpent`). El resto son campos públicos.

---

### 3.7. `roles` — factoría de roles

**Propósito:** define los 3 roles jugables como combinación de stats (data-driven) + reliquia + modo de ataque.

**Clases:**

1. **`Role`** — *única clase: factoría y descriptor de rol.*

#### `Role`
- **Responsabilidad:** describe un rol jugable: tipo, nombre, `PlayerStats`, `Reliquia` y `AttackMode`. Provee métodos factoría para los 3 roles.
- **Sistema/metodología:** **patrón Factory** (`caballero()/mago()/shooter()`); stats cargados de `characters.json` (DataManager); la reliquia y el AttackMode quedan en código (comportamiento).
- **Métodos:**
  - `Role(Tipo, String nombre, PlayerStats, Reliquia)` — constructor; deriva `attackMode` del tipo (SHOOTER→AUTO_SHOOT, CABALLERO→MELEE, MAGO→MAGIC).
  - `static Role caballero()` / `mago()` / `shooter()` — factorías (cada una con su reliquia).
  - `static Role build(Tipo, Reliquia)` *(private)* — lee `CharacterData` del JSON y construye el rol.
  - `static PlayerStats statsFromData(Tipo, CharacterData)` *(private)* — vuelca los campos del JSON a `PlayerStats` (con fallback por defecto si falta).
  - `enum AttackMode {AUTO_SHOOT, MELEE, MAGIC}` y `enum Tipo {CABALLERO, MAGO, SHOOTER}`.

---

### 3.8. `reliquias` — pasivas de rol

**Propósito:** las pasivas únicas siempre activas de cada rol, vía una interfaz común con callbacks de evento.

**Clases (por importancia):**

1. **`Reliquia`** *(interface)* — *la más importante: contrato común; Player la invoca sin conocer la implementación concreta.*
2. **`ReliquiaCaballero`** — Fortaleza Reactiva.
3. **`ReliquiaTirador`** — Momentum de Combate.
4. **`ReliquiaMago`** — Resonancia Caótica.

#### `Reliquia` *(interface)*
- **Responsabilidad:** contrato de una reliquia (pasiva de rol). Define callbacks de evento y multiplicadores con valores por defecto neutros.
- **Sistema/metodología:** patrón **Strategy** + métodos `default` de interfaz (Java 8).
- **Métodos:** `onDamageReceived(Player, int)`, `onKill(Player)`, `onUpdate(Player, float)`; defaults `getCooldownMultiplier()`=1, `getDamageReduction()`=0, `getBounces()`=0, `getDamageMultiplier()`=1.

#### `ReliquiaCaballero` — Fortaleza Reactiva
- **Responsabilidad:** al recibir daño gana 1 stack de armadura (máx 5, −7% daño recibido por stack); sin daño 2s pierde 1 stack/s. Los stacks también suben el daño infligido.
- **Métodos:** `onDamageReceived` (gana stack, resetea decay), `onUpdate` (decay), `onKill` (vacío), `getDamageReduction()` (−7%/stack), `getDamageMultiplier()` (+x%/stack vía Constants), `getArmorStacks()`.

#### `ReliquiaMago` — Resonancia Caótica
- **Responsabilidad:** las balas rebotan 1 vez al enemigo más cercano (radio 200u). La lógica de rebote vive en `CollisionManager`; aquí solo declara `getBounces()=1`.
- **Métodos:** `onDamageReceived`/`onKill`/`onUpdate` (vacíos), `getBounces()`=1.

#### `ReliquiaTirador` — Momentum de Combate
- **Responsabilidad:** las kills acumulan Combo (máx 10); sin kill 2s pierde 1/s. Cada punto de combo = −3% cooldown (y +daño).
- **Métodos:** `onKill` (gana combo), `onUpdate` (decay), `onDamageReceived` (vacío), `getCooldownMultiplier()` (−3%/combo), `getDamageMultiplier()` (+x%/combo vía Constants), `getComboCount()`.

---

### 3.9. `weapons` — armas, dropper y evolución

**Propósito:** todo el sistema de armas: clase base y subtipos (auto/skill), pool de plantillas, generación de drops tiered con afijos, cadenas de evolución y la API de inscripciones (lado arma).

**Clases (por importancia):**

1. **`Weapon`** *(abstract)* — *la más importante: contrato base de toda arma; define stats, cadencia efectiva, afinidad e inscripciones.*
2. **`WeaponNormal`** — armas de ataque básico (auto-fire): patrones de disparo, daño con crítico, normalización daño/cadencia.
3. **`WeaponDropper`** — fábrica de drops: mapea los 30 weapon_id a tipo/daño/afinidad y los genera con sesgo de rol y tier.
4. **`WeaponSkill`** — armas de habilidad (Q/E): blast, láser, grimorio de zona, cañón, Aegis.
5. **`WeaponPool`** — pool estático de las plantillas base.
6. **`WeaponEvolutionCatalog`** — mapa de evoluciones por duplicado.
7. **`Inscription`** *(interface)* / **`InscriptionPool`** — API de inscripciones.
8. **`WeaponType`** / **`WeaponCategory`** *(enums)*.

#### `Weapon` *(abstract)*
- **Responsabilidad:** base de toda arma. Campos `final` de stats (tipo, categoría, tipo de daño, daño base, cooldown base, bonus de HP/DEF/RES/maná, multiplicador de velocidad, afinidad de rol) + estado mutable (cooldownTimer, `rolledInstance`, `tierId`, lista de inscripciones). Calcula la **cadencia efectiva** (fuente única) y agrega los efectos de inscripción.
- **Sistema/metodología:** clase base abstracta; **object pooling** (instancias pre-alocadas por `WeaponPool`); composición con `WeaponInstance` (datos del drop) e inscripciones acumulables (máx 3).
- **Métodos:**
  - constructor protegido (todos los campos final).
  - `boolean hasAffinityFor(Role.Tipo)` — ¿da el bonus de afinidad a ese rol?
  - `float effectiveCooldown(Player p)` — **cadencia efectiva**: `cd_base × afinidad / multCadencia × (1−afijo%)`, con suelo `MIN_WEAPON_CD`. La usan el bucle de disparo y la normalización daño/cadencia.
  - Inscripciones: `boolean addInscription(Inscription)`, `boolean hasInscriptions()`, `float inscriptionDamageMult()`, `int inscriptionExtraPierce()`, `boolean inscriptionBypassesDefense()`, `void inscriptionsOnHit(Player, Enemy, int)`, `String inscriptionNames()`.
  - `abstract Weapon clonar()` — copia independiente (timers a 0); la usa `WeaponPool`.

#### `WeaponNormal extends Weapon`
- **Responsabilidad:** arma de auto-disparo. `GameScreen` la dispara cuando su cooldown llega a 0. Selecciona el **patrón de disparo según `wtypeId`** (espada/daga/mandoble→melee; arco/ballesta/pistola/báculo/varita→proyectiles; grimorio→blast fallback), aplica daño con crítico, inscripciones y normalización daño/cadencia, y los procs pasivos (`passiveSkillId`).
- **Sistema/metodología:** data-driven (wtypeId/passiveSkillId del JSON); colisiones melee/blast vía `CollisionManager`; crítico vía `RNG`; **crítico encadenado**; pieza compartida `fireCannonFan` (lanzagranadas/cañones).
- **Métodos:**
  - constructor.
  - `void shoot(Player, BulletPool, EnemyPool, float aimAngle, int slotIndex)` — calcula daño (con crítico + inscripción + cadenceFactor), resuelve el patrón por `wtypeId` (caso especial lanzagranadas), spawnea balas/melee.
  - `float autoAimRange()` — rango de auto-aim (melee corto vs range/magia).
  - `Bullet spawnBullet(...)` *(private)* — spawnea una bala con daño secundario y flags.
  - `static void fireCannonFan(...)` — abanico de 3 que sueltan `DamageZone` al destino (compartido entre lanzagranadas auto y cañones skill).
  - `void applyPassive(Bullet)` *(private)* — aplica el proc del `passiveSkillId` (burn/poison/pierce/lifesteal/slow/armor-break/chaos).
  - `void shootLegacy(...)` *(private)* — patrones para armas sin `wtypeId` (fallback).
  - `Weapon clonar()` — copia.
  - `int calcDamage(Player)` *(private)* — daño base × multiplicadores (upgrade, reliquia, afinidad) + tirada de afijos; **crítico** (con amuleto de crítico) y **crítico encadenado**.
  - `float cadenceDamageFactor(Player)` *(private)* — normalización: `(cd/REF)^k` para que armas rápidas no disparen un DPS desproporcionado.

#### `WeaponSkill extends Weapon`
- **Responsabilidad:** arma activada por el jugador (Q/E). `GameScreen` valida maná y cooldown y llama a `activate(...)`. Ejecuta el efecto según el tipo: Martillo (blast físico), Tomo (blast caos), Láser (bala perforante 2000u), Aegis (escudo), Báculo Arcano (cañón mágico en abanico o grimorio de zona según weapon_id).
- **Sistema/metodología:** data-driven por `tierId`/`weaponId`; blast/zona vía `CollisionManager`/`DamageZonePool`.
- **Métodos:** constructor (con `manaCost`, `skillCooldownBase`), `void activate(Player, BulletPool, EnemyPool, Vector2 targetPos)` (gran `switch(type)`), `Weapon clonar()`, `int calcDamage(Player)` *(private)*, `static float tierDamageMult(String tierId)` *(private)* (espejo de tiers.json para armas de skill sin rolledInstance).

#### `WeaponPool`
- **Responsabilidad:** pool estático de las 7 plantillas de arma base (3 normales + 4 skill). Cada `get()` devuelve un clon independiente.
- **Sistema/metodología:** **object pool** estático (`EnumMap`), patrón espejo de `SharedTextures`.
- **Métodos:** `static void init()` (aloca las plantillas; idempotente), `static Weapon get(WeaponType)` (clon), `static Weapon getRandom()`, `static void dispose()`.

#### `WeaponDropper`
- **Responsabilidad:** fábrica de drops de arma. Mantiene los catálogos de los 30 weapon_id (8 melee, 8 ranged, 8 magic + 6 evoluciones) y los mapas a `WeaponType`/`DamageType`/afinidad. Genera armas con **sesgo de rol (60/25/15%)**, tier por profundidad, posible arma de skill, e inscripción aleatoria.
- **Sistema/metodología:** **patrón Factory**; datos de `WeaponData` (JSON) vía `DataManager`; afijos vía `WeaponInstanceFactory`.
- **Métodos:**
  - `static Weapon generate(int depth, Role.Tipo roleHint)` / `generate(depth, roleHint, boolean allowSkill)` / `generate(int depth)` — generación principal con/sin sesgo y bloqueo de skill.
  - `static Weapon generateById(String weaponId, int depth)` — arma concreta (para evoluciones).
  - `static Weapon buildWeapon(...)` *(private)* — crea la instancia concreta: grimorios/tomos → `WeaponSkill` de zona, cañones → `WeaponSkill` de abanico, resto → `WeaponNormal`; setea `rolledInstance` y tier.
  - `static String pickWeaponId(Role.Tipo)` *(private)* — elige weapon_id con sesgo de rol.
  - `static Role.Tipo typeToAffinity(WeaponType)` — afinidad implícita por tipo.
  - `static String depthToTier(int depth)` — T1≤1, T2≤4, T3≤8, T4≤13, T5>13.
  - `static String[] concat(...)` *(private)* — utilidad.

#### `WeaponEvolutionCatalog`
- **Responsabilidad:** mapa `weapon_id → weapon_id evolucionado` para evoluciones por duplicado (espejo de `weapon_evolutions.json`). 6 cadenas.
- **Métodos:** `static String getEvolution(String)`, `static boolean hasEvolution(String)`.

#### `WeaponType` / `WeaponCategory` *(enums)*
- **`WeaponType`**: identidad estable de las 7 plantillas (ESPADA_VERDUGO, MARTILLO_JUICIO, BACULO_ARCANO, TOMO_CAOS, PISTOLAS_GEMELAS, RIFLE_PRECISION, AEGIS_KAOS). Clave del `WeaponPool`.
- **`WeaponCategory`**: NORMAL (auto-fire) / SKILL (activada por el jugador).

---

### 3.10. `weapons.inscriptions` — inscripciones

**Propósito:** las 9 inscripciones (pergaminos), efectos pasivos que se aplican a un arma durante la run. Implementan la interfaz `Inscription`.

**Clases (por importancia):**

1. **`Inscription`** *(interface, en el paquete padre)* — *contrato común.*
2. Las 9 implementaciones + `EchoQueue` (cola auxiliar de la del Eco).

#### `Inscription` *(interface)*
- **Responsabilidad:** contrato de inscripción: `onHit(Player, Enemy, int rawDamage)` + defaults `damageMult()`=1, `extraPierce()`=0, `bypassesDefense()`=false, y `getName()`.
- **Sistema/metodología:** patrón **Strategy** con métodos default; acumulables (máx 3 por arma, efectos agregados en `Weapon`).

Las 9 implementaciones (todas con `onHit` y `getName`):
- **`InscripcionIgnea`** ("Ignea") — aplica BURN (quemadura) al impactar.
- **`InscripcionVampirica`** ("Vampirica") — cura 10% del daño; `damageMult()`=0.9 (penalización).
- **`InscripcionVampiricaMana`** ("Vampirica Mana") — +2 maná por impacto.
- **`InscripcionDelEco`** ("Del Eco") — encola en `EchoQueue` un golpe diferido del 40% del daño.
- **`InscripcionDeVacio`** ("De Vacio") — `bypassesDefense()`=true; `damageMult()`=0.75 (la bala ignora defensa).
- **`InscripcionSismica`** ("Sismica") — aturde al enemigo (`stunTimer`).
- **`InscripcionDelCaos`** ("Del Caos") — efecto aleatorio: BURN / POISON / cura / maná.
- **`InscripcionResonante`** ("Resonante") — acumula stacks al golpear el mismo objetivo; `damageMult()`=1+5%/stack (máx 10); resetea al cambiar de objetivo.
- **`InscripcionEspectral`** ("Espectral") — `extraPierce()`=1.

#### `EchoQueue`
- **Responsabilidad:** cola estática de golpes diferidos de `InscripcionDelEco`; `GameScreen` la avanza cada frame.
- **Métodos:** `static void add(Enemy, float damage)` (encola con timer 2s), `static void tick(float delta)` (aplica los golpes vencidos), `static void clear()`. Clase interna `PendingHit`.

---

### 3.11. `items` — amuletos

**Propósito:** los 12 amuletos equipables (3 slots). El efecto plano de cada uno está en `amulets.json`; aquí se enumeran los tipos y se eligen al azar.

**Clases:**

1. **`AmuletType`** *(enum)* — *los 12 tipos de amuleto.*
2. **`AmuletPool`** — selección aleatoria.

#### `AmuletType` *(enum)*
- **Responsabilidad:** identidad de los 12 amuletos. Cada constante documenta su efecto: SED_DE_SANGRE (maná/kill), GUARDIAN_DE_LA_ARENA (maná si no recibes daño en la oleada), PIEL_DE_PIEDRA (+40 HP), BOTAS_RAPIDAS (+20% vel), COLLAR_VAMPIRICO (12% lifesteal), TOTEM_REGEN (+2 HP/s), TALISMAN_MANA (+25 maná), AMULETO_CRITICO (+8% crítico), AMULETO_EXPLOSION (explosión al matar con crítico), AMULETO_ESPECTROS (proyectil cada 10 kills), AMULETO_TIEMPO (ralentiza enemigos cada 45s), AMULETO_ARMADURA (+15 DEF, −10% vel).
- **Nota:** los bonus de stat plano viven en `amulets.json` (vía `DataManager`); los efectos de proc son flags que `Player.recalcAmuletBonuses()` activa por tipo.

#### `AmuletPool`
- **Responsabilidad:** selección aleatoria uniforme de un `AmuletType`.
- **Métodos:** `static AmuletType getRandom()`.

---

### 3.12. `ui` — HUD y fuentes

**Propósito:** la capa de interfaz: HUD permanente, todos los overlays modales del juego, widgets reutilizables y la gestión de fuentes.

**Clases (por importancia):**

1. **`HUD`** — *la más importante (1458 líneas): dibuja toda la interfaz en juego y los overlays; mantiene el estado mostrado (vida, XP, maná, oleada, slots, score…).*
2. **`FontManager`** — singleton de fuentes (FreeType).
3. **`HudWidgets`** — primitivas de dibujo reutilizables.

#### `HUD`
- **Responsabilidad:** dibuja el HUD permanente (vida, barra de XP, maná, temporizador, oleada, score, slots de arma/amuleto, barra de combo, barra de HP de jefe) y **todos los overlays modales** (swap de arma, scroll, swap de amuleto, cofre-ruleta, pausa, inventario) más las pantallas de victoria/derrota embebidas. Mantiene el estado a mostrar (lo alimenta `GameScreen` con setters) y la lógica de XP/nivel.
- **Sistema/metodología:** viewport fijo separado del mundo; `SpriteBatch` + `ShapeRenderer`; usa `FontManager`, `HudWidgets`, `ItemSprites`; hit-test de overlays por geometría compartida. Clase interna `WeaponCard` (DTO de tarjeta de arma).
- **Métodos (agrupados; ~60 públicos):**
  - *Ciclo de vida:* `HUD(int w, int h)`, `resize(int,int)`, `update(float delta)`, `render(SpriteBatch)`, `dispose()`.
  - *Setters de estado (los llama GameScreen):* `setHealth(int,int)`, `setMana(float,float)`, `setWave(int)`, `setLevel(int)`, `addScore(int)`, `addExperience(float)`, `setWeaponSlot(...)` (3 sobrecargas), `setSlotWeaponId(int,String)`, `setSlotAffix(int,String)`, `setAmuletSlots(AmuletType[])`, `setAmuletFlags(boolean,boolean)`, `setRelicDisplay(String,int)`, `setBossHealth(...)` (3 sobrecargas), `clearBossHealth()`, `setGodMode(boolean)`, `setChestPickupPrompt(String)`/`clearChestPickupPrompt()`.
  - *Notificaciones/feedback:* `showEvolutionNotification(String)`, `showPickupNotification(String)`, `showComboFloater(int)`, `flashComboMax()`, `showManaInsuficienteFeedback()`.
  - *Getters:* `getSurvivalTime()`, `getScore()`, `getLevel()`, `getArmasText()`.
  - *Overlays (render + hit-test):* `renderScrollMenu(...)`, `renderSwapMenu(...)`, `renderSwapMenuCards(...)`, `renderChestMenu(...)` + `getChestMenuCardAt(x,y)`, `renderAmuletSwapMenu(...)`, `renderPauseMenu(...)` + `getPauseMenuOption(x,y)`, `renderInventoryOverlay(...)` + `getInventoryHoveredSlot(x,y)`, `renderVictoria(...)`/`renderGameOver(...)`.
  - *Estáticos de formato:* `static String formatWeaponName(String)` (guiones bajos → espacios), `static String amuletFullName(AmuletType)`.

#### `FontManager`
- **Responsabilidad:** singleton que genera y posee las **5 fuentes** (title 68px, heading 40px, large 28px, medium 20px, small 14px) vía FreeType, con soporte de caracteres españoles.
- **Sistema/metodología:** **patrón Singleton**; generación FreeType (`FreeTypeFontGenerator`).
- **Métodos:** `static FontManager get()` (lazy init), `static boolean exists()` (sin forzar carga), `static void disposeAll()`; campos públicos `title/heading/large/medium/small`.

#### `HudWidgets`
- **Responsabilidad:** primitivas de dibujo reutilizables del HUD (DRY). Centraliza el patrón de barra de stat (dos pasadas de `ShapeRenderer`).
- **Métodos:** `static void statBar(ShapeRenderer, x, y, w, h, pct, bg, fill, border)` — barra de stat genérica (fondo + relleno proporcional + borde).

---

### 3.13. `utils` — colisiones, rejilla, RNG, partículas, audio, sprites

**Propósito:** las utilidades transversales: la fachada de colisiones, la rejilla espacial, las constantes, el RNG, los efectos de estado, las partículas, el audio, el culling y todo el sistema de sprites/texturas.

**Clases (por importancia):**

1. **`CollisionManager`** — *la más importante: fachada estática ÚNICA de toda colisión (ADR-002); resuelve daño, estados, procs, lifesteal, rebotes y kills.*
2. **`Constants`** — todas las constantes de gameplay (fuente de verdad de tuning).
3. **`SpatialGrid`** — rejilla espacial hash (broad-phase O(n)).
4. **`RNG`** — generador aleatorio con semilla.
5. **`DamageType`** / **`StatusEffect`** — tipos de daño y efectos de estado.
6. **`Movement`** / **`AutoAim`** / **`RenderCull`** — helpers de IA, auto-apuntado y culling.
7. **`Particle`** / **`ParticlePool`** — partículas.
8. **`Assets`** / **`AudioManager`** — carga de assets y audio.
9. **`SharedTextures`** / **`SpriteSheets`** / **`AnimationSheets`** / **`EnemySprites`** / **`ItemSprites`** — sprites y texturas.

#### `CollisionManager`
- **Responsabilidad:** **fachada estática única** de toda la colisión del juego (ADR-002). Resuelve balas-vs-enemigos, jugador-vs-enemigos (daño de contacto + veneno), balas enemigas-vs-jugador, explosiones de Maldito, ataques de área (melee/blast/zona), cálculo de daño por tipo (resistencias, inmunidades, caos), efectos on-hit (estados, procs PSK, lifesteal, inscripciones), rebotes y registro de kills + overkill + partículas + loot. Usa `SpatialGrid` como broad-phase.
- **Sistema/metodología:** **patrón Facade** estático; **broad-phase** con rejilla espacial; lee `Constants`; dispara `ParticlePool`/`AudioManager`.
- **Métodos:**
  - `static void rebuildGrid(EnemyPool)` — reconstruye la rejilla cada frame (obligatorio antes de los checks).
  - `static int checkBulletsVsEnemies(Player, BulletPool, EnemyPool)` — balas del jugador contra enemigos (vía grid); devuelve kills.
  - `static int checkPlayerVsEnemies(Player, EnemyPool)` — daño de contacto al jugador (el del enemigo más fuerte tocando; aplica veneno de Maldito).
  - `static void checkEnemyBullets(EnemyBulletPool, Player)` — balas enemigas contra el jugador.
  - `static int checkMalditoExplosions(EnemyPool)` — procesa las explosiones de Malditos muertos.
  - `static int checkMelee(...)` (2 sobrecargas) — arco melee (con `passiveSkillId` opcional).
  - `static int checkBlast(...)` — daño en círculo (hechizo pesado, skills).
  - `static int checkZone(...)` — daño en zona persistente por tick (con slow opcional); lo llama `DamageZone`.
  - `static Enemy nearestEnemy(EnemyPool, Vector2, float maxRange)` — enemigo más cercano (auto-aim/contraataque).
  - Internos *(private)*: `processHit(...)` (impacto de bala: daño, estados, procs, lifesteal, inscripciones, rebote), `triggerMalditoExplosion(...)`, `applyStatusOnDamage(...)`, `applyOnHitEffects(...)`, `applyMeleeWeaponPassive(...)`, `contactDamageFor(Tipo)`, `calculateDamage(raw, type, enemy, ignoresDefense)` (resistencias/inmunidades: ESPECTRAL inmune a físico y débil a fuego, GUARDIAN débil a mágico, CAOS ignora 50% def+res), `overlap`, `angleDiff`, `nearestActive`.

#### `Constants`
- **Responsabilidad:** **fuente única de verdad** de todo el tuning de gameplay (~340 valores): resolución, arena, radios de bala, daño de contacto por tipo, parámetros melee/mágicos, auto-aim, explosiones, efectos de estado, zonas, cañones/grimorios, maná/overkill, crecimiento por nivel, multiplicadores de reliquia, oleadas/spawn, jefes (HP, intervalos, fases), elites, escalado por profundidad, cofre/scroll/amuleto, afinidad de arma, Aegis, partículas… Todo `public static final` (RNF-04: sin valores de gameplay en la lógica).
- **Sistema/metodología:** clase de constantes.

#### `SpatialGrid`
- **Responsabilidad:** rejilla espacial hash para el broad-phase de colisiones (celda 200u). Reduce O(n·m) a O(k) por bala consultando solo las celdas vecinas.
- **Métodos:** `clear()`, `insert(Enemy)`, `getNearby(x,y,radius)` (enemigos en las celdas que cubren el círculo; array reutilizado), internos `cellKey/cellCoord/packKey`.

#### `RNG`
- **Responsabilidad:** fuente central de aleatoriedad con semilla (`RandomXS128`). Espejo exacto de `MathUtils`; `setSeed` siembra **también** `MathUtils.random` para que la run sea reproducible sin migrar las 70 llamadas existentes.
- **Métodos:** `setSeed(long)`, `reseed()` (semilla nueva por `nanoTime`), `getSeed()`, espejo de MathUtils (`random()`/`random(float/int...)`, `randomBoolean(...)`, `randomSign()`), y acceso directo `nextInt(bound)`/`nextFloat()`.

#### `DamageType` *(enum)*
- **Responsabilidad:** los 7 tipos de daño: FISICO, MAGICO, A_DISTANCIA, FUEGO, VENENO, CAOS (ignora 50% def+res), CAOS_PRIMORDIAL (variante del caos del Tomo).

#### `StatusEffect`
- **Responsabilidad:** efecto de estado de un enemigo (BURN/POISON): tipo, duración, daño por tick e intervalo. BURN tiene prioridad sobre POISON.
- **Métodos:** `apply(Tipo, duration, damage)`, `isActive()`, `tickInterval()`, `clear()`; `enum Tipo {NONE, BURN, POISON}`.

#### `Movement`
- **Responsabilidad:** helpers de movimiento de IA (DRY): `seek` (persecución), `flee` (huida), `orbit` (strafe perpendicular/kiting). Escriben en el `velocity` recibido.
- **Métodos:** `static void seek/flee/orbit(Vector2 velocity, Vector2 position, Vector2 target, float speed)`.

#### `AutoAim`
- **Responsabilidad:** auto-apuntado por rango (estilo Brotato): ángulo al enemigo más cercano en `range`, o `fallbackAngle` (ratón) si no hay. Sin estado.
- **Métodos:** `static float angle(EnemyPool, Vector2 origin, float range, float fallbackAngle)`.

#### `RenderCull`
- **Responsabilidad:** frustum culling sencillo (rect visible de cámara + margen). Evita draw calls de entidades fuera de pantalla en la arena enorme.
- **Métodos:** `static void setViewport(OrthographicCamera, float margin)` (una vez/frame), `static boolean visible(float x, float y)`.

#### `Particle` / `ParticlePool`
- **Responsabilidad:** partículas cuadradas simples (muerte, impacto, explosión). `ParticlePool` es un pool estático que se actualiza/dibuja cada frame.
- **Sistema/metodología:** **object pool** estático (recicla el más antiguo si está lleno).
- **Métodos `Particle`:** `activate(...)`, `update(float)`, `alpha()`. **`ParticlePool`:** `clear()`, `update(float)`, `render(ShapeRenderer)`, `spawn(x,y,count,speed,life,r,g,b)`, `spawnDeath(x,y,Tipo)`, `spawnImpact(x,y)`, `spawnExplosion(x,y)`.

#### `Assets`
- **Responsabilidad:** orquestador único de carga/liberación de assets: una lista ordenada de **pasos** (fuentes → texturas → sprites → audio → datos), cada uno con etiqueta. `LoadingScreen` los ejecuta de uno en uno.
- **Métodos:** `stepCount()`, `stepLabel(int)`, `runStep(int)`, `loadAll()`, `dispose()`. Clase interna `Step`.

#### `AudioManager`
- **Responsabilidad:** fachada estática de audio (SFX + 3 pistas de música con progresión inicial→elite→boss, sin retroceso). No-op si falta el fichero.
- **Sistema/metodología:** Facade estático; máquina de fases de música.
- **Métodos:** `load()`, `startMusic()`, `stopMusic()`, `playEliteMusic()`, `playBoss()`, `endBossMusic()` (no-op: la música de boss se mantiene), `playShot()/playHit()/playDeath()/playLevelUp()`, `dispose()`, e internos de carga/play.

#### `SharedTextures`
- **Responsabilidad:** texturas procedurales compartidas (jugador fallback, enemigo blanco, jefes, balas, drop de arma) generadas por `Pixmap`.
- **Métodos:** `load()`, getters (`getPlayer/getEnemyWhite/getGuardian/getArquero/getDevastador/getBala/getBalaEnemiga/getWeaponDrop`), `dispose()`.

#### `SpriteSheets`
- **Responsabilidad:** sprites estáticos por dirección de los 3 personajes (fallback de animación). Constantes `DIR_SOUTH/EAST/NORTH/WEST`.
- **Métodos:** `load()`, `getSprite(Role.Tipo, int dir)`, `dispose()`.

#### `AnimationSheets`
- **Responsabilidad:** sprites animados de personaje (idle/walk/attack/heavy por dirección), cargados de PixelLab.
- **Métodos:** `load()`, `getFrame(Role.Tipo, Anim, int dir, int frame)`, `frameCount(Role.Tipo, Anim)`, `dispose()`; `enum Anim {WALK, IDLE, ATTACK, HEAVY_ATTACK}`.

#### `EnemySprites`
- **Responsabilidad:** sprites animados de los enemigos por tipo y dirección. Constantes `DIR_*`.
- **Métodos:** `load()`, `getFrame(Enemy.Tipo, int dir, float animTimer)`, `dispose()`.

#### `ItemSprites`
- **Responsabilidad:** iconos de armas (por weapon_id), amuletos (por tipo) y cofre.
- **Métodos:** `load()`, `getWeapon(String weaponId)`, `getAmulet(AmuletType)`, `getChest()`, `dispose()`.

---

### 3.14. `data` + `data.model` — catálogos JSON

**Propósito:** carga del contenido externalizado en JSON (Gson) y generación de instancias de arma con afijos. `data.model` son los POJOs que mapean cada catálogo.

**Clases (por importancia):**

1. **`DataManager`** — *la más importante: singleton que carga todos los catálogos JSON y los sirve por id.*
2. **`WeaponInstanceFactory`** — tira una `WeaponInstance` (daño efectivo + afijos) desde weapon_id + tier.
3. **`WeaponInstance`** — instancia de arma generada (datos del drop).
4. **`RolledAffix`** — un afijo tirado.
5. **`data.model.*`** — POJOs de los catálogos.

#### `DataManager`
- **Responsabilidad:** singleton que carga al arranque los catálogos JSON usados por gameplay (tiers, characters, amulets, enemies, weapons, weaponaffixes, depthscaling) y los sirve por clave. Política de fuente de verdad: JSON = armas/tiers/afijos, depth scaling, stats de personajes, amuletos y stats base de enemigos; el comportamiento (cooldowns, fases) queda en código.
- **Sistema/metodología:** **Singleton** + Gson (`LOWER_CASE_WITH_UNDERSCORES`); mapas por id.
- **Métodos:** `static DataManager getInstance()`, `<T> List<T> load(path, clazz)` *(private)*, getters por id (`getCharacter/getAmulet/getEnemy/getWeapon/getTier/getAffix`), `getAffixList()`, `getAllWeapons()`, `getAllTiers()`, `getDepthScaling(int depth)` (con techo si se pasa del último).

#### `WeaponInstanceFactory`
- **Responsabilidad:** tira una `WeaponInstance` para un weapon_id + tier (aplica multiplicadores de tier al daño/velocidad/crítico y tira los afijos elegibles ponderados). Calcula el daño por golpe.
- **Sistema/metodología:** **Factory** + Singleton; tirada ponderada de afijos.
- **Métodos:** `static getInstance()`, `WeaponInstance roll(weaponId, tierId)`, `float rollHitDamage(WeaponInstance)` (random(min,max) + dmg_flat, × (1+dmg_pct)), internos `eligibleAffixes(tier)`, `rollAffixes(eligible, slots)`, `weightedPick(pool)`.

#### `WeaponInstance`
- **Responsabilidad:** datos inmutables del arma generada: weapon_id, tier, rango de daño efectivo, velocidad, crítico y lista de afijos tirados.
- **Métodos:** `getAffixes()`, `float getSumStat(String stat)` (suma de afijos de esa stat).

#### `RolledAffix`
- **Responsabilidad:** un afijo concreto tirado: `affixId`, `stat`, `value` (todos `final`).

#### `data.model.*` (POJOs de catálogo)
DTOs sin lógica (campos públicos, mapeados por Gson). Catálogos **cargados** activos: `TierData` (T1-T5: mults de daño/velocidad/crítico, slots de afijo), `CharacterData` (stats de los 3 roles), `AmuletData` (bonus planos de amuleto), `EnemyData` (stats base de enemigo), `WeaponData` (datos de las 30 armas: daño, velocidad, crítico, wtype, passive), `WeaponAffixData` (afijos: stat, rango, tier mínimo, peso), `DepthScalingData` (mults por profundidad). Catálogos del rediseño RPG **no cargados** (documentación/futuro): `BossPhaseData`, `DamageTypeData`, `EffectData`, `EnemyAttackData`, `EnemyAttackPoolData`, `EnemyImmunityData`, `EnemyLootData`, `EnemyResistanceData`, `LootTableEntryData`, `PlayerAttributeData`, `SkillData`, `WeaponTypeData`.

---

### 3.15. `db` — persistencia SQLite (DAO)

**Propósito:** persistencia en SQLite del historial de partidas, kills, armas y la meta-progresión (tokens), vía patrón DAO.

**Clases (por importancia):**

1. **`DBManager`** — *la más importante: fachada de persistencia; crea el esquema, guarda runs (transaccional) y gestiona tokens y leaderboard.*
2. **`RunDAOImpl`** — implementación JDBC del DAO.
3. **`RunDAO`** *(interface)* — contrato DAO.
4. **`DBConnection`** — factoría de conexión (ruta única).
5. **`RunVO`** — value object de una partida.

#### `DBManager`
- **Responsabilidad:** fachada estática de persistencia. Crea el esquema (DDL idempotente: `tipo_enemigo`, `run`, `run_kill`, `run_arma`, `meta_tokens` + índices + migración defensiva de `semilla`), siembra el catálogo de tipos desde el enum, guarda runs en **transacción** (run + kills + armas con rollback ante error), gestiona los **tokens** de meta-progresión y el leaderboard.
- **Sistema/metodología:** **Facade** sobre DAO + JDBC; transacciones (commit/rollback); init perezoso (`ensureInit`).
- **Métodos:** `ensureInit()`/`initDB()` *(private)*, `static int guardarRun(RunData)` (transaccional), `static int addTokens(int)`, `static int spendTokens(int)` (reroll del cofre), `static int getTokensTotal()`, `static int calcularTokens(score, level, waves)`, `static List<RunVO> getTop10()`. Clase interna `RunData` (DTO de entrada con kills, armas e inscripciones).

#### `RunDAO` *(interface)*
- **Responsabilidad:** contrato DAO de la entidad run.
- **Métodos:** `int guardar(RunVO)`, `void guardarKills(runId, tipos[], cantidades[])`, `void guardarUpgrades(...)`, `void guardarReliquia(...)`, `void guardarArmas(runId, armas[], inscripciones[])`, `List<RunVO> obtenerTop10()`.

#### `RunDAOImpl implements RunDAO`
- **Responsabilidad:** implementación JDBC. Usa `PreparedStatement` (evita inyección SQL) y `addBatch/executeBatch` para kills/armas. `obtenerTop10` ordena por score (todas las runs, no solo ganadas).
- **Sistema/metodología:** **patrón DAO** + JDBC; recibe la `Connection` por constructor (inyección).
- **Métodos:** implementa los del DAO + `int resolverIdCatalogo(tabla, nombre)` *(private)*.

#### `DBConnection`
- **Responsabilidad:** factoría de conexión SQLite con **ruta única** anclada a la raíz del proyecto (resuelve `assets/` → raíz para que IntelliJ y `gradlew lwjgl3:run` usen el mismo `.db`).
- **Métodos:** `static String resolveDbPath()` *(private)*, `static String getDbPath()`, `static Connection getConnection()`.

#### `RunVO`
- **Responsabilidad:** value object de una partida: id, personajeId, score, tiempo, nivel, maná total, completada, semilla.
- **Métodos:** dos constructores (vacío / con datos).

---

## 4. DESARROLLO EN PROFUNDIDAD DE LOS SISTEMAS CLAVE

### 4.1. Bucle de juego (game loop) y máquina de pantallas

**Cómo funciona.** LibGDX impone el ciclo de vida: `KaosuarinaGame extends Game` delega cada frame en la `Screen` activa vía `render(delta)`. El flujo de pantallas es: `LoadingScreen` → `MainMenuScreen` → `CharacterSelectScreen` → `GameScreen` → (`WinScreen` | `GameOverScreen`) → menú. Cada pantalla tiene su propia cámara y `FitViewport` (resolución lógica 1280×720 que escala a la ventana).

El **bucle real** vive en `GameScreen.render(delta)`. Cada frame:
1. `resolveState()` decide el estado efectivo (FSM): los terminales (`WON`/`LEVEL_UP`/`GAME_OVER`) dibujan y salen; si no, sigue.
2. Input global: F1 (god mode), TAB (inventario), ESC (pausa).
3. Según `state`: solo `PLAYING` avanza el mundo (`procesarInput → actualizarJuego → procesarColisiones → detectarLevelUp`); cada overlay corre su propio update.
4. `actualizarHudSlots()` + `renderizar()` + overlays.

**Por qué.** El patrón `Screen` es el estándar de LibGDX y separa limpiamente cada estado de UI. El `delta` variable hace el juego independiente del framerate (Vsync 60 FPS). La FSM `GameState` (ver 4.x) garantiza que solo un overlay esté activo a la vez.

**Clases que participan.** `KaosuarinaGame`, todas las `screens.*`, `GameState`, `Difficulty`.

### 4.2. Object pooling

**Cómo funciona.** Ninguna entidad se crea con `new` dentro del bucle. Los pools se pre-alocan en `GameScreen.inicializar()`: `BulletPool` (500), `EnemyPool` (150), `EnemyBulletPool` (200), `DamageZonePool` (32), `ParticlePool` (estático). Cada entidad tiene un flag `active`; reciclar = recorrer el array buscando el primer inactivo (`obtain()`) y llamar a su `activate(...)` (que resetea TODOS los campos). Al "morir", `active=false` y la instancia vuelve a estar disponible.

La base genérica `ProjectilePool<T extends Projectile>` (con `Supplier<T>` como factoría) centraliza el boilerplate de pre-alocar, recorrer update/render (con culling) y obtener inactivo, eliminando duplicación entre `BulletPool` y `EnemyBulletPool`.

**Por qué.** En un bullet-hell con cientos de entidades, crear/destruir objetos cada frame dispararía el recolector de basura (GC) y provocaría tirones perceptibles a 60 FPS. Pre-alocar y reciclar = cero asignaciones en el loop = sin pausas de GC (ADR-001, RNF-01).

**Clases.** `ProjectilePool`, `BulletPool`, `EnemyBulletPool`, `EnemyPool`, `DamageZonePool`, `ParticlePool`, `WeaponPool`.

### 4.3. Detección de colisiones + rejilla espacial (SpatialGrid)

**Cómo funciona.** Toda la colisión pasa por la fachada estática `CollisionManager` (ADR-002). El orden cada frame en `GameScreen.procesarColisiones()`:
1. `rebuildGrid(poolEnemigos)` — vacía la `SpatialGrid` e inserta los enemigos activos en celdas de 200u.
2. `checkBulletsVsEnemies` — por cada bala, `grid.getNearby(...)` devuelve solo los enemigos de las celdas vecinas (no los 150); test de círculos; `processHit` aplica daño, estados, procs, lifesteal, inscripciones, rebote, kill+overkill+partículas.
3. `checkMalditoExplosions`, `checkPlayerVsEnemies` (daño de contacto), `checkEnemyBullets`.

El cálculo de daño (`calculateDamage`) aplica resistencias por tipo: ESPECTRAL inmune a físico y débil a fuego (×1.5), GUARDIAN débil a mágico, CAOS/CAOS_PRIMORDIAL ignoran 50% def+res, A_DISTANCIA media defensa, más reducción temporal por armor-break.

**Por qué.** Sin rejilla, comprobar 500 balas × 150 enemigos = 75.000 tests/frame. La `SpatialGrid` reduce cada consulta a ~9 celdas (broad-phase O(n)), bajando a ~500-2K tests típicos (ADR-007). Centralizar en una fachada hace toda la colisión depurable en un sitio (RNF-04).

**Clases.** `CollisionManager`, `SpatialGrid`, y todas las entidades.

### 4.4. Spawning de oleadas y escalado por profundidad

**Cómo funciona.** `SpawnManager.update(delta)`:
- Sube la dificultad cada `DIFICULTAD_RAMP_INTERVAL` reduciendo el intervalo de spawn (suelo `SPAWN_INTERVAL_MIN`).
- **Goteo de relleno** (trickle): si quedan ≤ `TRICKLE_MIN_ENEMIES`, mete un grupo pequeño sin esperar el timer (la arena nunca queda vacía).
- Al vencer el timer de oleada: `waveCount++`, `spawnBossesForWave()` **antes** que `spawnEnemies()` (el boss nunca se queda sin slot), y devuelve `true`.
- `spawnEnemies()`: cantidad = `SPAWN_BASE + waveCount×SPAWN_PER_WAVE + random`; a partir de `eliteWaveStart` añade elites con `eliteTipo(wave)` (tabla por tramos).

**Doble profundidad** (decisión de balance clave, `GameScreen.actualizarJuego`):
- **Drops** (tier de armas): `currentDepthForDrops = initialDepth + nivel − 1` → mejor loot al progresar.
- **Enemigos** (HP/daño/velocidad): `enemyDepth = initialDepth + waveCount/2` → atado a la **oleada**, no al nivel. Esto evita que subir de nivel endurezca a los enemigos (bug histórico: a lvl 11 tenían ×4.9 HP en oleada 9).

El escalado lo aplica `Enemy.applyDepthScaling(DepthScalingData)` al spawnear (bonus extra a jefes y elites).

**Por qué.** Atar la cantidad y dureza a la oleada (no al nivel) hace que progresar nunca penalice. El goteo evita los huecos muertos entre oleadas.

**Clases.** `SpawnManager`, `EnemyPool`, `Enemy`, `DepthScalingData`/`DataManager`, `Constants`, `Difficulty`.

### 4.5. Sistema de jefes (BossManager + fases)

**Cómo funciona.** 4 jefes en oleadas fijas (`SpawnManager.spawnBossesForWave`): **Guardián (10)**, **Arquero (14)**, **Fragmentado (16)**, **Devastador (30)**. `BossManager.update(delta)` cachea referencias a cada uno, detecta su muerte y publica **flags por frame** (`guardianDied`, `victoryTriggered`, posiciones…) que `GameScreen` lee tras `update()` para reaccionar (soltar cofre/scroll, disparar victoria).

Las **fases** viven en el `behavior` del propio `Enemy`: el Devastador pasa a fase 2 bajo un umbral de HP (más rápido, invoca espectrales, dispara espirales), el Fragmentado tiene 3 fases (cambian def/res/velocidad). `BossManager` aplica el daño de las ondas expansivas al jugador (lee los flags `shockwaveThisFrame`/`spiralThisFrame` que el behavior pone) y dibuja los anillos/espirales. Gestiona también la barra de HP de jefe del HUD y la música (jefe se mantiene hasta el final).

**Por qué.** Separar el ciclo de vida del jefe (BossManager) de su IA (behavior en Enemy) mantiene el `GameScreen` limpio. Los flags por frame son un patrón simple de comunicación sin acoplar las clases.

**Clases.** `BossManager`, `SpawnManager`, `Enemy` (behaviors de boss), `HUD`, `AudioManager`, `Constants`.

### 4.6. Sistema de loot / drops (WeaponDropper + tiers + afijos)

**Cómo funciona.** Al morir un enemigo se marca `pendingLootDrop`; `GameScreen.procesarLootDrops()` tira `dropChancePor(tipo)` (12% normal, 35% tanque/espectral, 50% elite, 100% boss) y, si acierta, coloca un arma del pool de drops (20 slots, caducan a 30s o por distancia). El arma la genera `WeaponDropper.generate(depth, rol, allowSkill)`:
1. Posible arma de skill del rol (`SKILL_WEAPON_DROP_CHANCE`).
2. Si no, `pickWeaponId(rol)` con **sesgo 60/25/15%** (primaria/secundaria/terciaria por rol).
3. Tier por profundidad (`depthToTier`: T1≤1 … T5>13).
4. `WeaponInstanceFactory.roll(weaponId, tier)` tira el daño efectivo (× mult de tier) y los afijos elegibles ponderados (`affixSlots` del tier).
5. 30% de añadir una inscripción.

El daño por golpe se calcula en combate: `rollHitDamage` (base + dmg_flat, ×(1+dmg_pct%)) × multiplicadores de upgrade/reliquia/afinidad, y crítico.

**Por qué.** El sesgo de rol hace que el loot sea relevante para tu personaje sin eliminar la variedad. Los tiers + afijos dan profundidad de build estilo ARPG. Todo data-driven (weapons/tiers/affixes en JSON) para tunear sin recompilar.

**Clases.** `WeaponDropper`, `WeaponInstanceFactory`, `WeaponInstance`, `RolledAffix`, `DataManager` + `WeaponData/TierData/WeaponAffixData`, `Weapon`/`WeaponNormal`/`WeaponSkill`.

### 4.7. Inventario y equipo (armas, amuletos, inscripciones)

**Cómo funciona.** El jugador tiene **2 slots de arma activos + 4 de almacén** (`Player.equippedWeapons[2]` + `storageWeapons[4]`) y **3 slots de amuleto**. Recoger un arma (`triggerWeaponPickup`):
1. **Evolución**: si recoge un arma igual a una equipada con evolución (`WeaponEvolutionCatalog`), las fusiona heredando inscripciones.
2. Si hay slot activo libre, equipa; si no, almacena; si todo lleno, abre el **menú de swap** (FSM `SWAP_WEAPON`).
Las armas activas auto-disparan (cooldown) o se activan con Q/E (skill). Los amuletos aplican bonus planos (`amulets.json`) + flags de proc vía `recalcStats()`. Las inscripciones (pergaminos) se aplican a un arma (máx 3, efectos agregados) con menú de elección si hay 2 armas.

Todo intercambio llama a `recalcStats()` para evitar bonus fantasma.

**Por qué.** El límite de slots fuerza la decisión de build (la "dinámica de construcción de la build" del TFG). La evolución por duplicado premia comprometerse con un arma.

**Clases.** `Player`, `Weapon`/`WeaponNormal`/`WeaponSkill`, `WeaponEvolutionCatalog`, `AmuletType`/`AmuletPool`, `Inscription`/`InscriptionPool`, `GameScreen` (menús), `HUD`.

### 4.8. Mejoras roguelite y sinergias (UpgradeManager)

**Cómo funciona.** Al subir de nivel (`GameScreen.detectarLevelUp`), `UpgradeManager.getRandomUpgrades(3)` ofrece 3 mejoras aleatorias mejorables y filtradas por rol; `LevelUpScreen` las muestra; al elegir, `applyUpgrade` sube el nivel y `aplicarBonusUpgrade` traduce el tipo a cambios en `PlayerStats`. Hay **1 reroll por run**. El combate consulta multiplicadores (`getDamageMultiplier`, `getAttackSpeedMultiplier`, etc.) y **sinergias MEC-05** (p.ej. Vampirismo + Vida Máx 3 = lifesteal radial; Crít. Encadenado + Daño 3 = +10%). Además el subir de nivel aplica crecimiento automático del stat insignia del rol (`Player.applyLevelStatGrowth`).

**Por qué.** Centralizar todo el estado de upgrades en un manager (ADR-004) evita lógica dispersa. Las sinergias premian builds coherentes (la "dinámica de sinergias" del TFG).

**Clases.** `UpgradeManager`, `Upgrade`, `LevelUpScreen`, `PlayerStats`, `Player`, `GameScreen`.

### 4.9. Roles y reliquias (pasivas)

**Cómo funciona.** `Role` es una factoría (`caballero/mago/shooter`) que combina stats (de `characters.json`) + `Reliquia` + `AttackMode`. Cada reliquia implementa la interfaz `Reliquia` (patrón Strategy con callbacks `onDamageReceived/onKill/onUpdate` y multiplicadores default):
- **Caballero — Fortaleza Reactiva**: stacks de armadura al recibir daño (−7% daño/stack, máx 5; también +daño).
- **Mago — Resonancia Caótica**: `getBounces()=1` (las balas rebotan, lógica en CollisionManager).
- **Tirador — Momentum de Combate**: combo por kills (−3% cooldown y +daño por punto, máx 10).
El `Player` invoca la reliquia sin conocer la implementación concreta.

**Por qué.** Strategy permite que cada rol tenga una pasiva radicalmente distinta sin condicionales por rol en `Player`. Los 3 estilos (tanque/distancia/magia) inspirados en Hades.

**Clases.** `Role`, `Reliquia` + 3 implementaciones, `Player`, `CharacterData`.

### 4.10. Tipos de daño, resistencias y efectos de estado

**Cómo funciona.** 7 `DamageType`. `CollisionManager.calculateDamage` aplica la reducción según tipo (físico→defensa, mágico→resMag, a_distancia→media defensa, caos→50% de ambas) e inmunidades especiales (ESPECTRAL/GUARDIAN). Los **efectos de estado** (`StatusEffect`: BURN/POISON) se aplican on-hit (`applyStatusOnDamage`) y el enemigo los tickea en su `update` (daño periódico, BURN prioritario). El jugador tiene veneno de contacto propio (de Maldito). El CAOS_PRIMORDIAL además ralentiza.

**Por qué.** Los tipos de daño + resistencias dan la capa "RPG/builds según tipo de daño" (inspiración Elden Ring: Nightreign del TFG): elegir armas por tipo de daño importa frente a ciertos enemigos.

**Clases.** `DamageType`, `StatusEffect`, `CollisionManager`, `Enemy`, `Player`, `Constants`.

### 4.11. IA de enemigos (Strategy + Movement)

**Cómo funciona.** Cada `Enemy.Tipo` tiene un `EnemyBehavior` (interfaz funcional) registrado en `EnemyBehaviors` (`EnumMap` con method references a los `Enemy::behaviorXXX`). `Enemy.activate()` guarda su behavior una vez; `Enemy.update()` lo invoca sin ramificar por tipo cada frame. Cada behavior usa los helpers de `Movement` (seek/flee/orbit) y publica flags por frame (stomp, split, heal, summon, shockwave…) que `GameScreen.procesarSeñalesEnemigosSprint4` procesa.

**Por qué.** Sustituye un `switch(tipo)` de ~300 líneas en `update` por el patrón Strategy: añadir un enemigo = un método + una entrada en el mapa, sin tocar el bucle. `Movement` elimina la matemática de dirección duplicada (DRY).

**Clases.** `EnemyBehavior`, `EnemyBehaviors`, `Enemy`, `Movement`, `GameScreen`.

### 4.12. Contenido data-driven (DataManager + Gson)

**Cómo funciona.** `DataManager` (singleton) carga al arranque los catálogos JSON (`assets/game_data_json/...`) con Gson (`LOWER_CASE_WITH_UNDERSCORES` mapea `snake_case` JSON ↔ `camelCase` Java) a mapas por id. Es fuente de verdad de: stats de personajes, enemigos, armas, tiers, afijos, amuletos y depth scaling. El comportamiento (cooldowns, fases, spawn) queda en código/Constants.

**Por qué.** Externalizar el contenido permite tunear balance y añadir armas/enemigos editando JSON sin recompilar (RNF-04, objetivo de extensibilidad). Trabajo futuro: mover el resto de `Constants` a JSON.

**Clases.** `DataManager`, `data.model.*`, consumidores (`Role`, `Enemy`, `WeaponDropper`, `WeaponInstanceFactory`, `Player`).

### 4.13. Persistencia (DAO + SQLite) y meta-progresión

**Cómo funciona.** Al terminar la run (`GameScreen.renderGameOver/renderVictoria`), `construirRunData` empaqueta los datos y `DBManager.guardarRun` los persiste en **una transacción** (run + kills por tipo + armas/inscripciones; rollback ante error) vía `RunDAOImpl` (JDBC + `PreparedStatement`). El esquema se crea solo al arrancar (DDL idempotente). La **meta-progresión** son los tokens (`meta_tokens`): se ganan al final (`calcularTokens`) y se gastan en rerolls del cofre (`spendTokens`). El leaderboard (`getTop10`) ordena por score. `DBConnection` ancla el `.db` a la raíz del proyecto (ruta única).

**Por qué.** El patrón DAO separa la lógica de acceso a datos (Acceso a Datos del ciclo). SQLite embebido = cero instalación, un fichero. Los datos persistidos sirvieron además como **registro objetivo para validar balance** (pruebas de integración por datos). Los tokens dan continuidad entre partidas (lectura diegética del TFG).

**Clases.** `DBManager`, `RunDAO`, `RunDAOImpl`, `DBConnection`, `RunVO`, `GameScreen`.

### 4.14. Renderizado, cámara y HUD

**Cómo funciona.** Dos espacios de dibujo: el **mundo** (la cámara sigue al jugador; `SpriteBatch` para sprites, `ShapeRenderer` para suelo/arena/zonas/efectos; con frustum culling `RenderCull`) y el **HUD** (viewport fijo separado, no se mueve con la cámara). El orden por frame en `GameScreen.renderizar()`: suelo → zonas/efectos de ataque → zonas AoE de enemigos → efectos de jefe → partículas → (batch) balas/enemigos/jugador/drops/cofre → HUD → overlays modales. Gráficos base procedurales (`Pixmap` vía `SharedTextures`) + sprites de PixelLab.

**Por qué.** Separar HUD y mundo en viewports distintos es el patrón estándar: el HUD debe ser fijo. El culling evita draw calls de entidades fuera de la ventana en una arena enorme (radio 8000).

**Clases.** `GameScreen`, `HUD`, `HudWidgets`, `FontManager`, `RenderCull`, `SharedTextures`/`AnimationSheets`/`EnemySprites`/`ItemSprites`, `ParticlePool`.

### 4.15. Audio

**Cómo funciona.** `AudioManager` (fachada estática) carga 4 SFX (`Sound`) y 3 pistas (`Music`, streaming). La música tiene una **máquina de fases sin retroceso**: inicial → (al salir el primer elite) elite → (al aparecer un jefe) boss, y la de boss se mantiene hasta el final. Todo es no-op si falta el fichero (el juego corre sin assets de audio).

**Por qué.** El cambio de música por fase comunica la intensidad sin texto. Streaming (`Music`) para pistas largas evita cargar MP3 enteros a RAM.

**Clases.** `AudioManager`, `SpawnManager` (elite), `BossManager`/`SpawnManager` (boss), `GameScreen`.

### 4.16. Patrones de diseño empleados (resumen transversal)

| Patrón | Dónde | Para qué |
|---|---|---|
| **Object Pool** | `*Pool` (balas, enemigos, zonas, partículas, armas) | cero GC en el loop (ADR-001) |
| **Facade** | `CollisionManager`, `AudioManager`, `DBManager` | un punto único por subsistema |
| **Strategy** | `EnemyBehavior`/`EnemyBehaviors`, `Reliquia`, `Inscription`, `Role.AttackMode` | comportamiento intercambiable sin condicionales |
| **Factory** | `Role` (factorías), `WeaponDropper`, `WeaponInstanceFactory`, `WeaponPool` | crear objetos complejos de forma uniforme |
| **DAO + VO** | `RunDAO`/`RunDAOImpl`/`RunVO` | aislar el acceso a datos (JDBC) |
| **Singleton** | `FontManager`, `DataManager`, `WeaponInstanceFactory` | recurso global único |
| **State / FSM** | `GameState` (+ `Screen` de LibGDX) | un solo estado/overlay activo a la vez |

(Estos son los **7 patrones** que cita la presentación.)

---

## 5. PREGUNTAS DE DEFENSA

> Posibles preguntas del tribunal sobre el Word y la presentación, agrupadas por tema, con respuesta modelo apoyada en el código real y los documentos. Las respuestas usan datos canónicos (jefes 10/14/16/30, victoria en 30, 17 enemigos, 30 armas, 29 mejoras, 12 amuletos, 9 inscripciones, 3 roles, 7 patrones).

### A. Arquitectura y patrones de diseño

**P: ¿Qué patrones de diseño has usado y por qué?**
R: Siete. **Object Pool** para no crear objetos en el bucle y evitar pausas de GC en un bullet-hell a 60 FPS. **Facade** (`CollisionManager`, `AudioManager`, `DBManager`) para concentrar cada subsistema en un punto. **Strategy** para la IA de enemigos, las reliquias de rol y las inscripciones. **Factory** para roles y generación de armas. **DAO + VO** para aislar el acceso a SQLite. **Singleton** para recursos globales (fuentes, datos). **State/FSM** para los estados de la partida. Cada uno resuelve un problema concreto, no son decorativos.

**P: ¿Por qué object pooling y no crear/destruir objetos normalmente?**
R: En oleadas tardías hay cientos de balas y enemigos a la vez. Si los creara y destruyera cada frame, el recolector de basura de Java se dispararía y daría tirones visibles. Pre-alocando 500 balas, 150 enemigos, etc., y reciclándolos con un flag `active`, no hay asignación de memoria en el bucle ni pausas de GC (ADR-001).

**P: ¿Por qué centralizar todas las colisiones en una sola clase?**
R: `CollisionManager` es una fachada estática (ADR-002). Tener toda la colisión en un sitio la hace depurable y consistente: el cálculo de daño por tipo, los efectos on-hit, los rebotes y los kills viven juntos. Además usa por dentro una rejilla espacial para el broad-phase.

**P: ¿Cómo evitas el problema de rendimiento de comprobar todas las balas contra todos los enemigos?**
R: Con una rejilla espacial hash (`SpatialGrid`, celda 200u). Cada frame reconstruyo la rejilla y cada bala solo consulta las celdas vecinas (~9), no los 150 enemigos. Eso baja de ~75.000 comprobaciones a unas pocas miles (ADR-007).

**P: ¿Qué es el patrón `recalcStats()`?**
R: El `Player` reconstruye siempre sus estadísticas desde valores BASE inmutables, sumando los bonus de armas y amuletos equipados. Así, al equipar/desequipar nunca quedan "bonus fantasma" de un objeto ya quitado. Tuve un bug por esto y lo resolví guardando snapshots base (hpBase, defBase…).

### B. Tecnologías y herramientas

**P: ¿Por qué LibGDX y no Unity o Godot?**
R: Por familiaridad con Java del ciclo y por el control total sobre el código: LibGDX es un framework, no un motor con editor, así que entiendo y controlo cada línea del bucle, el render y las colisiones. Para un TFG donde quería demostrar competencia de programación, eso es una ventaja.

**P: ¿Por qué SQLite y no MySQL?**
R: Por el despliegue: SQLite es embebido, sin servidor, un único fichero que se crea solo al arrancar. El juego se distribuye como un JAR autocontenido y la base de datos viaja con él sin instalar nada. Migré de MySQL a SQLite justo por eso.

**P: ¿Cómo funciona la carga de assets sin que el juego se congele al arrancar?**
R: `Assets` define una lista ordenada de pasos de carga y `LoadingScreen` ejecuta uno por frame dibujando una barra de progreso. Cargar ~600 texturas de golpe congelaría el hilo de render; así el arranque es fluido.

**P: ¿Qué hace Gson en el proyecto?**
R: Deserializa los catálogos JSON (armas, enemigos, tiers, afijos, amuletos, personajes, escalado) a POJOs. Uso la política `LOWER_CASE_WITH_UNDERSCORES` para mapear el `snake_case` del JSON al `camelCase` de Java automáticamente.

### C. Gameplay y diseño

**P: ¿Cuál es la condición de victoria?**
R: Sobrevivir a las oleadas y derrotar al jefe final, el **Devastador del Caos**, que aparece en la **oleada 30**. Abatirlo gana la partida; si la vida llega a 0, derrota. Hay otros 3 jefes antes: Guardián (10), Arquero (14) y Fragmentado (16).

**P: ¿Diferencia entre mecánicas y dinámicas?**
R: Las mecánicas son las acciones que el jugador ejecuta directamente (moverse, atacar, abrir cofres). Las dinámicas son los comportamientos que emergen al combinar esas mecánicas con los sistemas: construir la build, buscar sinergias, hacer kiting, gestionar el maná, o apostar fichas en el cofre. No se programan como tal: surgen.

**P: ¿Cómo se diferencian los tres roles en el código?**
R: Cada `Role` combina stats propios (de `characters.json`), un `AttackMode` (melee, magia, auto-disparo) y una `Reliquia` (pasiva única vía patrón Strategy). El Caballero es tanque cuerpo a cuerpo con stacks de armadura; el Mago lanza proyectiles/área con maná y rebote; el Tirador auto-dispara doble y acumula combo. El `Player` invoca la reliquia sin saber cuál es.

**P: ¿Cómo evitas que subir de nivel haga el juego más difícil?**
R: Separé dos "profundidades". La de los enemigos (HP/daño) escala con el **número de oleada**, no con el nivel del jugador. La de los drops (tier de armas) sí escala con el nivel, para que progresar dé mejor loot. Antes estaban atadas al nivel y a nivel 11 los enemigos tenían casi ×5 de vida en la oleada 9; lo detecté con los datos de la base de datos.

**P: ¿Qué es una build y cómo se construye?**
R: La combinación de tus 2 armas activas, 3 amuletos, inscripciones y mejoras. Como los slots son limitados y cada subida de nivel te obliga a elegir una de tres mejoras, cada partida moldeas un personaje distinto según lo que encuentras y decides.

**P: ¿Cómo funcionan las sinergias?**
R: Algunas mejoras se potencian combinadas. Por ejemplo, el amuleto de crítico sube la probabilidad de crítico y la mejora Crítico Encadenado amplifica cada crítico consecutivo; juntos generan rachas que disparan el daño. Están implementadas en `UpgradeManager` (MEC-05).

**P: ¿Cómo evolucionan las armas?**
R: Por duplicado: si recoges un arma igual a una que ya tienes equipada y existe una cadena de evolución (`WeaponEvolutionCatalog`), se fusionan en la versión mejorada y hereda las inscripciones. Hay 6 cadenas.

### D. IA de enemigos

**P: ¿Cómo está implementada la IA de los 17 enemigos sin un `switch` gigante?**
R: Con el patrón Strategy. Cada tipo tiene un método de comportamiento referenciado en un `EnumMap` (`EnemyBehaviors`). Al spawnear, el enemigo guarda su comportamiento y el `update` lo invoca sin ramificar por tipo cada frame. Antes era un `switch` de ~300 líneas; ahora añadir un enemigo es un método más una entrada en el mapa.

**P: ¿Qué tipos de movimiento usan los enemigos?**
R: Tres helpers reutilizables en `Movement`: seek (persecución), flee (huida) y orbit (strafe perpendicular, para kiting). Por ejemplo el Shooter huye si estás cerca, se acerca si estás lejos y orbita en el rango medio mientras dispara.

**P: ¿Cómo gestionas las fases de los jefes?**
R: La transición de fase vive en el comportamiento del propio enemigo (umbrales de HP que cambian velocidad, ataques, def/res), y `BossManager` detecta muerte/fases y aplica el daño de las ondas al jugador mediante flags por frame. El Devastador en fase 2 invoca espectrales y dispara espirales; el Fragmentado tiene 3 fases.

### E. Persistencia y datos

**P: ¿Qué guardas en la base de datos y cómo?**
R: Cada partida: rol, score, tiempo, nivel, maná gastado, si fue victoria, la semilla RNG, las bajas por tipo de enemigo y las armas/inscripciones equipadas; más los tokens de meta-progresión. Se guarda en una transacción con `PreparedStatement` (evita inyección SQL) y rollback si algo falla, vía patrón DAO.

**P: ¿Cómo evitas inyección SQL?**
R: Todas las consultas usan `PreparedStatement` con parámetros, nunca concatenación de strings con datos del usuario.

**P: ¿Para qué te sirvió la base de datos además de los récords?**
R: Como registro objetivo para validar el balance con datos, no con impresiones. Por ejemplo, un patrón de muertes sistemáticas en las oleadas 7-10 me reveló que la dificultad escalaba con el nivel en lugar de con la oleada; lo corregí y reverifiqué con nuevas partidas.

**P: ¿Qué es la meta-progresión?**
R: Tokens que se ganan al terminar cada partida (según score, nivel y oleadas) y se conservan entre runs. Se gastan en rebarajar las recompensas del cofre. Narrativamente, el campeón conserva parte del poder del Kaos entre intentos.

### F. Metodología y proceso

**P: ¿Qué metodología seguiste?**
R: Kanban, no Scrum: flujo continuo de tareas que avanzan por estados (backlog → en progreso → revisión → hecha), con prioridades (imprescindible/recomendable/deseable) y WIP de 1 al ser un solo desarrollador. El tablero estaba en Obsidian junto a `sprint-status.yaml`. El término "sprint" en los ficheros designa iteraciones, no sprints de duración fija.

**P: ¿Cómo dabas una tarea por terminada?**
R: Cuando compilaba sin errores y la había verificado, jugando o con los datos de la base de datos, y la anotaba en el devlog de la sesión.

**P: ¿Qué papel tuvo la IA en el desarrollo?**
R: Herramienta dirigida, no generadora automática. El flujo era: yo decido y pruebo, la IA implementa y documenta, yo valido. Cada cambio requería verificación manual; la IA acelera, no sustituye el criterio del diseñador.

**P: ¿Cómo probaste el juego sin un framework de tests?**
R: Cuatro mecanismos: la compilación como filtro en cada cambio, verificación manual de cada tarea con un modo desarrollador (F1: invulnerable + maná infinito) para reproducir escenarios, playtests validados con los datos objetivos de la base de datos, y partidas completas legítimas como prueba de usuario. Como trabajo futuro contemplo añadir JUnit para las fórmulas de daño y escalado.

### G. Preguntas técnicas puntuales / "pega"

**P: La presentación dice "tres jefes en 10, 14 y 16" pero también "4 jefes". ¿En qué quedamos?**
R: Son cuatro contando al jefe final. Los tres "intermedios" aparecen en las oleadas 10, 14 y 16, y el Devastador del Caos, el final, en la 30. La métrica de la diapositiva (4 jefes) es la correcta.

**P: ¿El rendimiento de 60 FPS con 500 entidades es real?**
R: Sí, gracias a tres técnicas: object pooling (sin GC), la rejilla espacial para colisiones, y frustum culling para no dibujar lo que está fuera de pantalla en la arena (radio 8000). El presupuesto es 16 ms por frame.

**P: ¿Por qué la ventana es 1920×1080 si la resolución de diseño es 1280×720?**
R: La resolución lógica de diseño es 1280×720 y uso un `FitViewport` que escala a la ventana real manteniendo proporción. La ventana de escritorio se abre a 1920×1080, pero las coordenadas del juego y el HUD trabajan siempre en el espacio lógico.

**P: ¿Qué es el "depth scaling"?**
R: Un multiplicador de HP, daño y velocidad de los enemigos según la profundidad (atada a la oleada), definido en `depthscaling.json`. Jefes y elites reciben un bonus extra sobre esa curva.

**P: Si te diera tiempo, ¿qué mejorarías?**
R: Externalizar el resto de `Constants` a JSON para tunear sin recompilar, añadir tests automáticos (JUnit) para daño/escalado/inventario, más contenido (enemigos, roles, jefes), un árbol de habilidades persistente, y escenarios/modos nuevos (mapas procedurales, mazmorra, infinito). Está en la sección de trabajo futuro.

**P: ¿Cuál fue el mayor reto técnico?**
R: El balance y los bugs silenciosos. Los errores que no dan aviso —botín que se perdía, estadísticas que se corrompían al recalcular— fueron los más difíciles, y por eso todos los sistemas deben tener retroalimentación observable. La base de datos fue clave para diagnosticarlos con datos.

---

*Fin del documento. Generado a partir del análisis del código fuente real de `A_Game_Kaosuarina` (95 clases, ~13.800 líneas).*
