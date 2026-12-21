# Laboratorio 8 · Respuestas · E016

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

   **Datos de mi evidencia:** SID 177, SERIAL# 14307; INACTIVE; 17 s en diagnóstico. Sesiones 55, 207, 216; evento `enq: TX - row lock contention`. El árbol de terminal mostrado en chat indicaba 18 s, pero no se guardó como archivo independiente en el ZIP.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100434Z_C01_diagnosticar.txt`
   **Explicación técnica:** La sesión 177 mantenía sin confirmar el UPDATE de la cuenta 1. Aunque estaba INACTIVE, la transacción seguía abierta y conservaba el bloqueo exclusivo. Por eso las sesiones 55, 207 y 216 esperaban el mismo recurso TX: sus escrituras necesitaban la fila que tenía reservada la sesión de Ana. Una lectura normal podía seguir viendo el saldo confirmado gracias a la lectura consistente.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

   **Datos de mi evidencia:** `MAX_IDLE_BLOCKER_TIME=5` minutos en la validación; 0 sesiones esperando, saldo 1015. En observar se vuelve a 0.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100809Z_C01_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100811Z_C01_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100812Z_C01_observar.txt`
   **Explicación técnica:** Por que cambiar el aislamiento no libera un bloqueo que pertenece a una transacción abierta. Reiniciar podría deshacerla, pero interrumpiría también el trabajo ajeno y no eliminaria la causa. Terminar solo la sesión 177 provocó su rollback y me permitió confirmar las tres transferencias. MAX_IDLE_BLOCKER_TIME=5 limita a cinco minutos la inactividad de una sesión que bloquea a otras; es una medida preventiva que debe acompañarse de transacciones cortas y manejo correcto de COMMIT y ROLLBACK.


## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

   **Datos de mi evidencia:** Grafo real (copia de las filas que pide la pregunta):

```text
TX-00030011-000002D0-CE1992F3-00000000         83     207     X        28269      91     181           X  14524
TX-0007000F-000002A5-CE1992F3-00000000         91     181     X        14524      83     207           X  28269
```
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100905Z_C02_diagnosticar.txt`
   **Explicación técnica:** La primera fila muestra a la sesión 207 con un TX en modo exclusivo X mientras 181 pide ese mismo recurso en X. La segunda fila invierte los papeles: 181 posee el otro TX en X y 207 lo solicita. Se forma un ciclo 207 → 181 → 207; ninguna puede seguir mientras conserve su bloqueo y espere el del otro.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

   **Datos de mi evidencia:** L1 ORA-00060, L2 OK; saldos antes de solucionar 1020/980, suma 2000. Después 0 ORA-00060, 2 OK, saldos 1010/990.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100902Z_C02_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100949Z_C02_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100956Z_C02_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100957Z_C02_observar.txt`
   **Explicación técnica:** Oracle detectó el ciclo y devolvió ORA-00060 a una de las sesiones, deshaciendo la sentencia afectada, no necesariamente toda su transacción. En la prueba el manejador ejecutó ROLLBACK y deshizo la transferencia completa de L1. Al bloquear ambas cuentas por ID ascendente antes de actualizar, las sesiones compiten por los recursos en el mismo orden y desaparece el ciclo de espera.


## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

   **Datos de mi evidencia:** SID 181 (bajas), SID 218 (cafetería), `enq: TX - row lock contention`, REQUEST S(4), objeto MOVIMIENTO; FK_MOV_CUENTA, ID_CUENTA.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101025Z_C03_diagnosticar.txt`
   **Explicación técnica:** El DELETE de la cuenta padre necesitaba comprobar que la clave no tiene referencias en MOVIMIENTO. Al faltar un índice por ID_CUENTA, la comprobación puede entrar en conflicto con cambios no confirmados en la tabla hija aunque correspondan a otra cuenta. Aquí se observa una espera TX con solicitud S(4) en 26ai y ROW_WAIT_OBJ# apunta a MOVIMIENTO, no a una fila que ambas operaciones pretendan modificar directamente.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

   **Datos de mi evidencia:** Antes: al menos 5 s esperando (medida en curso, no duración total). Después: `Elapsed: 00:00:00.00`. Creación del índice ONLINE: 0,97 s; 0 esperas TM/TX tras validar.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101022Z_C03_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101213Z_C03_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101222Z_C03_validar.txt`
   **Explicación técnica:** Cree el índice sobre la FK permitiendo localizar de forma eficiente los movimientos que referencian a la cuenta. Por eso el DELETE deja de depender de la transacción de cafetería. ONLINE reduce el impacto de la creación del índice porque permite DML concurrente durante gran parte de la operación.


## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

   **Datos de mi evidencia:** Cuenta 400: 1000 inicial, esperado 1300 y obtenido 1100. Llamadas I1/I2/I3 a 0,5/0,9/1,3 s; I1 finaliza a 1,5 s. Tras solucionar: 1300.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101246Z_C04_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101247Z_C04_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101548Z_C04_validar.txt`
   **Explicación técnica:** Secuencia compatible con el código y los resultados (reconstrucción lógica, no lecturas registradas): I1 lee 1000 → I2 lee 1000 → I3 lee 1000 → I1 escribe 1100 y confirma → I2 escribe 1100 y confirma → I3 escribe 1100 y confirma. Los tres calculan sobre una versión antigua del saldo y sobrescriben el resultado anterior. El saldo acaba en 1100 en vez de 1300, aunque los tres ingresos se ejecutan sin error.

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

   **Datos de mi evidencia:** Se usó SELECT FOR UPDATE en C04; 3 ingresos en 4 s, 0 errores. En INC-806 se aplicó UPDATE atómico.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101543Z_C04_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101548Z_C04_validar.txt`
   **Explicación técnica:** SELECT FOR UPDATE reserva la fila antes de leer y permite validar usando un valor que no cambiará por otra transacción, pero mantiene el bloqueo durante las validaciones. El UPDATE atómico suma directamente sobre el saldo disponible, reduciendo el tiempo de bloqueo si el cálculo no necesita leerlo antes. El control optimista comprueba una versión en el WHERE; evita mantener bloqueada la fila desde la lectura, pero requiere detectar cero filas modificadas y reintentar o avisar del conflicto.


## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

   **Datos de mi evidencia:** SID 218; MODULE L8-C09; ACTION cobros; STATUS INACTIVE 5 s; LOCKED_MODE RX(3), PAGO_PENDIENTE; DDL_LOCK_TIMEOUT=0.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101559Z_C09_diagnosticar.txt`
   **Explicación técnica:** La sesión de cobros había realizado DML sobre PAGO_PENDIENTE y conservaba un bloqueo TM de tipo RX. El ALTER TABLE necesitaba un bloqueo incompatible para modificar la estructura y DDL_LOCK_TIMEOUT=0 impedía esperar a que se liberara, por lo que falló con ORA-00054.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

   **Datos de mi evidencia:** SKIP LOCKED obtuvo pagos 3, 4, 5 y 6 (30, 40, 50, 60). DDL_LOCK_TIMEOUT=60; ALTER TABLE tardó 5,06 s. ESTADO VARCHAR2(12), 0 bloqueadas al final.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101614Z_C09_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101615Z_C09_validar.txt`
   **Explicación técnica:** NOWAIT intenta adquirir el bloqueo y falla inmediatamente si no puede. WAIT n permite esperar hasta n segundos; si no se libera a tiempo, devuelve un error. SKIP LOCKED omite las filas bloqueadas y devuelve las libres: así los cobradores concurrentes procesan pagos distintos. DDL_LOCK_TIMEOUT permitió que el ALTER TABLE esperara al DML anterior y finalizara al liberarse el bloqueo.


## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

   **Datos de mi evidencia:** 501/502/503: antes 1000/1000/0; después 900/1100/0. Comisión pendiente 1, importe 2 €. Tras el SAVEPOINT de prueba: 501=900 y 502=1000; transacción 6.15.748.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100012Z_C13_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100028Z_C13_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100208Z_C13_validar.txt`
   **Explicación técnica:** ROLLBACK TO deshizo solo las operaciones posteriores al punto de guardado, no todo el pago ni la transacción. Al colocar antes_comision después de los dos UPDATE del pago, el fallo de la comisión por saldo negativo no revierte la transferencia; se registra la comisión pendiente y el COMMIT posterior confirma el pago y ese registro. En la prueba intermedia de antes_destino solo se deshizo el abono a 502, quedando temporalmente el débito de 501 y una transacción abierta.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

   **Datos de mi evidencia:** S2 SID 62 seguía esperando al 182 a los 6,7 s; S3 obtuvo 502 a los 7,1 s; S2 avanzó a los 10,9 s. CUENTA: TM RX(3). SHARE NOWAIT ORA-00054; ROW SHARE adquirido.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T100028Z_C13_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100209Z_C13_observar.txt`
   **Explicación técnica:** ROLLBACK TO libera bloqueos adquiridos después del savepoint, por lo que una sesión nueva pudo reservar la fila 502. La sesión S2 que ya esperaba estaba esperando al TX de S1 y no avanzó hasta su finalización. El UPDATE daba a CUENTA el bloqueo TM RX(3), compatible con ROW SHARE (2) pero no con SHARE (4); por ello SHARE NOWAIT falló y ROW SHARE se obtuvo.


## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

   **Datos de mi evidencia:** READ COMMITTED: DIFERENCIA=500. SERIALIZABLE: DIFERENCIA=0. READ ONLY: validación diferencia=0; saldo cuenta 1=1500.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101623Z_C14_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101628Z_C14_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101635Z_C14_validar.txt`
   **Explicación técnica:** READ COMMITTED da una imagen consistente a cada sentencia, no a todo el conjunto de consultas. Entre los dos SELECT del informe se confirmó una operación de 500 y cada uno vio un momento distinto, dando una diferencia aparente. SERIALIZABLE y READ ONLY mantienen una imagen coherente de la transacción; las dos consultas comparan los mismos datos aunque otra sesión confirme cambios entre ellas.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

   **Datos de mi evidencia:** UPDATE en READ ONLY: ORA-01456. UNDOTBS1 y UNDO_RETENTION=900 en diagnóstico.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T101628Z_C14_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101637Z_C14_observar.txt`
   **Explicación técnica:** READ ONLY no admite UPDATE, por eso aparece ORA-01456. Una transacción de lectura larga puede necesitar versiones anteriores de las filas para mantener la misma imagen. Si el undo requerido se reutiliza antes de que termine el informe, puede aparecer ORA-01555. No bloquea necesariamente a los escritores, pero incrementa el tiempo durante el que se necesitan esas versiones.


## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

   **Datos de mi evidencia:** UNDO_L8 10 MB, AUTOEXTENSIBLE=NO, UNDO_RETENTION=900 s. Informe falló tras 1 fila en 20,26 s de duración (marca 21,0 s); lotes 3,02 s. V$UNDOSTAT franja 10:23–10:30: MAXQUERYLEN=0, SSOLDERRCNT=1, NOSPACEERRCNT=0, UNDOBLKS=6467. El cero es la medida real de esa muestra. Solución: 200 MB, AUTOEXTENSIBLE=YES, 1800 s; 200000 filas leídas al validar.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103014Z_C05_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103037Z_C05_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103041Z_C05_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103103Z_C05_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103129Z_C05_validar.txt`
   **Explicación técnica:** MAXQUERYLEN representa la duración máxima de consulta registrada en el intervalo de V$UNDOSTAT; la muestra obtenida aquí vale cero y no demuestra que el informe durase cero. SSOLDERRCNT=1 sí registra un error snapshot too old. Las escrituras generaron undo suficiente como para reutilizar las versiones antiguas en el tablespace pequeño; con más espacio y retención, la lectura completó las 200000 filas.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

   **Datos de mi evidencia:** ORA-01555 en sesión informe; los lotes sí terminan. Retención inicial 900 s, tamaño fijo 10 MB.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103037Z_C05_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103041Z_C05_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103134Z_C05_observar.txt`
   **Explicación técnica:** El informe lector necesita imágenes antiguas para reconstruir los datos al SCN de su consulta. Los lotes escritores generan undo y, cuando hay presión de espacio, pueden causar la reutilización del undo que el lector necesita. RETENTION GUARANTEE protege el undo no expirado incluso si hay presión de espacio, pero puede hacer fallar nuevas escrituras por falta de espacio (ORA-30036). Por eso retención y capacidad deben dimensionarse juntas.


## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

   **Datos de mi evidencia:** Fallo: UNDO_L8=10 MB, AUTOEXTENSIBLE=NO, ORA-30036 a los 1,36 s. NOSPACEERRCNT=1. Al repetir la carga completa tras ampliar el undo: USED_UBLK=5651, 44,1 MB, 200000 filas; UNDO_L8=200 MB, AUTOEXTENSIBLE=YES.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103138Z_C06_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103143Z_C06_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103146Z_C06_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103201Z_C06_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103210Z_C06_validar.txt`
   **Explicación técnica:** En la primera ejecución el undo de 10 MB no pudo alojar las modificaciones de la sentencia y se produjo ORA-30036. USED_UBLK=5651 bloques se observó en la repetición exitosa, no antes del fallo: equivale aproximadamente a 44,1 MiB con bloques de 8 KiB. Aumentar el tamaño y permitir crecimiento hizo posible completar la carga sin quedarse sin espacio.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

   **Datos de mi evidencia:** Carga de 200000 filas en una sentencia; fallo revertido, después OK con undo ampliado.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103143Z_C06_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103210Z_C06_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103214Z_C06_observar.txt`
   **Explicación técnica:** Dividir en lotes y confirmar cada lote reduce el undo activo necesario por transacción, pero rompe la atomicidad del conjunto: los lotes confirmados permanecen aunque un lote posterior falle. Es una opción para cargas en las que se admite progreso parcial, con control de qué filas se importaron, reinicio seguro e idempotencia. No sería apropiada si las 200000 filas tienen que ser una operación indivisible.


## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

   **Datos de mi evidencia:** Cuenta 1=1111 (confirmada); cuenta 2=1000 (2222 no confirmada). FREEPDB1 READWRITE. Alert log:

```text
10:33:41 Started redo application at
10:33:42 Completed redo application of 57.55MB
10:33:42 Completed crash recovery at
```
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103310Z_C12_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103349Z_C12_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103355Z_C12_validar.txt`
   **Explicación técnica:** El COMMIT de la cuenta 1 dejó durable su modificación (1111), almacenando el redo necesario para recuperarla. La cuenta 2 se modificó a 2222 sin confirmar y debía quedar en 1000 después de la caída. El alert log muestra la aplicación de redo y el fin de la recuperación; las comprobaciones de los saldos demuestran que se mantuvieron durabilidad y atomicidad.

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

   **Datos de mi evidencia:** Mismo contenedor d3d7ea2d28a4 y DBID 1509902213, nuevo arranque 10:33:37 UTC; recuperación automática completada tras STARTUP, sin restaurar archivos.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103315Z_C12_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103349Z_C12_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103358Z_C12_observar.txt`
   **Explicación técnica:** Tras STARTUP, Oracle usa el redo online para rehacer los cambios desde el checkpoint, incluidas modificaciones todavía no confirmadas. Después aplica undo para deshacer las transacciones pendientes; parte de ello puede continuar después de abrir la base. No se restauró ninguna copia porque los archivos de datos, control y redo seguían disponibles: fue una recuperación de instancia, no una recuperación de medios.


## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

   **Datos de mi evidencia:** SCN 9477726; movimientos cuenta 77: 20 antes, 0 tras DELETE confirmado, 20 AS OF SCN, 20 recuperados. UNDO_RETENTION=900 s (objetivo, no garantía exacta).
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103802Z_C15_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103806Z_C15_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103813Z_C15_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103824Z_C15_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103828Z_C15_validar.txt`
   **Explicación técnica:** Una vez confirmado el DELETE, ROLLBACK ya no puede deshacer esa transacción. AS OF SCN reconstruye el estado previo al borrado utilizando versiones mantenidas en undo, permitiendo leer y reinsertar las 20 filas. Es posible mientras el undo necesario siga disponible; los 900 segundos son un objetivo de retención sin garantía absoluta si falta espacio.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

   **Datos de mi evidencia:** TEMP_UNDO_ENABLED=FALSE: 124776 bytes; TRUE: 280 bytes. UNDOTBS1 OFFLINE (10 segmentos), UNDO_L8B ONLINE (10 segmentos) al cambiar; al final se vuelve a UNDOTBS1 y se borra UNDO_L8B.
   **Fuentes:** `docs/bitacora/lab8/evidencia/casos/20261221T103813Z_C15_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103828Z_C15_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103831Z_C15_observar.txt`
   **Explicación técnica:** Con TEMP_UNDO_ENABLED=TRUE, las modificaciones de las tablas temporales usan undo temporal en vez del undo permanente, reduciendo mucho el redo generado. Tras cambiar al nuevo tablespace, las nuevas transacciones usan sus segmentos ONLINE. Los segmentos del anterior pueden conservar transacciones pendientes hasta que finalicen; antes de eliminar el tablespace anterior hay que confirmar que ya no mantiene undo activo necesario.


