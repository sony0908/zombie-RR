# 🧟 REINA ROJA ZOMBIE

Juego de supervivencia medieval en **primera persona (WebGL2 3D)** con vista estratégica de **mapa completo isométrico (`[V]`)**, construido reutilizando y expandiendo las mecánicas de **Reina Roja** en un mundo abierto tras la devastación.

## Características Principales

- **Supervivencia en Primera Persona (`WebGL2` sin dependencias)**:
  - Explora un mundo infinito multi-bioma (Valle Otoñal, Tundra Helada, Desierto Helado, Desierto Dorado, Sabana Árida y Bosque Boreal) con ciclo continuo de día y noche.
  - Estadísticas vitales en tiempo real: **Salud (❤️)**, **Hambre (🍖)** e **Infección (☣️)**, con raciones rápidas (`[R]`), vendas (`[5]`) y antídoto (`[6]`).
  - Combate físico en primera persona: **Espada** (arco frontal + retroceso), **Arco Largo** (flechas con gravedad y **2× daño crítico a la cabeza**), **Escudo** (`Clic der.` / `[Q]` bloquea 75% de daño), **Antorcha** (ilumina y prende fuego a zombies), **Barricadas**, **Tiendas** y **Catapultas**.
  - Caballo personal (`[M]` montar, `[T]` amarrar al poste, `[H]` silbar) y **Escolta de tropas** (`[G]`) que te siguen en 3D.

- **4 Arquetipos de Zombies 3D + Hordas + Evolución Reina Roja de la Plaga**:
  - **Caminante**: incansable en manadas entre ruinas y caminos.
  - **Corredor**: veloz y letal, especialmente de noche.
  - **Bruto Acorazado**: gigante no-muerto con armadura oxidada que embiste murallas y fortificaciones.
  - **Escupidor Plaga**: lanza proyectiles de ácido infeccioso a distancia.
  - **Evolución Reina Roja**: la plaga analiza tu estilo de combate (cuerpo a cuerpo, arco o fortificaciones) y muta rasgos adaptativos (*Escupidores Tóxicos*, *Corredores Nocturnos*, *Piel Endurecida*, *Rompemurallas*) junto con **Hordas** y **Lunas de Sangre**.
  - Los zombies atacan a todos: al jugador, a patrullas, a ciudadanos (que se infectan y se levantan) y a castillos.

- **Reinos Supervivientes Hostiles, Confianza y Alianzas (`[K]` y Mapa `[V]`)**:
  - **6 Reinos Supervivientes** resisten tras la devastación y son **prácticamente todos hostiles con casi todos** (incluyendo al jugador al inicio).
  - Sus patrullas y torres vigía te atacarán si entras en su territorio mientras sean hostiles (`< 0`).
  - **Gana su confianza** eliminando zombies cerca de sus fronteras, cumpliendo sus **Misiones de Confianza**, entregando tributos o comerciando.
  - Al alcanzar **`≥ +40` de confianza**, puedes **Unirte a ese Reino**: adoptas sus colores y estandarte, obtienes refugio seguro con regeneración de salud, reclutas tropas de escolta y puedes fortificar.
  - Al alcanzar **`≥ +15` de confianza**, puedes **Formar Alianzas** entre tu reino y otros reinos — e incluso mediar alianzas entre reinos enemigos para frenar las hordas.

## Controles Principales

| Tecla / Acción | Función |
|---|---|
| `WASD` + Ratón | Moverse y mirar (`Shift` correr / galopar, `Espacio` saltar) |
| `Clic Izq.` | Atacar (Espada / Arco / Antorcha) o usar objeto equipado |
| `Clic Der.` / `Q` | Cubrirse con el Escudo (reduce 75% el daño) |
| `1` – `6` / Rueda | Cambiar equipo de la barra rápida |
| `F` | Saquear cajas en ruinas, hablar con reinos o montar caballo |
| `K` | Abrir panel de Reinos, Confianza, Unirse y Alianzas |
| `E` | Inventario y fabricación de flechas, vendas, antídotos y defensas |
| `G` | Órdenes de tropas y reclutamiento de escolta |
| `R` | Comer ración rápida (`-4` comida → `+32` hambre, `+12` salud) |
| `M` / `T` / `H` | Montar / Amarrar / Silbar a tu caballo |
| `V` | Alternar entre **Primera Persona 3D** y **Mapa Completo 2D** |
| `N` / `P` | Cambiar fase del día / calidad Pixel-Art |

## Cómo Jugar

Abre directamente `index.html` en cualquier navegador moderno con soporte **WebGL2** (Chrome, Edge, Firefox). No requiere instalación ni compilación.
