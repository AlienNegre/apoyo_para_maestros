# 🐎 PROMPT MAESTRO — "GALOPE DEL SABER"
### Videojuego web multijugador estilo arcade de carreras de caballos de feria + Kahoot

> **INSTRUCCIÓN PARA EL AGENTE (Claude Design / generador):** Construye este proyecto **completo y funcional** siguiendo al pie de la letra esta especificación. Implementa frontend, backend, tiempo real, sistema QR, motor de carrera, sistema "gana y sale" y el banco de preguntas. Usa los archivos `config/jugadores.json` y `config/preguntas.json` que se entregan junto a este documento. No omitas ninguna sección.

---

## ⛔ REGLAS DE DISEÑO OBLIGATORIAS (leer primero)

1. **CERO EMOJIS en la página web.** La interfaz final **no debe contener ningún emoji** en ningún texto, botón, título, etiqueta, animación ni mensaje. (Los emojis que aparecen en este documento son solo guía interna; **no deben llegar al producto**.) En lugar de emojis usa **íconos vectoriales (SVG)** propios y discretos.
2. **NO debe parecer hecha por IA.** Evita por completo el look genérico de plantilla automática: nada de gradientes morados estándar, tipografías por defecto, tarjetas flotantes idénticas, "glassmorphism" cliché ni layouts simétricos sin intención. Busca un diseño **con personalidad propia, hecho a mano por un diseñador**: retícula intencional, jerarquía tipográfica cuidada, detalles únicos (texturas de feria, tipografía tipo cartel/lotería, marquesina de focos real), imperfecciones controladas y dirección de arte coherente. Que se sienta **artesanal, profesional y único**.
3. **Estética objetivo:** feria mexicana arcade + Kahoot + Mario Party, pero **elevada y bien dirigida**, no infantil ni "stock".
4. **Calidad de producción:** animaciones fluidas a 60fps, microinteracciones pulidas, sonido cuidado. Nivel "producto terminado", no prototipo.

---

## 0. RESUMEN EJECUTIVO

Crea un videojuego web **multijugador en tiempo real** inspirado en las máquinas arcade de carreras de caballos de feria, en **Kahoot** y en **Mario Party**. Los jugadores (que en este caso son **maestros/as de una escuela**) se conectan desde su teléfono móvil escaneando un código QR, responden preguntas de **La Nueva Escuela Mexicana (NEM) y cultura general**, y cada respuesta correcta hace avanzar a su caballo en una pista horizontal. Gana quien cruce primero la meta.

**Lo más importante del proyecto (núcleo emocional):** cada maestro/a tiene un **premio personalizado predeterminado**, que es el **grupo de la escuela al que será asignado/a** el próximo ciclo. Ese grupo se revela de forma dramática y festiva cuando el jugador gana / cruza la meta y en el podio final. El juego es, en el fondo, una forma divertida de revelar las asignaciones de grupo.

**Modo de juego:** 14 jugadores en total, en un sistema de **"GANA Y SALE"**: cada partida corona **un solo ganador (1° lugar)** que obtiene su grupo y se retira; el resto se rebaraja al azar y vuelve a jugar en una **partida nueva**, hasta que **los 14 hayan ganado su grupo**.
**REGLA DE ORO:** el grupo **solo se obtiene quedando en 1° lugar**. El 2° y 3° no reciben nada hasta ganar otra partida. Todos terminan con su grupo, pero ganándoselo. (Ver Sección 1-BIS.)

---

## 1. 🎁 SISTEMA DE PREMIOS PERSONALIZADOS (MÓDULO CENTRAL — MÁXIMA PRIORIDAD)

Este es el corazón del juego. **No es un añadido decorativo.**

### 1.1 Concepto
Cada jugador está vinculado a un **maestro/a real** y a un **premio fijo**: el **grado y grupo** (ej. "3° A") al que será asignado/a. El premio:
- Está **predeterminado** y ligado a la identidad del jugador (por nombre, no aleatorio).
- Se mantiene **oculto** durante toda la carrera (suspenso).
- Se **revela** con animación festiva en el momento en que el jugador **cruza la meta / gana**, y se muestra de nuevo en el **podio final** y en la **pantalla de estadísticas** de ese jugador.