## Parte D · Incidente 1 · INC-806
- **Síntoma (con números):** cuenta 416; saldo de partida 1000, tres ingresos de 100; observado 1200, esperado 1300.
  Fuente: `docs/bitacora/lab8/evidencia/incidentes/20261221T104205Z_INC-806_verificar.txt`.
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado D; `incidente8 INC-806 romper`, `pistas`, `verificar`; `t8 bloqueos` (árbol vacío), `DBA_SOURCE` para INGRESAR. **Explicación técnica:** El primer verificador demostró que faltaban 100 € de los 300 ingresados. El árbol de bloqueos no mostraba esperas en ese momento; esto no excluye bloqueos breves durante las actualizaciones, pero orientó el diagnóstico hacia un problema de lógica. DBA_SOURCE permitió identificar la lectura previa y la escritura de un saldo absoluto.
- **Causa raíz:** patrón SELECT saldo, pausa, UPDATE mediante v_saldo. **Explicación técnica:** INGRESAR leía el saldo en v_saldo y dejaba un intervalo de validación antes del UPDATE. Otra sesión podía confirmar un ingreso en ese intervalo; la escritura posterior usaba el valor leído anteriormente y pisaba ese ingreso. Es una actualización perdida, sin que necesariamente aparezca un error de Oracle.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE PROCEDURE u8.ingresar ...` (fragmento completo en la declaración IA); cambio de `SET saldo = v_saldo + p_importe` a `SET saldo = saldo + p_importe`, manteniendo el retraso y COMMIT. **Explicación técnica:** El incremento se calcula dentro del UPDATE sobre el propio saldo de la fila. Oracle serializa las modificaciones concurrentes de esa fila y cada incremento se aplica al saldo actualizado. Conserva la pausa de validación fuera del bloqueo de escritura; se acepta una breve espera entre escritores. Si las validaciones dependen del saldo leído, haría falta protegerlas o comprobar una versión.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261221T104539Z_INC-806_verificar.txt`: 1300, OK.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** **Explicación técnica:** Prevención propuesta: evitar lecturas y escrituras de valores absolutos cuando el cambio pueda expresarse como incremento atómico, y añadir pruebas de ingresos simultáneos que comprueben el saldo total. Se acepta la espera breve del UPDATE sobre una misma fila para preservar el resultado correcto.

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):** segmento vetado PREMIUM; la vista devuelve 0 clientes, esperados 1200; lista contiene 1 NULL. Fuente: `docs/bitacora/lab8/evidencia/incidentes/20261221T122329Z_INC-808_verificar.txt`.
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado D; `incidente8 INC-808 romper`, `pistas`, `verificar`; SELECT de SEGMENTO_VETADO y consulta a DBA_VIEWS. **Explicación técnica:** La fase romper dejó la vista vacía y verificar mostró 0 frente a 1200. La consulta agrupada mostró PREMIUM y un NULL en la lista de vetados. DBA_VIEWS permitió comprobar que la vista filtraba con NOT IN, lo que conectó el resultado vacío con la presencia del NULL.
- **Causa raíz:** NOT IN con lista que contiene NULL. **Explicación técnica:** NOT IN equivale a comprobar que el segmento es distinto de todos los elementos. Una comparación con NULL da UNKNOWN, no TRUE. Un segmento no vetado no consigue una condición TRUE si la lista incluye NULL; el WHERE solo conserva filas TRUE. PREMIUM no pasa por ser un segmento explícitamente vetado.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE VIEW u8.v_campana ...` (fragmento completo en declaración IA); `c.segmento IS NOT NULL AND NOT EXISTS (...)`. **Explicación técnica:** NOT EXISTS descarta solo los clientes para los que existe una fila vetada con segmento igual. El NULL de la lista no coincide mediante igualdad, por lo que no invalida otros segmentos. IS NOT NULL excluye expresamente a los clientes sin segmento, cumpliendo la condición de Marketing sin borrar su NULL.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261221T122458Z_INC-808_verificar.txt`: 1200 clientes, 1 NULL, OK.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** **Explicación técnica:** Prevención propuesta: probar la vista con segmentos permitidos, vetados y NULL en ambas tablas, manteniendo explícita la regla del negocio. Se añade una condición de exclusión y una subconsulta correlacionada; se puede revisar el plan e indexar el segmento si el volumen lo requiere.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El caso que más relaciono con el desarrollo de aplicaciones es el C04, el de la actualización perdida. Antes no tenía tan en cuenta que varios usuarios pudieran modificar un mismo dato al mismo tiempo. Ahora intentaría utilizar actualizaciones atómicas o controlar los bloqueos cuando sea necesario, además de realizar pruebas con varios usuarios simultáneos para detectar estos problemas.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

