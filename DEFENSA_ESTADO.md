# DEFENSA_ESTADO — Estado vivo de la preparación de la defensa

> Fichero que lee `/GameDefense` al arrancar. Es la fuente de verdad de la preparación de
> la exposición del TFG. Actualizar al cerrar cada sesión.

- **Proyecto:** Kaosuarina (TFG DAM) — **ENTREGADO** el 15-jun-2026.
- **Autor:** Milwar Chapi Taype · **Tutor:** Adrián Prieto Campo · IES Virgen de la Paloma.
- **Foco actual:** **preparar la exposición/defensa** (ya no se toca gameplay salvo petición).
- **Carpeta de trabajo:** `C:\Users\juanj\Desktop\TFG_FINAL_MILWAR\`

## Material disponible en la carpeta

| Fichero | Qué es | Estado |
|---|---|---|
| `Plantilla_Memoria_..._GDD_MILWAR.docx` / `.pdf` | Memoria entregada (lo que tienen los jueces) | Entregada, canónica |
| `Presentaci_n_TFG_PowerPoint.pptx` | Presentación, 8 diapos | Entregada; simple a propósito |
| `Kaosuarina.jar` + `A_Game_Kaosuarina\` | Ejecutable + código para la demo | Listo |
| `LogicGame.md` | Lógica completa del juego desde el código real (árbol, paquetes, métodos, sistemas a fondo, preguntas de defensa) | ✅ Hecho (1247 líneas) |
| `Guion_v1.md` | Guion de la exposición, alineado con las 8 diapos | ✅ Hecho (v1) + **anexo de los 7 patrones** (17-jun) |
| `DEFENSA_ESTADO.md` | Este fichero | vivo |

## Decisiones de la exposición ya tomadas

- La defensa **sigue la estructura del PowerPoint** (8 diapos) pero el contenido se rellena
  con la **memoria Word/PDF** (lo único que tienen los jueces).
- **Casi toda la explicación de sistemas va ANTES de la demo** (diapos 3-5: contexto,
  mecánicas, dinámicas, loop, roles, tecnologías, objetivos).
- **En la demo (diapo 6) solo se profundiza lo que aparece en pantalla**, con bloques
  "A FONDO" enganchados al momento exacto (selección→data-driven, enemigos→Strategy/17 tipos,
  arma→tiers/afijos/evolución, jefe→persistencia/validación por datos).
- Guion con marcadores `▶ EJEMPLO (alargar)` ("por ejemplo, este contiene tal…") para estirar,
  notas `⏱` de ritmo (objetivo 12-15 min) y una chuleta final con datos canónicos.

## Datos canónicos a respetar (del código + memoria)

- 3 roles (Caballero 200/Def20 · Mago 85/maná120 regen3,5/s · Tirador 80/vel340 disparo doble).
- 17 enemigos + **4 jefes** (oleadas 10/14/16/30). **Victoria = derrotar al Devastador en la 30.**
- 30 armas T1-T5 (6 evoluciones) · 9 inscripciones · 12 amuletos · 29 mejoras · 3 dificultades.
- 7 patrones: Factory, Strategy, Facade, DAO, Object Pool, Singleton, FSM.
- Stack: Java 8 · LibGDX 1.14.0 · LWJGL3 · SQLite/JDBC · Gson · Gradle.
- OJO defensa: la diapo 3 dice "3 jefes en 10/14/16" pero son **4** contando al final (la
  métrica "4 jefes" de al lado es la correcta). Ventana 1920×1080 con resolución lógica
  1280×720 vía FitViewport.

## Pendiente para próxima sesión / Para retomar

> [!done] Hecho esta sesión (sesión 2 de defensa, 17-jun)
> - Añadido al **final de `Guion_v1.md`** el anexo **"LOS 7 PATRONES DE DISEÑO (para
>   explicarlos con TUS palabras)"**: cada patrón con *qué es* en lenguaje sencillo, *dónde
>   está en el código* (anclado a clases reales) y una *frase modelo*. Object Pool marcado
>   como el estrella + respuesta preparada a "¿por qué tantos patrones?". No se recita: es
>   apoyo para preguntas. La presentación NO se toca (está bien así, decisión del usuario).

> [!todo] Próxima sesión (sesión 3 de defensa)
> 1. El usuario va a **leer `Guion_v1.md` con calma** y traerá indicaciones concretas para la **v2**.
> 2. Posibles mejoras de la v2 ya anticipadas (a confirmar con el usuario):
>    - **Cronometraje exacto por diapo** para clavar los ~15 min.
>    - Un **guion "corto" de 8-10 min** por si recortan tiempo.
>    - Ajustar el **orden de la demo** según cómo la vaya a ejecutar realmente (¿usa F1/modo
>      dios para llegar antes a un jefe? ¿en qué rol hace la demo?).
>    - ~~Decidir si mencionar los 7 patrones~~ → **resuelto**: se mencionan por encima en la
>      diapo 4 y el detalle queda en el anexo del guion para responder preguntas.
> 3. Al terminar la v2: guardar `Guion_v2.md` y actualizar este fichero.

> [!note] Cómo retomar
> 1. Ejecutar `/GameDefense` → lee este fichero + memoria.
> 2. Abrir `Guion_v1.md` y trabajar la v2 con lo que diga el usuario.
> 3. `LogicGame.md` a mano para enriquecer ejemplos desde el código real.

---
*Última actualización: 2026-06-17 (sesión 2 de defensa: añadido el anexo de los 7 patrones al final de Guion_v1.md).*