### 1.2 Reveal (animación de revelación del premio)
Cuando un caballo cruza la meta:
1. La pantalla de carrera hace un "freeze" breve sobre el ganador (1° lugar).
2. **Redoble de tambores creciente** 🥁 + se oscurece el fondo, spotlight sobre el ganador (momento de tensión).
3. **Cuenta regresiva en grande 1 → 2 → 3** sobre la pantalla, sincronizada con el redoble (cada número con golpe de tambor y screen shake).
4. Al llegar al 3: ¡estallido! Aparece un sobre / cofre / tarjeta dorada que se abre con partículas, luces LED, confeti y papel picado.
5. Se muestra en grande:
   > **¡FELICIDADES, [NOMBRE]! 🎉**
   > Tu grupo asignado es:
   > **# [GRADO]° [GRUPO]**
6. **Fanfarria de mariachi** + porra del público.
7. El ganador queda registrado con su grupo y **sale del juego** (ya no vuelve a jugar). El dato se guarda para el mapa/galería final.

### 1.3 TABLA DE JUGADORES Y PREMIOS (datos reales)

> Estos datos deben vivir en un archivo de configuración editable: `config/jugadores.json` (ver Sección 9). El juego carga de ahí los nombres y premios. **NO hardcodear en la lógica.**

| # | Jugador (Maestro/a) | 🎁 Premio (Grupo asignado) | Estado |
|---|----------------------|----------------------------|--------|
| 1  | Luz             | 1° A | ✅ Confirmado |
| 2  | Lucero          | 1° B | ✅ Confirmado |
| 3  | Sara            | 2° A | ✅ Confirmado |
| 4  | Luis Alberto    | 2° B | ✅ Confirmado |
| 5  | Yasmín          | 3° A | ✅ Confirmado |
| 6  | Laura           | 3° B | ✅ Confirmado |
| 7  | Silvia          | 4° A | ✅ Confirmado |
| 8  | Javier          | 4° B | ✅ Confirmado |
| 9  | Yesenia Juárez  | 5° A | ✅ Confirmado |
| 10 | Lupita          | 5° B | ✅ Confirmado |
| 11 | Yunuel          | 6° A | ✅ Confirmado |
| 12 | Yesenia Briones | 6° B | ✅ Confirmado |
| 13 | ⚠️ **PENDIENTE** | ⚠️ **PENDIENTE** | 🟡 Por definir |
| 14 | ⚠️ **PENDIENTE** | ⚠️ **PENDIENTE** | 🟡 Por definir |

> **NOTA PARA LA IA / DESARROLLADOR:** Deja los registros 13 y 14 como placeholders claramente visibles en `config/jugadores.json` (ej. `"nombre": "PENDIENTE_13", "premio": "PENDIENTE"`). El sistema debe funcionar igual con los 12 ya confirmados y permitir editar/añadir los 2 faltantes sin tocar código.

### 1.4 Regla central del premio (LÉASE CON ATENCIÓN)
- **Solo el 1° lugar (ganador) de cada partida obtiene su grupo.** Al ganar, se le revela su grupo y **sale del juego** (ya no vuelve a jugar).
- El **2° y 3° lugar NO reciben su grupo.** Regresan a la bolsa de jugadores y **deben volver a jugar** en una partida nueva hasta que ganen.
- El juego **sigue generando partidas nuevas** con los jugadores que aún no han ganado, hasta que **los 14 hayan ganado su grupo**.
- Así, todos terminan con su premio, pero cada quien se lo gana ganando una carrera. **Nadie recibe su grupo sin haber quedado 1°.**

---

## 1-BIS. 🏁 SISTEMA DE PARTIDAS (ganar = obtener tu grupo y salir)

