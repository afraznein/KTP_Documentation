<!-- ktp-translation
locale: es
source: KTP Ruleset.md
source-sha256: 6c6c6f51edeeb5030cfcd2139a621d545da6416ee796976b1f24954264d1d555

Records which revision of the English ruleset this translation was made from.
ktpleague.gg re-checks it on every render and warns readers when it no longer
matches. Whenever KTP Ruleset.md changes, update this translation and refresh
the hash - the workflow in .github/workflows/ opens a tracking issue for it.
-->
# Reglas Oficiales de la Liga KTP

**Reglamento Competitivo de Day of Defeat 1.3**

[![Version](https://img.shields.io/badge/Version-Season_10_2026-blue)](#)
[![Game](https://img.shields.io/badge/Game-Day%20of%20Defeat%201.3-green)](#)

> **Nota:** Estas reglas rigen la liga competitiva KTP para el mod Half-Life: Day of Defeat. Pueden actualizarse según sea necesario (ver Regla 1.1). Se espera que todos los equipos y jugadores conozcan y cumplan estas reglas. No hacerlo puede derivar en sanciones, incluidas suspensiones y forfeits.

---

## Tabla de Contenidos

- [1. Reglas Generales, Juegos y Servidores](#1-reglas-generales-juegos-y-servidores)
- [2. Equipos, Regiones, HOME/AWAY y Reglas de Ringers](#2-equipos-regiones-homeaway-y-reglas-de-ringers)
- [3. Trampas, Sanciones y Disputas](#3-trampas-sanciones-y-disputas)
- [4. Reglas para Jugadores](#4-reglas-para-jugadores)
- [5. Reglas para Capitanes](#5-reglas-para-capitanes)

---

## 1. Reglas Generales, Juegos y Servidores

> **Resumen de la Sección:** Esta sección cubre la administración de la liga, las definiciones de términos, los requisitos de los servidores y los procedimientos generales de los partidos.

### 1.1 Modificaciones de las Reglas

KTP se reserva el derecho de modificar o actualizar cualquier regla de la liga en cualquier momento y según sea necesario. Esto incluye cambios motivados por actualizaciones del juego, nuevos lanzamientos u otros factores que se consideren necesarios para la liga. Todo cambio de regla se publicará aquí Y se anunciará públicamente (por Discord, el sitio web, etc.). Los equipos son responsables de revisar las reglas con regularidad (especialmente antes de los partidos) para asegurarse de seguir en cumplimiento. Se harán los mejores esfuerzos de buena fe para que nadie se pierda un cambio de regla.

### 1.2 Sanciones por Violaciones de las Reglas

Ante una infracción de las reglas aquí listadas o de las reglas listadas en las Reglas de la Comunidad KTP, la liga puede aplicar sanciones. Según la gravedad, puede ocurrir cualquier combinación de lo siguiente:

- Un jugador (o varios jugadores) puede ser suspendido
- Un solo juego puede perderse por forfeit
- Un partido completo puede declararse como derrota por forfeit para el equipo infractor

### 1.3 Definiciones: Juegos vs Partidos

| Término | Definición |
|------|------------|
| **Juego** | Un solo enfrentamiento entre dos equipos en un mapa, compuesto por dos mitades (los equipos cambian de bando en el entretiempo) |
| **Partido** | Puede constar de varios juegos entre los mismos equipos (p. ej., un mejor de tres puede incluir hasta tres juegos separados en mapas posiblemente distintos) |

> **Importante:** Las suspensiones normalmente se otorgan en términos de una cantidad de **juegos** (o de un período de tiempo), en lugar de partidos completos. Esta distinción es fundamental para entender la duración de las sanciones.

### 1.4 Requisitos para un Juego Válido

Para que cualquier juego oficial sea válido, deben cumplirse las siguientes condiciones:

- [ ] Se debe jugar el mapa correcto (según lo programado)
- [ ] Se debe usar la config de liga KTP correcta para ese mapa
- [ ] El juego debe realizarse en un servidor aprobado por KTP

### 1.5 Servidores Aprobados por KTP

Todos los partidos deben jugarse en un servidor que haya sido aprobado por los administradores de KTP. Para calificar como aprobado, un servidor debe cumplir los siguientes requisitos:

| Requisito | Descripción |
|-------------|-------------|
| **Servidor dedicado** | Debe ser un servidor dedicado (no listen) |
| **Registro habilitado** | El registro (logging) del servidor debe estar configurado para grabar |
| **Requisito de HLTV** | Debe haber un proxy espectador HLTV corriendo con un retraso mínimo de 120 segundos para evitar el ghosting |
| **Configuración** | El servidor y HLTV deben estar configurados con los ajustes oficiales de KTP |
| **Aprobación final** | Se requiere la aprobación de un administrador antes de que el servidor pueda usarse para partidos de KTP |

### 1.6 Acceso de los Administradores a los Servidores

Los dueños de servidores que deseen alojar partidos de la liga deben otorgar a los administradores de KTP acceso completo al servidor:

- Cualquier contraseña de HLTV
- La contraseña de rcon (consola remota) del servidor
- Acceso al panel de control del servidor
- Acceso FTP a los archivos/logs del servidor

### 1.7 Procedimiento ante Caída del Servidor

#### Caída dentro de los primeros 5 minutos de una mitad:
La mitad debe reiniciarse por completo desde el principio (marcador 0-0)

#### Caída después de los primeros 5 minutos de una mitad:
- La mitad se reiniciará con el marcador y el tiempo restante fijados en los valores que tenían al momento de la caída
- Redondear el tiempo hacia arriba al minuto completo más cercano
- El marcador deberá restaurarse manualmente mediante comandos del servidor
- **No se permiten sustituciones de jugadores** durante este reinicio a mitad del juego

> **Notificación obligatoria:** Los equipos deben informar de inmediato a un administrador de la liga cuando ocurra una caída/reinicio.

> **Nota:** Estos mismos procedimientos de caída aplican durante los períodos de tiempo extra. El umbral de 5 minutos aplica a cada mitad de tiempo extra de forma independiente.

### 1.8 Pausas Técnicas (Período de Prueba)

Cada equipo recibe 5 minutos de tiempo de pausa técnica por juego (tiempo reglamentario) para atender problemas técnicos legítimos. El tiempo de pausa reglamentario no utilizado NO se traslada al tiempo extra. El tiempo extra en su conjunto otorga a cada equipo 5 minutos nuevos de tiempo de pausa, una sola vez, que se trasladan de una ronda de tiempo extra a la siguiente; no se renuevan en cada ronda. En series al mejor de tres, cada equipo recibe 5 minutos por cada juego individual.

#### 1.8.a Mecánica de las Pausas

El plugin de partido activa automáticamente una pausa 30 segundos después de la desconexión de cualquier jugador, a menos que el equipo afectado la cancele escribiendo `.nodc` (o `.stopdc`) en el chat durante la cuenta regresiva. Los equipos también pueden iniciar pausas manuales usando comandos `.tech`. Mediante el uso del plugin, todas las pausas requieren la confirmación del equipo contrario para reanudar, seguida de una cuenta regresiva automática antes de que el juego se reanude. A los equipos no se les descuenta tiempo de pausa mientras esperan que el equipo contrario confirme la reanudación.

#### 1.8.b Problemas Técnicos Válidos

Las pausas técnicas están autorizadas únicamente para desconexiones, caídas del juego, fallas de hardware y problemas técnicos genuinos similares. Las pausas para discusiones tácticas, para esperar a jugadores atrasados o para demorar deliberadamente están prohibidas.

#### 1.8.c Requisito de Buena Fe

Ambos equipos deben actuar de buena fe al usar el sistema de pausas. Los equipos deben confirmar las reanudaciones con prontitud una vez resuelto su problema. El abuso del sistema de pausas —incluidas las pausas tácticas, demorar deliberadamente la confirmación de la reanudación o alegar problemas técnicos falsos— derivará en advertencias, suspensión del jugador o la pérdida del partido por forfeit.

#### 1.8.d Estado de Prueba

Este sistema de pausas está bajo evaluación de **PRUEBA** y puede ser modificado o incluso eliminado por completo según el uso de la comunidad, los comentarios recibidos o a discreción de los administradores. Esto podría ocurrir en cualquier momento de esta temporada.

> **Ver también:** Regla 1.7 para los procedimientos ante caída del servidor.

### 1.9 Exploits de Mapa y Posiciones Ilegales

El uso de áreas restringidas o no previstas de un mapa está estrictamente prohibido:

- Pararse sobre repisas o bordes invisibles diminutos que no están pensados para sostener jugadores
- "Pixel-walking y colgarse" (p. ej., posarse en la escalera de dod_harrington mediante un exploit)
- Ingresar a cualquier área que solo sea alcanzable usando un pixel walk

Las violaciones pueden derivar en la suspensión del jugador y/o en la pérdida por forfeit del juego o del partido.

### 1.10 Juegos Empatados y Tiempo Extra

En caso de un juego empatado, se debe jugar tiempo extra de inmediato para determinar un ganador.

**Formato del tiempo extra:**
- Dos mitades adicionales de **10 minutos cada una** (los equipos cambian de bando para la segunda mitad del tiempo extra)
- Si el empate persiste, se continúan jugando mitades adicionales de tiempo extra de 10 minutos hasta que se defina un ganador

> **Sanción:** No completar las rondas de tiempo extra requeridas se trata como un forfeit del equipo que lo haya causado, y se puntúa según el §1.13.b. Cuando **ambos** equipos son responsables, el partido se **anula** según el §1.13.c y ninguno de los dos recibe puntos — no se registra como una derrota para ambos.

> **Nota:** En partidos al mejor de tres, el tiempo extra aplica a cada mapa individual si ese mapa termina empatado. Cada mapa debe producir un ganador.

### 1.11 Espectadores

No se permiten espectadores no autorizados en el servidor de juego durante partidos oficiales. Los únicos espectadores permitidos son:

- Administradores de KTP
- Transmisores oficiales (p. ej., un proxy HLTV con el retraso requerido, o casters autorizados por la liga)

### 1.12 Admisión de Equipos y Elegibilidad para Participar

KTP se reserva la discreción única y absoluta de aprobar o denegar la entrada de cualquier equipo. Se puede denegar la entrada a un equipo o removerlo por:

| Motivo | Descripción |
|--------|-------------|
| **Conducta Disruptiva** | Comportamiento destinado a provocar conflictos, interferir con el juego o violar las políticas de la liga |
| **Falta de Fiabilidad Operativa** | Patrones de forfeits, partidos no presentados, rotación excesiva del roster o comportamiento que interrumpa la programación de la liga |

### 1.13 BYEs y Puntuación de Forfeits

Un **BYE** es una semana de temporada regular en la que un equipo no tiene partido porque su división
tiene una cantidad impar de equipos. Un **forfeit** es un partido otorgado sin que se juegue.

#### 1.13.a Puntuación de un BYE

Un BYE vale el **promedio de los puntajes que los demás equipos de la división registraron esa semana**, en el
mapa de esa semana. Cada partido jugado en la división esa semana aporta dos puntajes —uno por equipo— y
al equipo con BYE se le acredita su media **únicamente como puntos a favor**. No se le acredita nada en contra:
un BYE no tiene rival, así que no hay marcador que conceder.

Solo un partido **jugado** aporta puntuaciones a ese promedio. Un partido perdido por forfeit o anulado no
tiene marcador, por lo que no aporta nada: recibe el promedio en lugar de suministrarlo. Además, un equipo
nunca forma parte de su propio promedio. Si en una semana hay un segundo BYE o un forfeit, el promedio se
calcula a partir de los partidos que esa división haya jugado realmente.

El promedio se toma **por semana**, porque cada semana se juega en un mapa y los mapas no puntúan
igual. Nunca se toma a lo largo de toda la temporada.

El promedio es **una fracción y se mantiene como tal**. La tabla de posiciones lo calcula con hasta cuatro decimales
y lo muestra recortado (un número entero no muestra decimales). Nunca se redondea a un número entero antes de
aplicar los desempates, ya que redondear ocho puntuaciones a puntos enteros podría reordenar una división.

*Ejemplo práctico.* Silver tiene nueve equipos, así que uno no juega cada semana. En la semana 4, en dod_harrington,
los otros ocho juegan cuatro partidos que terminan 429-243, 312-300, 500-180 y 260-411. Los ocho puntajes
promedian 329.375, así que al equipo con BYE se le acreditan 329.375 puntos a favor y 0 puntos en contra.

Por lo tanto, un BYE mueve la diferencia de puntos de un equipo en la totalidad de ese promedio, lo que puede
mover a un equipo en el desempate por diferencia (§1.14). Un BYE **no es un resultado** — no suma victoria ni
derrota, y no hace que los récords sean comparables entre equipos que han jugado una cantidad distinta de
partidos.

#### 1.13.b Puntuación de un forfeit

Un partido perdido por forfeit se puntúa de la misma manera —el promedio de los puntajes que los demás equipos de la
división registraron esa semana— y se acredita **únicamente al equipo que no dio forfeit**. El equipo que dio forfeit
no recibe puntos por ese partido, ni a favor ni en contra.

Al equipo que no dio forfeit se le acredita ese promedio **únicamente como puntos a favor**, exactamente
igual que a un BYE según el §1.13.a. No se le acredita nada en contra.

Un equipo que se presentó a un partido que su rival no jugó está en la misma posición que un equipo con
BYE: no tuvo rival, sin culpa propia. El equipo que causó eso no merece el
mismo trato, y la derrota en su récord no es la totalidad de la consecuencia.

Un partido perdido por forfeit no aporta nada al promedio a partir del cual se puntúa. No tiene marcador.

Cuando ambos equipos dan forfeit, el partido se **anula** en su lugar (§1.13.c) — ninguno de los dos equipos recibe puntos.

#### 1.13.c Cuándo queda firme cada uno

- Un **BYE** queda firme apenas ningún otro partido que esa división jugó esa semana siga a la espera de un
  resultado — es decir, una vez que todos ellos hayan sido **registrados, perdidos por forfeit o anulados**. No
  espera al resto de la temporada. Hasta entonces es provisional y se mueve con cada resultado.
  **Un forfeit en esa semana no mantiene abierto el BYE.** Un partido perdido por forfeit tiene un desenlace desde
  el momento en que se declara; lo que espera hasta el final de la temporada regular es *el crédito del propio
  forfeit* (§1.13.b), no que la semana esté completa. Un partido anulado ni mantiene abierta la semana ni aporta
  al promedio.
- Un **forfeit** se puntúa **solo al final de la temporada regular**, una vez que quede establecido que no
  se jugará ningún partido de reposición. Hasta entonces al equipo que no dio forfeit no se le acredita nada, de modo que un encuentro
  que finalmente sí se juega nunca llevó un crédito.

Un partido **anulado** por decisión de un administrador no puntúa nada para ninguno de los dos equipos, no aporta a ningún
promedio, y no mantiene abierto un BYE ni la temporada.

### 1.14 Tabla de Posiciones y Desempates

La tabla de posiciones cuenta **únicamente los partidos de temporada regular**. Los partidos de playoffs nunca afectan la tabla de la liga. Un
partido anulado por decisión de un administrador no cuenta para ninguno de los dos equipos — ni como victoria, ni como derrota, ni en ningún total.

Los equipos se ordenan por:

1. **Récord** — más victorias. Las derrotas se muestran solo a título informativo y nunca ordenan la tabla: un
   BYE no es un resultado (§1.13.a), así que dentro de una división las victorias y las derrotas de cada equipo
   suman el mismo total, y un paso adicional sobre las derrotas nunca podría separar a equipos que las victorias
   no hubieran separado.
2. **Enfrentamiento directo** — los resultados entre los equipos que están igualados en récord (ver abajo).
3. **Diferencia de puntos** — puntos de ronda a favor menos puntos de ronda en contra a lo largo de toda la
   temporada regular.

#### 1.14.a Cómo se aplica el enfrentamiento directo

- El **grupo empatado** es todo equipo de la división que queda igualado tras el paso 1 del §1.14 — la misma
  cantidad de victorias. El enfrentamiento directo se aplica a todo el grupo a la vez — **no** es una serie de
  comparaciones de a pares. Comparar pares no
  es transitivo: con tres o más equipos produce una respuesta distinta según qué par se
  compare primero, y puede no producir respuesta alguna.
- El grupo se ordena según una **mini-tabla** de los partidos que esos equipos jugaron entre sí,
  contando los mismos partidos que cuenta la tabla de posiciones (temporada regular, jugados o perdidos por forfeit). El
  enfrentamiento directo lee **únicamente la victoria y la derrota, nunca el marcador**. Por eso un forfeit es un
  resultado de enfrentamiento directo como cualquier otro: tiene un ganador desde el momento en que se declara,
  aunque no cargue ningún puntaje hasta el final de la temporada regular (§1.13.c).
- La mini-tabla se ordena **solo por récord** — más victorias en la mini-tabla, luego menos derrotas en la mini-tabla.
  **La diferencia de puntos de la mini-tabla deliberadamente no se usa**, en ningún paso. Ver §1.14.c.
- El enfrentamiento directo aplica **solo cuando cada equipo del grupo ha jugado contra al menos uno de los otros**.
  Si algún equipo empatado no ha jugado contra ninguno de ellos, el enfrentamiento directo se omite para todo el grupo y el empate
  se resuelve por diferencia de puntos. Un enfrentamiento directo no jugado nunca se trata como un récord de 0-0.
- Los equipos que sigan igualados después de la mini-tabla pasan a la diferencia de puntos. La mini-tabla se
  aplica una sola vez; la regla no recurre a un empate más pequeño dentro del grupo.

#### 1.14.b Ejemplo práctico

Dos equipos terminan 5-2. Uno está en +500 de diferencia, el otro en +100. El equipo de +100 ganó el partido
entre ambos, así que termina por delante — el enfrentamiento directo se aplica antes que la diferencia. Las columnas
visibles no pueden mostrar esto por sí solas, y por eso la página de posiciones marca una fila así y nombra
el resultado que la ubicó.

#### 1.14.b.i Equipos que siguen igualados después de los tres pasos

> **Nota de ubicación.** Esta regla está numerada bajo el §1.14.b (el ejemplo práctico) pero aplica al §1.14.a y a los desempates
> en general, no solo al ejemplo anterior. El identificador y el nivel del encabezado se dejan sin cambios a propósito: el sitio
> web genera anclajes a partir del número de regla, y ambas traducciones reflejan esta estructura línea por línea.

Si dos o más equipos permanecen exactamente igualados después del récord, el enfrentamiento directo y la diferencia de puntos, y el
orden decide **un cupo de playoffs, una posición de siembra, o una posición de descenso o ascenso**, **un administrador
de KTP resuelve el orden y la resolución se registra públicamente.** No se aplica ningún criterio automático
adicional. Cuando el orden no decide ninguna de esas tres cosas, los equipos siguen empatados y no se dicta
resolución alguna.

⛔ **El orden mostrado en la página de posiciones no es autoritativo en este caso.** El sitio rompe el
empate restante con un identificador interno únicamente para que la tabla no se reordene entre cargas de página.
Eso no tiene significado deportivo. Trata esas filas como no ordenadas hasta que un administrador haya resuelto — y de forma definitiva, cuando no se active ninguna resolución.

#### 1.14.c Por qué la mini-tabla ignora la diferencia de puntos

En un empate circular a tres bandas cada equipo está 1-1 dentro del grupo, así que la mini-tabla no separa a nadie
y el empate pasa a la diferencia de puntos **general**. Este es un precedente establecido de la liga: los empates a tres bandas
de Silver en las Temporadas 4, 5 y 8 se resolvieron todos de esa manera. Agregar un paso de diferencia en la mini-tabla
revertiría esos resultados. El paso está ausente a propósito — no es un descuido que haya que
ordenar más adelante.

### 1.15 Idioma y Traducciones

El texto en inglés de este reglamento es la versión oficial y rectora. Las traducciones a otros idiomas se ofrecen únicamente por conveniencia.

Cuando una traducción y el texto en inglés difieran —en redacción, en significado, o por un error u omisión de traducción— rige el texto en inglés. Todas las resoluciones, sanciones y decisiones sobre disputas se toman sobre la base de las reglas en inglés, y ninguna resolución puede apelarse alegando que una traducción decía algo distinto.

> **Importante:** Si una regla traducida resulta poco clara o parece contradecir el inglés, lee la versión en inglés o pregunta a un administrador de KTP antes de actuar según ella. Una mala interpretación de una traducción no es una defensa ante una violación de las reglas.

---

## 2. Equipos, Regiones, HOME/AWAY y Reglas de Ringers

> **Resumen de la Sección:** Esta sección cubre la composición de los equipos, la programación, la selección de servidor por región, la gestión del roster y las reglas para el uso de jugadores suplentes (ringers).

### 2.1 Composición del Equipo (Internacional vs NA)

| Tipo de Equipo | Definición |
|-----------|------------|
| **Internacional** | **4 o más** jugadores inscritos en el roster radicados fuera de Norteamérica (EU, SA, etc.) |
| **Norteamericano** | Todo equipo que no sea Internacional |

Cuatro es la mayoría de los **seis** que un equipo pone en cancha (§2.10), que es de donde sale el umbral — no una mayoría del roster máximo de diez jugadores (§2.7).

> **Se mide sobre el roster al momento del bloqueo, no sobre la alineación de la noche.** El tipo de un equipo tiene que conocerse antes de generar el calendario, porque el horario predeterminado del partido se fija una sola vez (§2.2). Por lo tanto, un equipo con cuatro o más jugadores internacionales es Internacional aunque ponga menos en cancha un domingo determinado — la clasificación se inclina por conceder la adaptación, no por negarla.

### 2.2 Horarios Predeterminados de Programación de Partidos

#### 2.2.a Horario Predeterminado Estándar
Domingo a las 9:00 PM hora del Este (EST).

#### 2.2.b Horario Predeterminado Internacional
Cuando uno o ambos equipos son europeos (cuatro o más jugadores de EU inscritos en el roster y ubicados al este de UTC -2), el horario predeterminado del partido es el domingo a las 3:00 PM EST.

> Los horarios pueden ajustarse por el horario de verano.

Un equipo Internacional que combina jugadores de EU y de SA, con menos de cuatro de esos jugadores de EU, se trata como un equipo sudamericano: conserva el horario predeterminado estándar (§2.2.a) y se le aplica el §2.4.d.

### 2.3 Ventaja del Equipo Local

#### 2.3.a Partidos Estándar
El equipo listado en el calendario como equipo **HOME** tiene la elección del uso del servidor para ambas mitades, así como la elección de qué bando (Allies o Axis) tomar primero. Cualquiera de los dos capitanes puede hacer la primera reserva del servidor; se notifica al equipo **HOME**, que puede cambiarla (§2.4).

#### 2.3.b Partidos al Mejor de Tres (BO3)
Cada mapa se trata de forma independiente. El equipo que eligió un mapa se considera el equipo "home" para ese mapa.

La condición de home para un mapa conlleva toda la ventaja del §2.3.a **para ese mapa**: el servidor en el que se juega y qué bando tomar primero. **El servidor se mueve con el mapa** — el equipo que eligió un mapa selecciona el servidor para él, de modo que el servidor puede diferir de un mapa a otro dentro de una serie. El §2.4 sigue rigiendo qué ubicaciones son elegibles para cada una de esas elecciones. ⚠️ **Excepción:** en un partido NA vs EU el servidor no sigue al mapa en absoluto — el §2.4.c otorga el servidor de cada mapa al equipo de NA, y el §2.4.e le otorga cada elección de bando.

#### 2.3.c Equipo Local en Playoffs
En la primera ronda de playoffs, el equipo con mejor siembra es el equipo **HOME**. En cada ronda posterior, es el equipo **HOME** el que viene de la posición superior del bracket, sin importar su siembra.

### 2.4 Selección de Servidor por Región

El equipo que tiene la elección del servidor — el equipo HOME según el §2.3.a, el que eligió el mapa según el §2.3.b o el equipo de NA según el §2.4.c — tiene la última palabra. Cualquiera de los dos capitanes puede hacer la primera reserva del servidor; ese equipo recibe una notificación y puede cambiarla a otra ubicación permitida abajo.

#### 2.4.a NA vs NA — Selección de Servidor por el Equipo HOME

Para partidos entre equipos norteamericanos (sin ningún equipo Internacional involucrado), el equipo **HOME** selecciona la ubicación del servidor de juego entre las siguientes ubicaciones aprobadas por KTP:

| Ubicación | Estado |
|----------|--------|
| **Chicago** | Disponible |
| **Dallas** | Disponible |
| **Denver** | Disponible |

El equipo HOME puede proponer una ubicación alternativa de servidor aprobada por KTP que no esté listada arriba, pero esto queda sujeto a la aprobación del capitán del equipo contrario. Si el capitán contrario no aprueba la ubicación alternativa, el equipo HOME debe elegir entre las tres ubicaciones estándar listadas arriba.

> **Importante:** Los partidos nunca pueden jugarse en servidores no aprobados por KTP, sin importar que haya acuerdo mutuo.

> **Política de Prueba:** Esta política de selección de servidor por el equipo local se introduce como una prueba para evaluar su impacto en el equilibrio competitivo y la calidad de los partidos. La liga monitoreará su uso y podrá ajustar las ubicaciones disponibles, volver a la asignación neutral de servidor, o modificar el proceso de selección según los comentarios de la comunidad y los resultados competitivos.

#### 2.4.b Internacional vs Internacional

Para partidos entre equipos Internacionales (cuatro o más jugadores inscritos en el roster radicados fuera de Norteamérica, según la Regla 2.1), el equipo **HOME** selecciona la ubicación del servidor de juego entre las siguientes ubicaciones aprobadas por KTP:

| Ubicación | Estado |
|----------|--------|
| **Atlanta** | Disponible |
| **New York** | Disponible |

El equipo HOME puede proponer una ubicación alternativa de servidor aprobada por KTP que no esté listada arriba. La ubicación alternativa requiere la aprobación del capitán del equipo contrario. Si el capitán contrario no la aprueba, el equipo HOME debe elegir entre las ubicaciones estándar listadas arriba.

> **Importante:** Los partidos nunca pueden jugarse en servidores no aprobados por KTP, sin importar que haya acuerdo mutuo.

#### 2.4.c NA vs EU — Selección de Servidor

Para partidos entre un equipo norteamericano y un equipo europeo (cuatro o más jugadores de EU inscritos en el roster y ubicados al este de UTC -2, según la Regla 2.2.b), el **equipo de NA** selecciona la ubicación del servidor de juego entre las siguientes ubicaciones aprobadas por KTP, con prioridad para New York. **Esto anula la elección de servidor del equipo HOME según el §2.3.a, y la elección de servidor por mapa según el §2.3.b** — el equipo de NA selecciona para cada mapa de la serie, sin importar qué equipo lo eligió. Junto con la elección de bando del §2.4.e, compensa el horario de inicio predeterminado más temprano que el §2.2.b concede al equipo europeo:

| Ubicación | Estado |
|----------|--------|
| **New York** | Primaria |
| **Atlanta** | Solo de respaldo (si New York no está disponible) |

New York debe usarse siempre que esté disponible. Atlanta solo puede seleccionarse si no hay servidores de New York disponibles al momento de la programación o del inicio del partido. Estas ubicaciones de la Costa Este ofrecen una latencia de compromiso razonable para las conexiones transatlánticas.

"Al momento de la programación o del inicio del partido" es **inclusivo**: que New York no esté disponible en cualquiera de los dos momentos basta para seleccionar Atlanta. Cuando los dos momentos no coinciden, **rige el inicio del partido**, porque es cuando el partido necesita un servidor — un servidor de New York que esté disponible al inicio del partido se usa aunque no hubiera ninguno al programarlo, y uno que haya dejado de estar disponible al inicio del partido no obliga a jugar en New York. En un mejor de tres el servidor se elige por mapa (§2.3.b), así que esta prueba se aplica al **inicio de cada mapa**, no una sola vez para la serie — por lo tanto una serie puede jugarse en ubicaciones distintas de un mapa a otro.

El equipo de NA puede proponer una ubicación alternativa de servidor aprobada por KTP que no esté listada arriba. La ubicación alternativa requiere la aprobación del capitán del equipo contrario. Si el capitán contrario no la aprueba, el equipo de NA debe elegir entre las ubicaciones estándar listadas arriba, respetando el orden de prioridad.

> **Importante:** Los partidos nunca pueden jugarse en servidores no aprobados por KTP, sin importar que haya acuerdo mutuo.

#### 2.4.d NA vs SA — Selección de Servidor

Para partidos entre un equipo norteamericano y un equipo sudamericano (mayoría de jugadores de SA al oeste de UTC -2, o un equipo mixto según el §2.2.b), el equipo **HOME** selecciona la ubicación del servidor de juego entre las siguientes ubicaciones aprobadas por KTP:

| Ubicación | Estado |
|----------|--------|
| **Atlanta** | Disponible |
| **New York** | Disponible |

Estas ubicaciones ofrecen una latencia de compromiso razonable para las conexiones sudamericanas.

Aquí selecciona el equipo **HOME**, a diferencia del §2.4.c. Eso es deliberado: la elección de servidor y de bando que el §2.4.c/§2.4.e dan al equipo de NA existe para compensar el **horario de inicio más temprano**, y un equipo sudamericano no recibe ninguno — el horario predeterminado de las 3:00 PM del §2.2.b es solo para equipos europeos. Un equipo sudamericano es Internacional según el §2.1 y aun así juega en el horario estándar, así que no hay nada que compensar.

El equipo HOME puede proponer una ubicación alternativa de servidor aprobada por KTP que no esté listada arriba. La ubicación alternativa requiere la aprobación del capitán del equipo contrario. Si el capitán contrario no la aprueba, el equipo HOME debe elegir entre las ubicaciones estándar listadas arriba.

> **Importante:** Los partidos nunca pueden jugarse en servidores no aprobados por KTP, sin importar que haya acuerdo mutuo.

#### 2.4.e Selección de Bando para NA vs EU

Cuando un equipo norteamericano juega contra un equipo europeo (cuatro o más jugadores de EU inscritos en el roster y ubicados al este de UTC -2, según la Regla 2.2.b), el **equipo de NA siempre elige** en qué bando (Allies o Axis) jugar primero, **anulando la ventaja del equipo local definida en la Regla 2.3.a**. Esto compensa la ventaja de programación que los equipos de EU reciben por el horario predeterminado de partido más temprano.

El equipo de NA también selecciona el servidor según el §2.4.c, de modo que en un partido NA vs EU **tanto el bando como el servidor quedan en manos del equipo de NA**, en cada mapa, sin importar qué equipo es HOME o eligió el mapa. Un equipo europeo no gana nada por ser HOME ni por elegir un mapa; lo que tiene en cambio es el horario de inicio predeterminado más temprano según el §2.2.b.

#### 2.4.f Reserva del Servidor

Un partido reservado reserva su servidor desde una hora antes del inicio hasta que termina el partido; durante ese tiempo no puede comenzar ningún 12-man en ese servidor, y un scrim solo puede comenzar allí con al menos un jugador de uno de los dos equipos del partido reservado. Los administradores pueden levantar la reserva.

### 2.5 Uso de Jugadores Suspendidos

Los equipos no pueden incluir en el roster ni hacer jugar a personas que estén suspendidas por KTP. Las violaciones resultan en:
- Remoción del equipo de la liga
- Posible suspensión de todos los miembros del equipo
- Suspensión de cualquiera que preste cuentas para evadir baneos

### 2.6 Cambios de Nombre de Equipo

Un equipo puede cambiar su nombre **una vez** durante el transcurso de una temporada. Después de usar ese único cambio de nombre, el nombre del equipo queda bloqueado por el resto de la temporada.

### 2.7 Rosters y Bloqueos de Roster

| Regla | Detalles |
|------|---------|
| **Tamaño máximo del roster** | 10 jugadores |
| **Momento del bloqueo** | Fin del período de registro de equipos |
| **Después del bloqueo** | Sin cambios en el nombre del equipo, los alias de los jugadores ni los SteamIDs. Sin **incorporaciones** al roster salvo por la ventana de la Regla 2.7.1. Una **baja** siempre está permitida — ver Regla 2.7.a |
| **Excepción** | Aún pueden hacerse cambios por decisión de un administrador — ver Regla 2.7.a |

#### 2.7.a Solicitud de un Cambio de Roster

Los cambios de roster se solicitan en el sitio web de la liga (ktpleague.gg) en la configuración de tu cuenta, no por ticket de soporte.

| Cuándo | Capitán | Jugador que pide salir |
|------|---------|------------------------|
| **Registro abierto** | Edita el roster directamente; se notifica a los administradores qué cambió | Presenta una solicitud |
| **Registro cerrado, antes del bloqueo** | Edita el roster directamente; se notifica a los administradores qué cambió | Presenta una solicitud |
| **Después del bloqueo** | El formulario del capitán se cierra para las **incorporaciones** — consulta a un administrador. Una **baja** se aplica de inmediato | Sale de inmediato |

Antes del bloqueo, un jugador que quiere salir presenta una solicitud desde la configuración de su propia cuenta; después del bloqueo, sale de inmediato. Un capitán puede dar de baja a un jugador en cualquier momento. **Una baja, y la salida de un jugador después del bloqueo, se aplican de inmediato.** Ninguna es una solicitud ni necesita aprobación: quitar a un jugador no suma a nadie y no puede generar ninguna ventaja competitiva, así que el bloqueo de roster no tiene nada que proteger frente a ellas.

Una **transferencia de salida** reduce el roster del equipo de origen exactamente como lo hace una baja, y aquí se trata como tal. Dos salidas quedan **en espera** en lugar de aplicarse, por la misma razón — cada una dejaría al equipo sin poder jugar:

- una que dejaría a un equipo **sin capitán** no se aplica hasta que otro capitán esté en su lugar;
- una que dejaría a un equipo con **menos de cuatro jugadores inscritos** no se aplica hasta que el equipo vuelva a tener cuatro, porque la Regla 2.10 exige cuatro jugadores inscritos en cada partido.

El mínimo lee el roster que un jugador **deja**, nunca aquel al que se une, y cuenta el **roster** — no los seis que se ponen en cancha en un partido.

**Un intercambio se juzga por su estado final.** Dos equipos que intercambian jugadores terminan cada uno con el tamaño de roster con el que empezaron, así que un intercambio no incumple el mínimo aunque cualquiera de los dos movimientos, por separado, pareciera hacerlo.

**Un intercambio mueve jugadores, no la capitanía.** Su estado final es quién está en cada roster; nunca decide quién lidera uno. Un jugador que llega en un intercambio se incorpora como jugador o co-capitán, y si el único capitán de un equipo es uno de los dos jugadores que se intercambian, ese equipo no realiza el intercambio hasta que otro capitán esté en su lugar — la misma espera que rige cualquier otra salida. La capitanía cambia por su cuenta, después, mediante el formulario de roster.

⛔ **Estas esperas obligan a capitanes y jugadores. No obligan a los administradores.** Un administrador puede mover a un jugador en cualquier momento, incluso durante un bloqueo — eso es lo que hace que una espera sea segura y no una trampa, y un equipo atascado detrás de una debe consultar a un administrador.

> ⚠️ **Mientras los rosters están bloqueados, un jugador que se va no puede unirse a otro equipo por el resto de la temporada.** Las incorporaciones se rigen por la ventana de la Regla 2.7.1, y fuera de esa ventana no hay ninguna — un administrador todavía puede ubicarlo, pero nadie debería contar con ello. A un jugador que deja un equipo a mitad de temporada hay que decírselo antes de que actúe.

Después del bloqueo, una **incorporación** es siempre una solicitud.

Cada solicitud y cada decisión quedan registradas.

### 2.7.1 Ventana de Roster de Media Temporada

Habrá una ventana de incorporación al roster a mitad de temporada, anunciada con al menos una semana de anticipación. Rige **únicamente las incorporaciones** — las bajas siempre están permitidas y nunca están sujetas a ella (Regla 2.7.a).

| División | Requisitos |
|----------|--------------|
| **División más alta** | Las incorporaciones se aprueban si hay un lugar disponible en el roster (hasta 10) |
| **Otras divisiones** | Se requiere aprobación de un administrador (preserva la integridad competitiva) |

### 2.8 No Se Pueden Eludir las Reglas por Acuerdo

Ningún acuerdo entre capitanes de equipo puede anular las reglas oficiales ni las suspensiones activas. Tales acuerdos son inválidos y constituyen una violación de las reglas.

### 2.9 Ringers

Un **ringer** es un jugador que no está en tu roster oficial y que se usa temporalmente como reemplazo. El uso de ringers requiere la aprobación del capitán del equipo contrario antes de que comience el partido.

### 2.10 Mínimos de Roster en los Partidos

| Requisito | Detalles |
|-------------|---------|
| **Jugadores del roster** | Al menos 4 de 6 jugadores deben ser del roster oficial |
| **Máximo de ringers** | Se permiten hasta 2 ringers aprobados |

### 2.11 Forfeits de Equipo y Remoción

Un equipo que dé forfeit **dos veces en una temporada** puede ser removido de la liga a discreción de los administradores. Ese es el único umbral.

Solo cuenta para ese umbral un forfeit **imputado a** un equipo. Una victoria por forfeit (§5.3) nunca cuenta en contra del equipo que sí se presentó — ese equipo está en la misma posición que un equipo con BYE (§1.13.b), y no se le imputa un rival que no apareció.

Un forfeit se **imputa cuando se puntúa** según el §1.13.c — al final de la temporada regular, una vez que quede establecido que no se jugará ningún partido de reposición. **Un encuentro recuperado por un partido de reposición nunca se imputa**, así que un equipo que fue declarado no presentado según el §5.3 y luego jugó el partido no lo cuenta para este umbral.

> Cuando un partido se **anula** porque ambos equipos dieron forfeit (§1.13.c), el forfeit se imputa a **cada** equipo.

---

## 3. Trampas, Sanciones y Disputas

> **Resumen de la Sección:** Esta sección detalla qué constituye hacer trampa, el proceso de disputas, los requisitos de evidencia y las sanciones por violaciones.

### 3.1 Autoridad de los Administradores

Los administradores de la liga se reservan el derecho de imponer suspensiones, forfeits u otras sanciones según sea necesario. Todas las decisiones apuntan a preservar el juego limpio y la integridad competitiva.

### 3.2 Investigaciones y Evidencia

Los administradores de KTP pueden investigar a cualquier jugador o equipo por comportamiento sospechoso, incluyendo:
- Solicitar POV demos de jugadores al azar, y revisar los registros de KTPAntiCheat
- Realizar controles puntuales en cualquier momento

**No proporcionar los materiales solicitados puede derivar en:**
- La pérdida por forfeit del juego/partido en cuestión
- La suspensión del jugador

### 3.3 Tolerancia Cero ante las Trampas

Todo jugador que sea hallado haciendo trampa será suspendido (o baneado) de KTP, y cualquier resultado de partido influido queda sujeto a ser revertido o perdido por forfeit.

#### 3.3.a Alcance de un Baneo

Un baneo puede aplicarse a un jugador y, cuando exista evidencia de evasión del baneo, al hardware usado para evadirlo. Un baneo aplica en todos los servidores operados por KTP.

Cuando el hardware es compartido —una máquina de un local, un hogar, una computadora compartida— un baneo de hardware no debe aplicarse sin evidencia que conecte al jugador específico con la evasión. Una persona afectada por un baneo de hardware que no fue parte de la evasión puede impugnarlo bajo la Regla 3.9.a y, si la impugnación prospera, debe ser restituida.

### 3.4 Definición de Trampa

Hacer trampa incluye (entre otras cosas):
- Wallhacks (ver enemigos a través de paredes)
- Aimbots (adquisición automática de objetivos)
- Modificar ilegalmente archivos del juego
- Cualquier programa externo que otorgue una ventaja injusta
- Multiplicación de inputs — modos "Snap Tap" / cancelación por nulo SOCD, "Rapid Fire" / Turbo (auto-repetición), o cualquier bind, script o función de dispositivo que produzca más de un input a partir de una sola actuación física, acelere el disparo o eluda la estamina (ver Regla 4.6)

### 3.5 Archivos de Juego Permitidos y Prohibidos

Los partidos oficiales deben jugarse en la versión de Steam de Day of Defeat. No se permiten otros clientes ni motores de juego, a menos que la liga los apruebe.

Solo pueden usarse los archivos de juego por defecto, con estas excepciones:

#### Modificaciones Permitidas:
| Modificación | Estado |
|--------------|--------|
| HUD/UI de marcador personalizado aprobado | Permitido |
| Modelos personalizados de HLTV | Permitido |
| Modificaciones de ClientScheme.res | Permitido |
| Modificaciones de TrackerScheme.res | Permitido |
| Mira personalizada (armas que no sean de francotirador) | Permitido |
| Mira personalizada para el rifle de francotirador | **NO Permitido** |

### 3.6 Regla de Espectador Dentro del Juego (Prohibido Espectar una Vez en Vivo)

Una vez que un partido está "en vivo", ningún jugador puede usar el modo espectador. El **spec hopping** se considera hacer trampa.

**Excepciones:**
- Jugador muerto en el instante exacto de la captura total del mapa
- Jugador que queda atascado en la geometría del mapa

### 3.7 Presentación de Disputas

Una disputa la presenta el capitán del equipo y debe incluir un breve motivo por escrito. Puede presentarse **hasta el final de la temporada regular**, y siempre durante al menos 24 horas después de enviado el resultado — el mismo plazo de la Regla 5.6.

| Fase de la Temporada | Límite de Disputas |
|--------------|---------------|
| Temporada regular | 2 disputas por trampas |
| Postemporada (playoffs) | 1 disputa por trampas |

> **Nota:** Las disputas válidas (en las que el acusado es hallado culpable) no cuentan contra tu límite.

### 3.8 Proceso de Disputa para Jugadores Acusados

#### 3.8.a Plazo de Presentación de Evidencia
Los jugadores tienen **24 horas desde la notificación** para presentar:
- POV demos
- Cualquier otro material solicitado

#### 3.8.b Consecuencias e Investigación
- No proporcionar los archivos puede derivar en suspensión y/o forfeit
- Los administradores pueden revisar demos y registros de KTPAntiCheat de partidos previos o posteriores
- El jugador puede quedar sujeto a un escrutinio adicional en juegos futuros

### 3.9 Registros de KTPAntiCheat

Los registros de KTPAntiCheat son producidos automáticamente por el cliente y conservados por la liga; los jugadores no están obligados a presentarlos. En caso de una disputa o un control aleatorio, los jugadores deben proporcionar sus POV demos del partido en cuestión.

Lo que contiene un registro depende de qué cliente de KTPAntiCheat lo generó. La página "What the AC Collects" del cliente muestra lo que registra el cliente que usas.

Cada sesión se evalúa en los servidores de KTP a partir de la evidencia presentada. Las sesiones pueden reevaluarse cuando cambian los métodos de detección, incluidas sesiones de etapas anteriores de la temporada; una reevaluación puede cambiar un resultado previo en cualquiera de las dos direcciones.

**Conservación:** Las cargas de sesiones, los registros de sesión y sus resultados, y la telemetría de partido se conservan durante el tiempo que sean necesarios para la aplicación de las reglas y la resolución de impugnaciones, de modo que una determinación pueda reexaminarse a partir de la evidencia original. Los datos opcionales de perfil y de conexión se eliminan cuando el jugador los desactiva o hace privado su perfil.

#### 3.9.a Impugnación de una Determinación de KTPAntiCheat

Un jugador puede impugnar una determinación de KTPAntiCheat, incluida una determinación de cobertura, notificando a un administrador dentro de los **14 días** de haber sido informado de ella. Las determinaciones se reexaminan a partir de la evidencia original cuando esta sigue conservada (ver Regla 3.9).

Un jugador puede revisar sus propias sesiones cargadas en cualquier momento a través del sitio web de la liga KTP (ktpleague.gg), incluidas capturas de pantalla, archivos de configuración e inventario de dispositivos, y puede descargar su propia copia. Pueden retenerse artefactos individuales de esa copia cuando su divulgación revelaría cómo KTPAntiCheat detecta las trampas. Cuando se retiene algo, se le informa al jugador que se retuvo material, y un administrador que no haya realizado la determinación original explicará el motivo si se le solicita. El material retenido igualmente se examina en su totalidad cuando se revisa una impugnación bajo esta regla.

Un administrador que no haya realizado la determinación original revisa la impugnación. El resultado es uno de estos: determinación confirmada, determinación retirada o determinación modificada. Se le informa al jugador cuál y por qué.

Un resultado automatizado nunca es por sí solo un resultado final — una persona revisa toda determinación antes de que se aplique una sanción.

---

## 4. Reglas para Jugadores

> **Resumen de la Sección:** Esta sección detalla el registro de jugadores, los requisitos de identidad, las obligaciones de grabación, la conservación de archivos y las conductas prohibidas.

### 4.1 Registro e Identidad del Jugador

#### 4.1.a Reglas de la Comunidad y Conducta
Todos los jugadores aceptan cumplir en todo momento con las **Reglas de la Comunidad KTP**.

#### 4.1.b Registro de Alias y SteamID
- Un alias dentro del juego y una cuenta de Steam por jugador
- Se permite cambiar el alias y/o el SteamID **una vez** por temporada
- Los cambios deben informarse a los administradores de la liga

#### 4.1.c Requisitos de Identidad Dentro del Juego
- Debe usarse el SteamID registrado exacto
- Debe usarse el tag del equipo y el alias registrado del jugador
- Se permiten variaciones menores de formato (códigos de color, abreviaturas)

#### 4.1.d Verificaciones de Integridad de Archivos y CVAR
Todos los jugadores deben cumplir con las verificaciones de integridad de archivos, de CVAR y de anti-trampas. Los jugadores no deben interferir con estos sistemas ni eludirlos.

#### 4.1.e KTPAntiCheat

Todo jugador debe ejecutar la versión actual de **KTPAntiCheat** durante toda la duración de cada partido que juegue. Un partido está cubierto cuando la sesión de KTPAntiCheat del jugador está en ejecución antes de que el partido comience y sigue en ejecución hasta que termina.

KTPAntiCheat tiene un cliente para Windows y, a partir de la versión 0.8.4, un cliente para Linux. Usa el cliente hecho para el sistema operativo en el que juegas. Ejecutar el cliente de Windows mediante Wine, Proton o cualquier otra capa de compatibilidad no es una forma admitida de jugar y no cubre el partido; los jugadores de Linux usan el cliente para Linux.

Un partido jugado con el cliente para Linux está cubierto en las mismas condiciones que uno jugado en Windows.

Los jugadores no deben alterar, manipular ni interferir con el cliente, sus registros de sesión o sus cargas, y no deben presentar ni hacer que se presente ningún registro que no sea el suyo.

Un jugador cuyo partido no esté cubierto queda sujeto al mismo tratamiento que cualquier otra violación de la Sección 4. La reiteración en no cubrir partidos puede tratarse como evasión.

La cobertura se determina a partir de los propios registros de KTPAntiCheat. Un jugador puede impugnar una determinación de cobertura bajo la Regla 3.9.a.

Una falla técnica —una caída, una desconexión o una interrupción de KTPAntiCheat— no es una violación, siempre que el jugador la reporte a un administrador antes del siguiente partido. Los administradores pueden aceptar un partido sin cobertura a su discreción cuando la causa sea evidente.

#### 4.1.f POV Demos y Capturas de Pantalla

**Graba cada mitad.** Empieza tu POV demo antes de la primera ronda y detenla cuando termine la mitad. Cada mitad de tiempo extra lleva su propia demo. HLTV graba el partido desde el servidor, pero eso no es tu demo, y tampoco lo es un stream ni una captura de video (Regla 4.2). Si un administrador te la pide, solo sirve tu propia grabación.

**Toma las capturas.** Una antes de que empiece el partido, con al menos un jugador de cada equipo a la vista: muestra qué modelos y skins se estaban usando. Después, una del marcador al final de cada mitad. Tu capitán adjunta las capturas de ambas mitades al reporte de resultado, que es como queda registrado el marcador, así que guarda tus propias copias por si las dos no coinciden.

**Quédate hasta el final.** No te desconectes antes de que el partido haya terminado. Si sufres una caída, vuelve a conectarte y empieza a grabar de nuevo.

**Guarda todo hasta que termine la temporada** (Regla 4.3), y tenlo disponible para enviarlo dentro de las 24 horas posteriores a que un administrador lo pida (Regla 3.8.a). Los administradores piden material al azar y también durante las disputas, así que no sabrás de antemano qué partido importa. Un archivo que ya no tienes cuenta igual que uno que te negaste a enviar: el juego puede perderse por forfeit y tú puedes ser suspendido (Regla 3.2).

#### 4.1.g Longitud y Formato del Nombre de Personaje

Todos los alias de jugador, tags de equipo y nombres completos dentro del juego deben cumplir con los siguientes requisitos técnicos para garantizar la compatibilidad con el motor del juego:

**Longitud Máxima:**
Los alias de jugador y los tags de equipo no deben exceder los 30 caracteres visibles. Los nombres completos dentro del juego (tag del equipo + alias del jugador) tampoco deben exceder los 30 caracteres visibles en total.

**Restricción del Conjunto de Caracteres:**
Solo se permiten caracteres ASCII estándar. Esto incluye:
- Letras: A-Z, a-z
- Números: 0-9
- Símbolos básicos: ! @ # $ % ^ & * ( ) - _ = + [ ] { } | \ ; : ' " , . < > ? / ~
- Espacios (aunque el espaciado excesivo no se recomienda)

**Prohibido:**
Lo siguiente no está permitido en los nombres de jugador ni en los tags de equipo:
- Caracteres UTF-8, Unicode o multibyte (p. ej., emoji, alfabetos no latinos, símbolos especiales como ™ © ®)
- Caracteres fuera del rango ASCII estándar
- Cualquier carácter que pueda causar problemas de visualización o inestabilidad del motor

**Aplicación:**
Los nombres de jugador o tags de equipo que violen estos requisitos deben cambiarse antes de jugar el partido.

### 4.2 Los VODs No Son Reemplazos Aceptables

Las grabaciones de video o los VODs de Twitch **NO** son sustitutos de las demos ni de KTPAntiCheat. Igualmente debes grabar demos dentro del juego y ejecutar KTPAntiCheat aunque estés transmitiendo.

### 4.3 Conservación de Archivos

Conserva todos los archivos del partido **durante toda la temporada**:
- POV demos de cada mitad
- Todas las capturas de pantalla requeridas

> **Nota:** No hay ningún archivo de anti-trampas que los jugadores deban conservar — los registros de KTPAntiCheat son producidos y conservados por la liga (ver Regla 3.9).

### 4.4 Impulso de Jugadores (Boosting)

El boosting está **permitido únicamente si** el área de destino es alcanzable por un solo jugador sin un impulso. Hacer boosting para acceder a áreas con fallas o no previstas es ilegal.

### 4.5 Comandos de Voz y Señales

Los comandos de voz deben usarse únicamente para la comunicación del equipo. El uso excesivo para burlarse, molestar o "neguear" a los oponentes no está permitido.

### 4.6 Asignaciones de Teclas y Funciones de Dispositivos

**Principio:** una actuación física equivale a un input dentro del juego. Un dispositivo puede cambiar *cuándo* se registra una sola tecla (su punto de actuación/reinicio); no puede multiplicar una acción física en varios inputs, auto-repetir un input, ni resolver un input por ti.

**Permitido:** Rapid Trigger y puntos de actuación ajustables — estos cambian solo *dónde*, dentro del recorrido de una tecla, se registra una sola pulsación. Una pulsación sigue siendo un input, así que el jugador sigue siendo quien limita la cadencia. ("Rapid Trigger" es el término estándar de la industria —usado por Wooting, Razer, SteelSeries, Corsair, etc.— para un punto de reinicio dinámico/continuo en teclados de efecto Hall/analógicos y en switches analógicos de mouse. Rapid Trigger está permitido tanto en teclados como en mouses. **No** es lo mismo que la auto-repetición "Rapid Fire" / "Turbo" prohibida más abajo.)

**Prohibido:**
- **Una tecla asignada a `+attack` debe emitir `+attack` y nada más.** Asignar o crear un alias de `+attack` junto con cualquier comando adicional —de forma directa, mediante un alias, o mediante una config ejecutada con exec— está prohibido.
- Asignar `+attack` o `+duck` a la rueda del mouse (acelera el disparo / elude las restricciones de estamina)
- Modos "Rapid Fire", "Turbo" o de multi-pulsación de teclado/mouse que emitan inputs repetidos a partir de una sola pulsación
- Binds de "Snap Tap" / manejo SOCD / cancelación por nulo que auto-liberan una de dos teclas de movimiento opuestas (**SOCD** es el término genérico; "Snap Tap" es el nombre de marca de Razer)

**Notas:**
- La reasignación de teclas no se ve afectada. `+attack` puede asignarse a cualquier tecla, y otros comandos pueden tener sus propias teclas. Solo está prohibido combinarlos en la tecla de disparo.
- Los comandos de fábrica no son sospechosos en sí mismos. `+lookup`, `+lookdown`, `+left`, `+right` y `centerview` vienen como valores por defecto de Half-Life y aparecen en la mayoría de las configs.
- `+jump` en la rueda sigue estando permitido (bunny-hopping).

### 4.7 Prohibición de Scripts Automatizados

Los jugadores no pueden usar scripts para automatizar:
- El ataque del jugador
- El movimiento del jugador
- Rapid-fire
  ⚠️ **Aquí "rapid-fire" significa auto-repetición — una pulsación que produce entradas repetidas.** **No**
  significa **Rapid Trigger**, la función de actuación analógica de los teclados de efecto Hall, que el
  §4.6 permite explícitamente. Rapid Trigger acorta *cuándo* se registra una tecla; nunca multiplica una
  pulsación en más de una entrada. Ver §4.6.
- Compensación automática de retroceso
- Salto o patrones de movimiento automatizados

### 4.8 Explotación de Movimiento/Animación

Los jugadores no pueden usar señas con las manos, comandos de voz o alternancias de cvar junto con comandos de movimiento para hacer que su modelo de jugador sea más difícil de acertar. Toda táctica que deforme, haga vibrar o desalinee tu hitbox es ilegal.

### 4.9 Fallas y Exploits

Lo siguiente se considera hacer trampa:

| Exploit | Descripción |
|---------|-------------|
| **Generación de Armas** | Generar armas/munición extra para eludir las limitaciones de clase |
| **Glitch de Granadas** | Duplicar granadas o eludir las mecánicas normales |
| **Bugs de Mapa** | Atravesar paredes, meterse debajo o por encima del mapa |
| **Pixel Walking** | Usar puntos de colisión no previstos para obtener un posicionamiento injusto |
| **Wall Glitching** | Hacer que el modelo del jugador asome a través de paredes para ver o disparar al otro lado |

> **Principio general:** Todo exploit que no sea parte del juego limpio y previsto es ilegal, incluso si no está listado explícitamente.

---

## 5. Reglas para Capitanes

> **Resumen de la Sección:** Esta sección detalla las responsabilidades y requisitos específicos de los capitanes de equipo.

### 5.1 Deberes del Capitán Dentro del Juego

#### 5.1.a Marcadores Legibles
Los capitanes deben configurar los ajustes de su cliente mediante un client scheme personalizado para que los marcadores de fin de mitad sean fáciles de leer en las capturas de pantalla (alto contraste, tipografía clara).

#### 5.1.b Captura de Pantalla de RCON Status
Los capitanes deben tomar una captura de pantalla de `rcon status` por juego para comprobar los SteamIDs de los jugadores.

### 5.2 Comunicación y Disponibilidad

- Los capitanes no deben estar baneados del Discord de KTP
- Deben ser localizables y responder con prontitud a los mensajes de programación
- Si están ausentes, deben designar un capitán suplente e informar a los administradores

### 5.3 Puntualidad en los Partidos y Victorias por Forfeit

| Tiempo | Acción |
|------|--------|
| **+10 minutos** | Documentar y avisar a un administrador si no hay noticias del equipo contrario |
| **+15 minutos** | Un administrador puede declarar oficialmente la no presentación y otorgar la victoria por forfeit |

El reloj corre desde el **horario de inicio programado real** del partido — el horario que figura en la página del partido, que es el horario que los capitanes acordaron cuando el partido fue reprogramado. No corre desde el predeterminado del §2.2. Un partido reprogramado que ambos capitanes acordaron es la cita real.

**Una no presentación a los +15 normalmente no termina el encuentro.** KTP prefiere un **partido de reposición**, y los administradores organizan uno siempre que ambos equipos todavía puedan jugar. La marca de +15 es lo que faculta a un administrador para declarar la no presentación e iniciar esa conversación — no es un resultado. Una victoria por forfeit generalmente se otorga solo al **final de la temporada regular**, para un encuentro que ningún partido de reposición recuperó.

> El §1.13.c ya lo establece desde el lado de la puntuación: un forfeit se puntúa *"solo al final de la temporada regular, una vez que quede establecido que no se jugará ningún partido de reposición."* Un forfeit **declarado** y un forfeit **acreditado** son momentos distintos, y ninguno es automático — ambos son decisiones de un administrador.

### 5.4 Programación Justa

Los capitanes deben programar con integridad:
- Ser proactivos en la comunicación
- Ofrecer varios horarios razonables
- Responder con prontitud
- Guardar registros de las comunicaciones de programación

#### 5.4.a Plazo de Programación Reglamentario

Todos los partidos de temporada regular deben completarse antes de la **medianoche que cierra el
último domingo de la temporada regular** (00:00 hora del Este del día siguiente). Un partido
que en ese plazo siga sin jugarse o sin un horario confirmado se remite al
equipo de administradores junto con todo su registro de programación — cada horario propuesto,
cada respuesta y cada recordatorio que la liga intentó entregar.

- **No hay forfeits automáticos.** El plazo marca un partido para revisión administrativa;
  nunca decide un resultado. Los administradores resuelven bajo §1.13 y §3.1, ponderando quién
  propuso horarios, quién guardó silencio y —como hecho aparte— si se pudo contactar
  siquiera a los capitanes de un equipo.
- Un equipo cuyos capitanes fueron no localizables por todos los canales que la liga tiene es un
  caso distinto al de un equipo que sí fue contactado y no respondió. El
  registro de programación muestra cuál es cuál.

### 5.5 Verificaciones de Roster y Ringers

Los capitanes deben verificar la elegibilidad de los jugadores antes de que comience el partido:
- Comprobar que los jugadores contrarios coincidan con los nombres y SteamIDs del roster
- Verificar que todos los ringers hayan sido aprobados

> **Importante:** Una vez completado un partido, no puedes disputarlo alegando un jugador no elegible si tuviste la oportunidad de detectarlo de antemano.

### 5.6 Reporte de Resultados

Los resultados se reportan en la página del partido en el sitio web de la liga (ktpleague.gg) dentro de **1 hora de finalizado el partido**. La obligación de reportar dentro de esa hora recae en el **capitán del equipo ganador**; cualquiera de los dos capitanes puede ingresar el resultado, y un capitán perdedor que lo ingrese primero cumple con la obligación.

Un resultado queda registrado, y la tabla de posiciones se mueve, **en cuanto un capitán lo envía**. El capitán contrario no necesita confirmarlo antes. Un capitán no puede confirmar el reporte de su propio equipo.

**Capitán que reporta:**

- [ ] Ingresa el total final de puntos de cada equipo para el partido
- [ ] Adjunta las capturas de pantalla del marcador de fin de ronda de ambas mitades — el formulario no se puede enviar sin las dos
- [ ] Revisa el ganador que el sitio te muestra antes de enviar — un marcador invertido es el error común

**Capitán contrario:**

- [ ] Revisa el resultado. Confírmalo, o dispútalo si está mal

El capitán contrario puede disputar un resultado, con un breve motivo por escrito, **hasta el final de la temporada regular**, y siempre durante al menos 24 horas después de enviado. Confirmar es opcional: cierra antes el plazo de disputa. El equipo que reportó puede retirar su propio reporte dentro del mismo plazo. Cerrado el plazo, el resultado queda tal como se reportó; solo un administrador puede cambiarlo.

Una disputa saca el resultado de la tabla de posiciones y lo devuelve a los dos capitanes, que acuerdan los marcadores y reportan de nuevo. Cada disputa se publica también al equipo de administradores. Si un partido se disputa por **segunda** vez, el reporte de los capitanes se cierra para ese partido y un administrador decide el resultado.

El deber de la hora es un asunto de **conducta** del capitán ganador, no una condición del resultado; un reporte tardío nunca lo anula. Si **ninguno** de los dos capitanes ha ingresado un resultado 24 horas después del horario de inicio programado del partido (§5.3), el encuentro pasa al equipo de administradores para su resolución. Nada se otorga automáticamente.

Las capturas de pantalla del marcador de fin de ronda de ambas mitades se cargan **junto con** el reporte (Regla 5.1.a). El formulario no se puede enviar sin las dos, así que no se puede ingresar un resultado hasta que el capitán que reporta las tenga. Un resultado disputado se resuelve a partir del par cargado. Los capitanes igualmente conservan sus propias copias durante la temporada (Regla 4.3) y deben presentarlas cuando se les solicite.

> **Playoffs:** una serie de playoffs no se reporta a mano. Cuando se publican las estadísticas del partido, un capitán del equipo que las estadísticas señalan como ganador confirma la serie en la página del partido. Eso la registra, y no hay paso de disputa; un administrador igualmente puede corregirla. Si las estadísticas faltan o están incompletas, un administrador registra la serie. Los forfeits los registran los administradores.

> **Si el sitio no puede recibir el reporte:** publícalo en el canal de marcadores designado del Discord de KTP dentro de esa misma hora y avísale a un administrador. Eso es un recurso alternativo ante una interrupción, no una segunda vía de reporte. Un resultado publicado ahí queda registrado cuando un administrador lo ingresa.

### 5.7 Vetos de Mapas en Playoffs

Los vetos se realizan únicamente para partidos de playoffs. Tienen lugar en la sala de vetos en la página del partido en el sitio web de la liga (ktpleague.gg): ambos capitanes actúan por turnos —baneos, elecciones y bandos iniciales— sobre el pool de mapas de playoffs publicado. El sitio decide de quién es el turno y rechaza una jugada ilegal, así que no hay nada que enviar en ningún otro lado.

Los capitanes deben completar el veto **al menos 72 horas antes del horario predeterminado de inicio del partido de esa ronda** (Regla 2.2). El plazo se mide desde el horario predeterminado, no desde ningún horario posterior que los dos capitanes acuerden entre sí.

Una ronda de playoffs es una semana programada con una fecha, exactamente como lo es una semana de temporada regular. La fecha predeterminada de una ronda es **el domingo de su semana**, y las 72 horas se cuentan hacia atrás desde el horario predeterminado del §2.2 en esa fecha. ⚠️ **Las rondas de playoffs no siempre son domingos consecutivos** — un cuadro puede incluir una semana libre. Las rondas de la Temporada 10 caen el 15 de noviembre, el 22 de noviembre y el 6 de diciembre, con el 29 de noviembre libre — así que el ancla es la fecha publicada de la propia ronda, nunca "el domingo siguiente".

> **Sanción:** Si el veto no está completo en ese plazo, los administradores realizan los pasos pendientes en nombre del equipo atrasado. Un paso realizado de esa manera se marca como acción del personal en el registro de vetos del partido, que es público.

La duración de la serie la fijan los administradores en el partido. La mayoría de los partidos de playoffs son al mejor de tres; el veto se realiza de la misma forma para un mejor de uno o un mejor de cinco.

#### 5.7.a Cuando una Ronda se Resuelve Tarde

Un partido de playoffs no tiene equipos hasta que se decide la ronda previa. Cuando ambos equipos se conocen **menos de 72 horas antes** del inicio predeterminado de la ronda, el plazo de 72 horas no pudo haberse cumplido y no se computa en contra de ninguno de los dos equipos. En su lugar, el veto vence **apenas ambos capitanes hayan tenido una oportunidad razonable de realizarlo**, y los administradores pueden realizar los pasos pendientes una vez que ya corresponda jugar el partido según su calendario.

Ambos capitanes han tenido **una oportunidad razonable** una vez que ha transcurrido la ventana completa de 72 horas del §5.7 con el encuentro accesible para ambos — ambos equipos conocidos y la sala de vetos abierta para ambos capitanes — medida hacia adelante desde el momento en que se volvió accesible. Un partido **ya corresponde jugarse según su calendario** cuando está programado dentro de su propia semana de playoffs.

### 5.8 Responsabilidad del Capitán

Los capitanes son responsables de asegurar que los miembros del equipo comprendan y sigan todas las reglas. Las violaciones reiteradas del equipo pueden derivar en la suspensión del capitán por negligencia.

---

**Fin del Documento de Reglas**

*Última actualización: agosto de 2026*

*¿Preguntas? Contacta a los administradores de KTP por Discord o por el sitio web de la liga.*
