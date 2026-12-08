# Laboratorio 7 · Respuestas · E016

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
1 sesión: 1,8 llamadas/s y 713,8 ms de p95.
2 sesiones: 4,1 llamadas/s y 580 ms de p95.
8 sesiones: 2,6 llamadas/s y 3.764,4 ms de p95.
La mejor opción son 2 sesiones, porque se consigue atender más llamadas por segundo y reducir el tiempo de respuesta.
Evidencias: 20261204T183508Z_C01_entender.txt y 20261204T183751Z_C01_validar.txt.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
El evento dominante es resmgr:cpu quantum, con un 75,5 % de las muestras. Oracle Free dispone de 2 CPU en nuestro entorno, por lo que las sesiones tienen que esperar su turno para poder ejecutarse.
Evidencia: 20261204T183513Z_C01_diagnosticar.txt.
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
1 sesión: 1,8 × 0,4989 = 0,90.
2 sesiones: 4,1 × 0,4659 = 1,91.
8 sesiones: 2,6 × 2,8627 = 7,44.
Los resultados se aproximan al número de sesiones de cada prueba, lo que permite comprobar la ley de Little.
Evidencia: 20261204T183755Z_C01_observar.txt.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Literales: 5.050 hard parses y 7.350 ms.
BIND: 28 hard parses y 310 ms.
FORCE: 28 hard parses y 380 ms.
Evidencia: 20261208T102653Z_C03_observar.txt (comprueba el nombre exacto, porque tu salida quedó cortada).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
FORCE no corrige el código de la aplicación y puede afectar a las estimaciones del optimizador. En V$SQL aparecen 1.027 SQL_ID distintos con la misma FORCE_MATCHING_SIGNATURE.
Evidencia: 20261208T102547Z_C03_diagnosticar.txt.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
EGADO: 5.456 bloques, ONE PASS y 4.810 ms.
AUTO_COMPLETO: 0 bloques, OPTIMAL y 1.210 ms.
AUTO_TOP100: 0 bloques, OPTIMAL y 130 ms.
El disparador imponía la política MANUAL y limitaba la memoria de ordenación a 1 MB.
Evidencias: 20261208T102818Z_C04_diagnosticar.txt y 20261208T102957Z_C04_observar.txt.
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El TOP100 solo necesita mantener las 100 mejores filas durante la ordenación, mientras que el informe original debía ordenar un millón de pedidos con una memoria limitada. El informe completo también cabe en memoria después de activar la gestión automática de la PGA.
Evidencia: 20261208T102957Z_C04_observar.txt.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado que muestra el problema es filter(TO_NUMBER("CODIGO_POSTAL")=:B1). La aplicación enviaba el código postal como un número cuando estaba almacenado como texto. Esto hacía que Oracle tuviera que convertir los datos y no pudiera utilizar el índice.
Evidencia: 20261208T103625Z_C07_diagnosticar.txt.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
Antes de corregir el problema tenía 5.268 lecturas por búsqueda y un p95 de 121,7 ms. Después de corregirlo, las lecturas bajaron a 95 y el p95 a 1,7 ms. EXPLAIN PLAN no detectó el problema porque no ejecuta realmente la consulta y no conoce el tipo de dato que envía la aplicación.
Evidencia: 20261208T103748Z_C07_validar.txt.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes de crear las estadísticas extendidas, Oracle estimaba 3 clientes cuando realmente había 56. Después, la estimación pasó a 50 clientes, acercándose bastante al resultado real. La primera diferencia importante aparece en la línea 3 del plan de ejecución.
Evidencias: 20261208T103918Z_C08_diagnosticar.txt y 20261208T104011Z_C08_solucionar.txt.
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
El problema era que Oracle trataba la ciudad y la comunidad como dos datos independientes, cuando realmente están relacionados, ya que cada ciudad pertenece a una única comunidad. Al crear las estadísticas extendidas conseguimos que Oracle tenga en cuenta esa relación y haga una estimación más acertada.
Evidencias: 20261208T103917Z_C08_entender.txt y 20261208T104015Z_C08_observar.txt.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Antes de actualizar las estadísticas, Oracle pensaba que había 100 filas cuando realmente había 200.100. Utilizaba NESTED LOOPS y realizaba 211.376 lecturas. Después de actualizar las estadísticas, pasó a utilizar HASH JOIN y las lecturas bajaron a 5.923.
Evidencia: 20261208T104733Z_C12_validar.txt.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática no habría solucionado el problema a tiempo porque se ejecuta durante las ventanas de mantenimiento. Lo correcto es que el propio proceso que carga los datos actualice las estadísticas cuando termine, para que Oracle tenga información actualizada desde ese momento.
Evidencia: 20261208T104735Z_C12_observar.txt.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Primero recogí las estadísticas como pendientes y comprobé que aparecían en DBA_TAB_PENDING_STATS. Después las probé únicamente en mi sesión y vi que la estimación pasaba de 250.000 a 185.277 filas, coincidiendo con el valor real.
Una vez comprobado, las publiqué y revisé DBA_TAB_STATISTICS. Después consulté el historial en DBA_TAB_STATS_HISTORY, restauré las estadísticas anteriores y comprobé en DBA_TAB_COL_STATISTICS que el histograma volvía a ser NONE. Por último, bloqueé las estadísticas y comprobé que STATTYPE_LOCKED mostraba ALL.
Evidencias: 20261208T105019Z_C13_solucionar.txt y 20261208T105031Z_C13_observar.txt.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
El error que obtuve fue ORA-20005, porque las estadísticas estaban bloqueadas. Si realmente necesito actualizarlas, puedo utilizar force => TRUE al recogerlas, aunque debe hacerse de forma consciente.
Evidencia: 20261208T105031Z_C13_observar.txt.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes de crear el índice tenía 5.263 lecturas por apertura del panel y después bajaron a 118. Para probarlo sin afectar a los demás usuarios, lo creé como invisible y activé optimizer_use_invisible_indexes = TRUE únicamente en mi sesión. Cuando comprobé que funcionaba correctamente, lo hice visible.
Evidencias: 20261208T105323Z_C14_solucionar.txt y 20261208T105325Z_C14_validar.txt.
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Sin mantener el índice se generaron 9.008 KB de redo. Tanto con el índice invisible como con el visible se generaron 10.403 KB. Esto demuestra que, aunque un índice sea invisible para el optimizador, Oracle sigue manteniéndolo cuando se modifican los datos.
Evidencia: 20261208T105330Z_C14_observar.txt.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
El SLI que utilizamos fue la latencia p95 de las búsquedas y el SLO era mantenerla por debajo de 20 ms. Antes de corregir el problema tenía una latencia de 417,7 ms y después bajó a 0,57 ms, cumpliendo el objetivo. Para analizar el problema inicial utilicé las instantáneas AWR 19 y 20.
Evidencias: 20261208T110138Z_C17_entender.txt y 20261208T110501Z_C17_validar.txt.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH me permitió ver dónde se consumía la CPU y en qué esperaban las sesiones. AWR me mostró las consultas que más recursos consumían y ADDM me indicó los problemas de rendimiento y posibles recomendaciones. Sin embargo, para conocer la causa exacta tuve que revisar el plan de ejecución. El único cambio fue utilizar VARCHAR2 en lugar de NUMBER para el código postal.
Evidencia: 20261208T110144Z_C17_diagnosticar.txt.

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Lunes: plan 1767728868 y 195 lecturas por ejecución.
Martes: plan 2571571058 y 5.227 lecturas por ejecución.
Con SPM: plan 1767728868 y 189 lecturas por ejecución.
Al utilizar SPM recuperé el plan que funcionaba bien sin necesidad de modificar las estadísticas.
Evidencias: 20261208T110908Z_C18_entender.txt y 20261208T111024Z_C18_validar.txt.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
Oracle comparó el nuevo plan con el que ya funcionaba correctamente y decidió no aceptarlo porque ofrecía un peor rendimiento. Para evitar que vuelva a ocurrir, todavía habría que corregir las preferencias de recogida de estadísticas para conservar un histograma adecuado en la columna ESTADO.
Evidencia: 20261208T111026Z_C18_observar.txt.

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