> Modelo: **"último en pie / gana y sale".** Cada partida corona **un solo ganador** que se lleva su grupo. Los demás se rebarajan al azar y vuelven a jugar. Se repite hasta vaciar la bolsa.

### Flujo del sistema (loop principal)
1. **Bolsa inicial:** los 14 jugadores (los que aún no ganan).
2. **Generar partida:** el sistema toma jugadores de la bolsa **al azar** (tamaño configurable: 4–5 por partida; las últimas pueden ser más chicas) y arma una carrera.
3. **Se corre la carrera** (preguntas → avance de caballos → meta).
4. **El 1° lugar gana:** se dispara el **reveal con redoble + cuenta regresiva 1→2→3** (Sección 1.2), se le asigna su grupo y **se retira de la bolsa**.
5. **El resto vuelve a la bolsa.**
6. **Se genera la siguiente partida** con la bolsa actualizada, **mezclando aleatoriamente** (los ya ganadores NO entran).
7. Repetir desde el paso 2 **hasta que todos hayan ganado** su grupo.
8. **Último jugador:** cuando quede 1 solo en la bolsa, recibe su grupo automáticamente con una **vuelta de la victoria** (mismo reveal de redoble + cuenta regresiva), para que también tenga su momento.

> ✅ Garantía: **todos juegan y todos terminan con su grupo**, pero el grupo **solo se gana quedando en 1° lugar**.

### Reglas para la lógica del servidor (Socket.io = fuente de verdad)
- El **servidor** mantiene la bolsa, arma las partidas aleatorias, valida respuestas, detecta al 1° lugar y actualiza el estado.
- **Aleatoriedad:** barajar la bolsa antes de cada partida (ej. Fisher–Yates). Nunca incluir a un jugador que ya ganó.
- El **anfitrión** controla cuándo arranca cada nueva partida (botón "Generar siguiente partida") y puede ajustar el tamaño de la partida.
- Estructura de datos sugerida:
```json
{
  "bolsa": [ /* ids de jugadores que aún NO han ganado */ ],
  "ganadores": [ { "jugadorId": 0, "grupo": "3° A", "ordenVictoria": 1 } ],
  "partidaActual": {
    "id": "P1",
    "jugadores": [ /* subconjunto aleatorio de la bolsa */ ],
    "estado": "esperando | corriendo | finalizada",
    "ganadorId": null
  },
  "tamanoPartida": 5
}
```

### 🎁 Cierre del evento — Mapa final de la escuela
Cuando la bolsa queda vacía (todos ganaron):
- Se muestra el **Mapa / Galería final**: los 14 maestros con su grupo asignado (1°A … 6°B).
- Se puede mostrar el **orden en que fueron ganando** (1°, 2°, 3°… ganador del evento) como ranking honorífico.
- Confeti general, papel picado, fanfarria de cierre.

---

## 2. PREGUNTAS

- **Temática:** Cultura general (preguntas 1–50) y La Nueva Escuela Mexicana / función docente (preguntas 51–100).
- ✅ **BANCO COMPLETO ENTREGADO:** Hay **100 preguntas reales** ya validadas en el archivo **`config/preguntas.json`** (se entrega junto a este prompt). Cada una tiene 4 opciones y 1 respuesta correcta. El sistema debe **cargarlas desde ese archivo** y, en cada partida, **seleccionar preguntas al azar sin repetir** dentro de la misma carrera.
- **Categorías:** `"CULTURA_GENERAL"` (q001–q050) y `"NEM"` (q051–q100). El host puede filtrar por categoría o mezclar ambas (configurable).
- **Formato de cada pregunta:**
  - 1 enunciado.
  - 4 opciones de respuesta.
  - 1 índice de respuesta correcta (`correcta`: 0–3).
  - categoría: `"NEM"` o `"CULTURA_GENERAL"`.
- **Estructura real del archivo (`preguntas.json`):**
```json
{
  "meta": { "titulo": "Banco de preguntas — Galope del Saber", "total": 100 },
  "preguntas": [
    {
      "id": "q001",
      "categoria": "CULTURA_GENERAL",
      "pregunta": "¿Cuál es la capital de México?",
      "opciones": ["Ciudad de México", "Guadalajara", "Monterrey", "Puebla"],
      "correcta": 0
    }
  ]
}
```
- ⚠️ **NOTA (revisar 1 pregunta):** La pregunta **q062** ("¿Qué eje promueve el cuidado ambiental?") venía confusa en el original. Se dejó con opciones `Tecnología / Deportes / Música / Vida saludable` y correcta = **"Vida saludable"**. Verifícala con tu criterio NEM por si quieres cambiar el eje.

---

## 3. MECÁNICA PRINCIPAL

La carrera se desarrolla en una **pista horizontal** donde se muestran los caballos de la ronda en curso (5 o 4 según la ronda). El juego avanza por **rondas de preguntas**.

En cada pregunta:
1. Aparece la pregunta para todos los jugadores de la ronda.
2. Se muestran las **4 opciones**.
3. Corre un **temporizador visible de 20 segundos**.
4. Cada jugador responde desde su dispositivo.

### Sistema de movimiento (avance del caballo)
| Situación | Avance |
|-----------|--------|
| Respuesta **incorrecta** | El caballo **no avanza** (0 casillas) |
| Respuesta **correcta** | **+1 casilla** |
| Respuesta correcta en **menos de 10 s** | **+2 casillas** |
| Respuesta correcta **siendo el más rápido de todos** | **Bonus adicional** (+1 extra) |

> El servidor (Socket.io) es la **única fuente de verdad**: valida la respuesta, mide el tiempo desde que se mostró la pregunta y calcula el avance. El cliente solo envía `{ jugadorId, opcionElegida, timestamp }`.

### Fin de la ronda / partida
- Una ronda termina cuando un caballo de esa ronda **cruza la meta** (o se acaban las preguntas; configurable).
- Al cruzar la meta → se dispara el **reveal del premio** (Sección 1.2).

---

## 4. ANIMACIONES Y FEEDBACK

**Cuando un caballo avanza:**
- Animación de galope fluida (sprite-sheet o CSS keyframes).
- Pequeña **estela de polvo** detrás del caballo (partículas).
- **Sonido de galope**.

**Cuando un jugador responde correctamente:**
- **Partículas de celebración**.
- Texto flotante **"+1"** o **"+2"** (o "+BONUS") encima del caballo.

**Estética general:** luces LED parpadeantes tipo marquesina de feria, colores muy llamativos, confeti en momentos clave, transiciones modernas.

---

## 4-BIS. 🎬 ANIMACIONES CINEMATOGRÁFICAS PRO (estilo feria mexicana)

> Meta: que se sienta de **nivel profesional, 60fps**, con "alma" de feria mexicana (charrería, papel picado, luces de verbena, fanfarria). Cada momento clave tiene su golpe cinematográfico. Usa `requestAnimationFrame`, curvas de easing (`cubic-bezier`), GSAP o equivalente, y un sistema de partículas (Canvas/WebGL o `tsParticles`).

### 4B.1 Principios de calidad (motion design profesional)
- **60 fps reales.** Anima por transform/opacity (GPU), nunca por propiedades que reflowen. Usa `requestAnimationFrame` + GSAP (o Web Animations API).
- **Easing intencional, nunca lineal.** Curvas tipo: entrada `cubic-bezier(0.16,1,0.3,1)` (expo-out), impacto `cubic-bezier(0.34,1.56,0.64,1)` (overshoot/back-out), salidas `cubic-bezier(0.7,0,0.84,0)`. Cada elemento entra y sale con su curva, no todo igual.
- **Timing escalonado (stagger):** los elementos no aparecen juntos; entran con desfase de 40–80ms para dar ritmo.
- **Anticipación y continuidad:** todo movimiento tiene leve anticipación (retrocede antes de arrancar) y *follow-through* (rebote al frenar). Squash & stretch en el galope.
- **Motion blur sutil** en el galope y en zooms rápidos; **profundidad de campo** simulada (fondo ligeramente desenfocado en momentos de reveal).
- **Parallax por capas:** cielo / carpa / gradas / pista / primer plano, cada capa a distinta velocidad.
- **Cámara virtual:** paneos, push-in (zoom) y slow-motion mediante escala+translate del contenedor; nunca estático en los momentos clave.
- **Color grading por momento:** carrera = saturado y cálido; tensión del reveal = se baja saturación y se oscurecen los bordes (viñeta) para enfocar al ganador; explosión de premio = sobreexposición breve (flash blanco) y vuelta a color vívido.
- **Letterboxing cinematográfico** (barras negras que entran animadas) en intro, photo finish y reveal.

### 4B.2 Momentos cinematográficos (con timing sugerido)
1. **Intro de carrera — "Salida" (~2.5s):** título de la partida entra con stagger; cuenta 3·2·1 con punch-scale y screen shake corto; reja de salida se abre, polvareda; campana de charrería. Corte a cámara de pista.
2. **Avance del caballo:** galope con squash & stretch + estela de polvo; al acierto rápido (+2) la cámara hace un micro push-in; bonus = aura dorada, chispas y trail luminoso.
3. **Photo Finish (meta) — momento estrella (~3s):** al acercarse a la meta entra **slow-motion (0.25x)**, push-in dramático al pecho del caballo, **flash de cámara** y **frame congelado** (blanco y negro 1 frame + grano) estilo foto de meta; vuelve a color con screen shake + estallido de confeti y papel picado.
4. **Reveal del Premio (grupo) — clímax (~5s):**
   - Entran barras de letterbox, baja música y saturación, **viñeta** que cierra el foco sobre el ganador con spotlight.
   - **Redoble de tambores creciente** + **cuenta regresiva 1 → 2 → 3** en tipografía enorme; cada número hace punch-scale + golpe de tambor + screen shake + destello.
   - Al "3": **flash blanco** de sobreexposición; un cofre/placa dorada se abre con rayos de luz radiales y partículas.
   - El grupo (ej. **"3° A"**) aterriza con efecto de estampado (scale 1.3→1 con back-out) + brillo metálico que recorre el texto; **fanfarria de mariachi** y porra del público.
   - Lluvia de papel picado y luces de verbena parpadeando; las barras de letterbox se retiran al final.
5. **No-ganadores ("Vuelves a jugar"):** transición elegante y digna (sin tono de derrota): tarjeta que se desliza con su nombre y "Sigues en carrera", micro-animación de ánimo. Regresan a la bolsa.
6. **Cierre — Mapa de la escuela (~6s):** los 14 nombres con su grupo aparecen en cascada (stagger 60ms) sobre un plano tipo "tablero de feria"; el ganador del evento recibe un realce final; fuegos artificiales y fanfarria de cierre.

### 4B.3 Dirección de arte — feria mexicana (elevada, no genérica)
- **Papel picado** real (siluetas SVG con calado fino) en cenefas y como confeti; ondea con física suave.
- **Marquesina de focos** (bombillas reales con halo y parpadeo desfasado) bordeando pantallas y la pista, no un simple borde de color.
- **Paleta dirigida** (no la default de IA): base nocturna profunda (azul tinta / morado quemado) para que **resalten** los acentos cálidos — rosa mexicano, ámbar/dorado, turquesa y verde feria. Dorado reservado para premios.
- **Tipografía con carácter:** display tipo cartel/lotería o western de feria para títulos; una sans sólida y legible para datos. Nada de fuentes por defecto.
- **Texturas:** papel, madera pintada, metal de feria, luz de neón — sutiles, para quitar el plano "digital perfecto" que delata a la IA.
- **Audio:** redoble de tambor (reveal), fanfarria/mariachi corto (victoria), campana de salida, galope, porra del público. (Opcional) locutor de feria.
- **Íconos:** set propio en SVG (caballo, herradura, estrella, listón). **Sin emojis.**

### 4B.4 Rendimiento
- Pre-cargar sprites/sonidos; sprite atlases; limitar nº de partículas en móvil; `will-change`/transform-GPU; **modo reducido** automático en dispositivos lentos (menos partículas, sin motion blur) sin romper la jugabilidad ni el ritmo.

---

## 5. FLUJO DE PANTALLAS

```
[Pantalla Principal] 
   → Logo del juego "GALOPE DEL SABER"
   → Botón "Unirse a Partida" / "Crear Partida (Anfitrión)"

[Pantalla Anfitrión / Host]
   → Muestra los códigos QR de los jugadores en la MISMA pantalla
   → Código de acceso de la sala
   → Lista de jugadores conectados (nombre + caballo elegido)
   → Bolsa de jugadores que aún NO ganan / lista de ganadores con su grupo
   → Botón "Iniciar Carrera" y "Generar siguiente partida"

[Pantalla Jugador (móvil)]
   → Escribir nombre
   → Seleccionar un caballo disponible (no repetible)
   → Sala de espera ("Esperando al anfitrión…")
   → Durante la carrera: pregunta + 4 opciones + temporizador
   → Indicador de su posición en la carrera
   → Si gana: pantalla de su grupo. Si no: "¡Vuelves a jugar!"

[Pantalla de Carrera (pantalla grande / proyector)]
   → Vista completa de los caballos de la partida actual
   → Pista horizontal con meta visible
   → Ranking en tiempo real
   → Pregunta + temporizador de 20 s
   → Animaciones de avance

[Reveal del Premio]  ← (Sección 1.2)
   → Al llegar a la meta el 1° lugar: redoble de tambores 🥁 + cuenta regresiva 1→2→3 + revelación animada del grupo
   → El ganador sale del juego; los demás vuelven a la bolsa

[Siguiente Partida]  ← (Sección 1-BIS)
   → El host genera una nueva carrera con los jugadores restantes MEZCLADOS AL AZAR
   → Los ganadores ya NO participan
   → Se repite hasta que todos ganen su grupo

[Cierre / Mapa Final de la Escuela]
   → Los 14 maestros con su grupo asignado (1°A … 6°B)
   → Orden en que fueron ganando (ranking honorífico)
   → Estadísticas individuales (aciertos, fallos, racha, velocidad, tiempo promedio)
   → Confeti general + fanfarria de cierre
```

---

## 6. SISTEMA QR + MULTIJUGADOR

- Al crear la partida, el sistema genera una **sala** con un **código de acceso** corto (ej. 6 caracteres) y una **URL de unión** (`https://[dominio]/join/[codigoSala]`).
- Se genera **un QR por jugador** (o un QR maestro de la sala) usando una librería como `qrcode`. Todos los QR se muestran en la **pantalla del anfitrión al mismo tiempo**.
- El jugador escanea → abre la web en su móvil → escribe nombre → elige caballo → entra a la sala.
- Comunicación en **tiempo real con Socket.io** (eventos abajo).

### Eventos Socket.io (contrato)
| Evento | Emisor | Payload | Descripción |
|--------|--------|---------|-------------|
| `crearSala` | Host | `{}` | Crea sala, devuelve `codigoSala` + QR |
| `unirseSala` | Jugador | `{ codigoSala, nombre, caballoId }` | Une al jugador |
| `jugadorUnido` | Server→Host | `{ jugador }` | Actualiza lista de conectados |
| `iniciarCarrera` | Host | `{ rondaId }` | Arranca la ronda |
| `nuevaPregunta` | Server→Todos | `{ pregunta, opciones, tiempo:20 }` | Lanza pregunta |
| `responder` | Jugador | `{ jugadorId, opcion, t }` | Envía respuesta |
| `actualizarPista` | Server→Todos | `{ posiciones[] }` | Mueve los caballos |
| `meta` | Server→Todos | `{ ganadorId, premio }` | Dispara reveal del premio |
| `finPartida` | Server→Todos | `{ podio[], stats[] }` | Pantalla final |

---

## 7. ESTILO VISUAL (UI/UX)

Inspiración: máquinas arcade de feria, carreras de caballos mecánicas, **Kahoot**, **Mario Party** — pero **elevado y con dirección de arte propia** (ver Reglas de Diseño Obligatorias arriba). **Sin emojis. Que no parezca hecho por IA.**

- **Paleta dirigida:** base nocturna profunda (azul tinta / morado quemado) con acentos cálidos que resaltan — rosa mexicano, ámbar/dorado, turquesa, verde feria. Evita el gradiente morado genérico de plantilla.
- **Tipografía con carácter:** display tipo cartel/lotería de feria para títulos + una sans sólida para datos. Nada de fuentes por defecto del sistema.
- **Botones de respuesta estilo Kahoot** (4 formas distintas: triángulo, rombo, círculo, cuadrado) pero con tratamiento propio: textura, sombra trabajada, microinteracción al pulsar.
- **Efectos:** marquesina de focos reales (bombillas con halo), papel picado, brillos metálicos en lo dorado, confeti físico. Sin “glassmorphism” cliché.
- **Íconos:** set propio en **SVG** (caballo, herradura, estrella, listón). **Nunca emojis.**
- **Responsive:** pantalla de jugador optimizada para móvil; carrera y host para pantalla grande/proyector.
- **Accesibilidad:** texto grande, alto contraste, feedback claro de acierto/error.

---

## 8. ARQUITECTURA Y TECNOLOGÍAS

**Frontend:** HTML + CSS + JavaScript (vanilla o ligero framework). Canvas o DOM+CSS para la pista y animaciones.
**Backend:** Node.js + Express.
**Tiempo real:** Socket.io.
**Base de datos:** Firebase (Firestore/Realtime DB) **o** MySQL — para guardar partidas, jugadores, resultados y estadísticas. (Recomendado: Firebase para arranque rápido; los datos de jugadores/premios/preguntas viven en JSON de config, no en BD, para edición fácil.)
**QR:** librería `qrcode`.

---

## 9. ESTRUCTURA DE CARPETAS

```
galope-del-saber/
├── server/
│   ├── server.js              # Express + Socket.io
│   ├── game/
│   │   ├── sala.js            # Lógica de salas
│   │   ├── carrera.js         # Motor de carrera (avances, meta)
│   │   ├── preguntas.js       # Carga/validación de preguntas
│   │   └── premios.js         # Vincula jugador → grupo y dispara reveal
│   └── config/
│       ├── jugadores.json     # ⚠️ 12 confirmados + 2 PENDIENTES (editable)
│       └── preguntas.json     # ⚠️ Banco NEM/cultura general (placeholder por ahora)
├── public/
│   ├── index.html            # Pantalla principal
│   ├── host.html             # Pantalla anfitrión (QRs + lista + iniciar)
│   ├── player.html           # Pantalla jugador (móvil)
│   ├── race.html             # Pantalla de carrera (proyector)
│   ├── css/
│   │   └── styles.css        # Estilo feria/Kahoot/LED
│   ├── js/
│   │   ├── host.js
│   │   ├── player.js
│   │   ├── race.js
│   │   └── animations.js     # Galope, polvo, partículas, reveal premio
│   └── assets/
│       ├── horses/           # Sprites de caballos
│       ├── sounds/           # Galope, fanfarria, confeti
│       └── img/              # Logo, fondos, focos LED
├── package.json
└── README.md
```

### Ejemplo `config/jugadores.json`
```json
[
  { "id": 1,  "nombre": "Luz",             "caballoId": null, "premio": "1° A" },
  { "id": 2,  "nombre": "Lucero",          "caballoId": null, "premio": "1° B" },
  { "id": 3,  "nombre": "Sara",            "caballoId": null, "premio": "2° A" },
  { "id": 4,  "nombre": "Luis Alberto",    "caballoId": null, "premio": "2° B" },
  { "id": 5,  "nombre": "Yasmín",          "caballoId": null, "premio": "3° A" },
  { "id": 6,  "nombre": "Laura",           "caballoId": null, "premio": "3° B" },
  { "id": 7,  "nombre": "Silvia",          "caballoId": null, "premio": "4° A" },
  { "id": 8,  "nombre": "Javier",          "caballoId": null, "premio": "4° B" },
  { "id": 9,  "nombre": "Yesenia Juárez",  "caballoId": null, "premio": "5° A" },
  { "id": 10, "nombre": "Lupita",          "caballoId": null, "premio": "5° B" },
  { "id": 11, "nombre": "Yunuel",          "caballoId": null, "premio": "6° A" },
  { "id": 12, "nombre": "Yesenia Briones", "caballoId": null, "premio": "6° B" },
  { "id": 13, "nombre": "PENDIENTE_13",    "caballoId": null, "premio": "PENDIENTE" },
  { "id": 14, "nombre": "PENDIENTE_14",    "caballoId": null, "premio": "PENDIENTE" }
]
```

---

## 10. ENTREGABLES QUE DEBE GENERAR LA IA

1. **Arquitectura completa** (cliente + servidor + tiempo real).
2. **Esquema de base de datos** (colecciones/tablas: salas, jugadores, resultados, estadísticas).
3. **Flujo de pantallas** implementado (principal, host, jugador, carrera, reveal, podio).
4. **Código inicial funcional** (server.js con Express+Socket.io, las 4 vistas HTML, CSS festivo, JS de cada pantalla).
5. **Diseño UI/UX** estilo feria/Kahoot/Mario Party con luces LED.
6. **Estructura de carpetas** como la de la Sección 9.
7. **Sistema QR** (un QR por jugador en la pantalla del host).
8. **Sistema multijugador en tiempo real** completo (eventos de la Sección 6).
9. **Sistema de premios personalizados** (Sección 1) totalmente funcional, leyendo de `jugadores.json`.
10. **Sistema de preguntas** funcional cargando el banco real de 100 preguntas (`preguntas.json`), con selección aleatoria sin repetir.
11. **Sistema de PARTIDAS "gana y sale"** (Sección 1-BIS): cada partida corona un solo ganador que obtiene su grupo y se retira; el resto se rebaraja al azar y vuelve a jugar hasta que todos ganen.
12. **Animaciones cinematográficas Pro MX** (Sección 4-BIS): photo finish en cámara lenta, reveal con **redoble de tambores + cuenta regresiva 1→2→3**, letterboxing, papel picado, luces de feria y fanfarria.

---

## 11. ⚠️ CAMBIOS PENDIENTES (recordatorio para próximas iteraciones)

- [ ] **Jugadores 13 y 14:** falta nombre + grupo/premio. Placeholders ya listos en `jugadores.json`.
- [x] ~~Banco de preguntas~~ → ✅ **LISTO:** 100 preguntas reales en `preguntas.json` (50 cultura general + 50 NEM).
- [ ] (Revisar) Pregunta **q062** sobre el eje ambiental (ver Sección 2).
- [ ] (Opcional) Confirmar si los QR son uno por jugador o un QR maestro de sala.
- [ ] (Opcional) Definir el **tamaño de cada partida** (4 o 5 jugadores) y cuántas preguntas por carrera.

---

*Fin del prompt maestro — VERSIÓN FINAL. Incluye: sistema "gana y sale", 100 preguntas reales (cultura general + NEM), premios personalizados por maestro (grupo asignado), animación cinematográfica profesional, y reglas obligatorias de diseño (sin emojis, sin look de IA). Listo para copiar y pegar en Claude Design junto con `jugadores.json` y `preguntas.json`. Solo quedan pendientes los jugadores 13 y 14.*
