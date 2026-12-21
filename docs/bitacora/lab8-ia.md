He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E016


## Entrada 1
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Empezamos con la ultima practica
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte A, continuidad
- **Propósito (para qué lo necesitaba):** Recuperar el contexto anterior y el método de trabajo.
- **Qué hace (explicación técnica personal):** Consulta de contexto, sin código ejecutable. Sirvió para identificar el método de trabajo, la asignatura y los pasos que convenía mantener antes de empezar.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 2
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
venga vamos a empezar
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cd ~/oracle-database-lab
git status
git tag -l lab7-final
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
grep '^ESTUDIANTE=' config/.env
df -h ~
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, comprobación inicial
- **Propósito (para qué lo necesitaba):** Comprobar el punto de partida del Lab 7 y el entorno antes de modificarlo.
- **Qué hace (explicación técnica personal):** cd sitúa la terminal en el repositorio. git status muestra la rama y sus modificaciones; git tag -l comprueba la etiqueta del laboratorio anterior. docker ps -a muestra incluso contenedores detenidos. grep extrae solo el identificador de alumno del .env y df comprueba el espacio disponible. Son comprobaciones de lectura.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Salida real en la primera captura compartida en chat; no se generó spool con cabecera.

## Entrada 3
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
aqui tienes, una cosa temas capturas en este laboratorio como lo hacemso ahce falta evidencias, se guardan solas, te puedo pasar el resultado en texto o decirte ya esta si no necesitas revsiarlo?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
docker start oralab-26ai
docker ps
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, evidencias y arranque
- **Propósito (para qué lo necesitaba):** Aclarar evidencias automáticas y arrancar el contenedor existente.
- **Qué hace (explicación técnica personal):** docker start inicia el contenedor existente sin recrearlo ni borrar datos. docker ps muestra su estado, incluido el healthcheck. Se aclaró que caso8 e incidente8 guardan evidencias en el propio repositorio y no se necesita fotografiar toda la terminal.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Captura inicial y salida de docker ps compartida en chat (healthy); no spool del kit.

## Entrada 4
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
PENDIENTE_PROMPT_LITERAL: copia íntegramente el mensaje original que empieza por: CONTAINER ID   IMAGE
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cp /mnt/c/Users/*/Downloads/P2_Lab8_v1.0_Estudiante.zip ~/
cd ~
unzip -o P2_Lab8_v1.0_Estudiante.zip -d ~/lab8-entrega
ls ~/lab8-entrega
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, preparar kit
- **Propósito (para qué lo necesitaba):** Copiar el ZIP oficial a Ubuntu y extraerlo.
- **Qué hace (explicación técnica personal):** cp copia el ZIP de Windows al HOME de Ubuntu. unzip -o lo extrae en un directorio de trabajo separado, permitiendo sustituir archivos de esa extracción. ls comprueba el contenido antes de incorporar el kit.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Confirmación del alumno y posterior ls del kit dentro del repositorio; no spool del kit.

## Entrada 5
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
ya esta
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte A, creación del Issue
- **Propósito (para qué lo necesitaba):** Organizar el trabajo del Lab 8 en GitHub.
- **Qué hace (explicación técnica personal):** Consulta de confirmación de la fase anterior y organización del siguiente paso. No se precisa otro código ni evidencia de base de datos para esa intervención.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 6
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Donde esta el issue?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte A, Issue #13
- **Propósito (para qué lo necesitaba):** Preparar el título y criterios administrativos del Issue.
- **Qué hace (explicación técnica personal):** El issue de GitHub identifica la tarea y su alcance; el número 13 se utiliza en la rama y los mensajes de commit. Esta ayuda es administrativa y no modifica Oracle.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 7
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
#13
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cd ~/oracle-database-lab
git switch main && git pull --ff-only &&
git switch -c conc/13-concurrencia &&
cp -r ~/lab8-entrega/repo-kit/. .

ls scripts/t8 scripts/lab8
git status --short --branch
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, rama y kit
- **Propósito (para qué lo necesitaba):** Adaptar la rama a la numeración real de GitHub.
- **Qué hace (explicación técnica personal):** Se cambia a main, se actualiza sin permitir un merge automático y se crea una rama de trabajo a partir de ese estado. cp -r incorpora el contenido del kit. ls y git status permiten revisar los nuevos directorios y los archivos modificados.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Salida de ls y git status compartida en chat; rama conc/13-concurrencia.

## Entrada 8
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
 scripts/lab8: 09-verificacion-final.sh
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
bash scripts/t8/instalar.sh
source ~/.bashrc
type caso8 t8 incidente8
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, instalar
- **Propósito (para qué lo necesitaba):** Ejecutar comandos del kit oficial y verificar sus alias.
- **Qué hace (explicación técnica personal):** El instalador configura el entorno y comprueba Docker, Oracle, el identificador y los alias. source recarga la configuración de Bash, y type comprueba que los tres alias apuntan a los scripts del repositorio.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Salida real con todos los OK y aviso esperado de U8 no creado, compartida en chat.

## Entrada 9
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
esta todo ok

== 1 · Docker
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
bash scripts/ops/backup-estado.sh lab8-inicio
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, backup
- **Propósito (para qué lo necesitaba):** Guardar el estado inicial con el script heredado del Lab 7.
- **Qué hace (explicación técnica personal):** backup-estado.sh crea una copia consistente de la instancia: parada limpia antes de copiar el volumen, manifiesto y sumas de comprobación, y posterior arranque. La etiqueta lab8-inicio permite identificar ese punto de retorno.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Captura de copia terminada; backups/20261221T092851Z_lab8-inicio (1,6 GB). No subir backups.

## Entrada 10
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
captura adjunta image(2).webp. 
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 --preparar
caso8 --lista
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, banco U8
- **Propósito (para qué lo necesitaba):** Crear el banco de práctica mediante el kit del profesor.
- **Qué hace (explicación técnica personal):** --preparar crea y rellena el banco de pruebas U8. --lista muestra los casos, sus fases y los que son evaluables, marcados con estrella. Permite distinguir el mínimo obligatorio de los ejercicios opcionales.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T093659Z_00_preparar.txt`

## Entrada 11
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
captura adjunta image(3).webp. )
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
tail -n 5 scripts/t8/salidas/00_preparar.txt
cp docs/plantillas/IA.md docs/bitacora/lab8-ia.md
cp docs/plantillas/lab8-respuestas.md docs/bitacora/lab8-respuestas.md
sed -i 's/E0NN/E016/g' docs/bitacora/lab8-*.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, plantillas
- **Propósito (para qué lo necesitaba):** Crear plantillas con identificación E016.
- **Qué hace (explicación técnica personal):** tail muestra las últimas líneas de preparación. cp crea las dos bitácoras a partir de sus plantillas y sed reemplaza el marcador E0NN por E016 en los documentos del laboratorio.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Archivos de plantilla y confirmación de alumno; no spool.

## Entrada 12
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
ya esta podemos continuar
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cd ~/oracle-database-lab
git status --short
git diff --stat
git check-ignore -v config/.env backups/ scripts/t8/salidas/
ls -d .claude CLAUDE.md AGENTS.md .cursor 2>/dev/null || echo "Sin archivos de agente"
sed -i '/^No he usado IA\.$/d' docs/bitacora/lab8-ia.md
code docs/bitacora/lab8-ia.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, comprobar Git y declaración
- **Propósito (para qué lo necesitaba):** Verificar exclusiones de Git y dejar preparada la declaración.
- **Qué hace (explicación técnica personal):** git status y git diff --stat muestran cambios sin aplicarlos. git check-ignore comprueba que los ficheros privados, backups y salidas temporales no se incluyan en Git. ls busca archivos de agentes, sed retira la declaración de no uso de IA que no sería correcta, y code abre la bitácora para revisarla.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Salida de comprobación en image(4).webp; no se incluyeron archivos de agente ni datos privados.

## Entrada 13
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
captura adjunta image(4).webp.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
git add .gitignore config/.env.example \
  docs/plantillas/IA.md \
  docs/plantillas/lab8-respuestas.md \
  docs/bitacora/lab8-ia.md \
  docs/bitacora/lab8-respuestas.md \
  docs/bitacora/lab8/ \
  scripts/ops/autoria.py \
  scripts/t8/ scripts/lab8/

git diff --cached --stat | tail -n 10
git commit -m "chore(conc): add Lab 8 kit" -m "Refs #13"
git status --short --branch
```
- **Dónde lo usé (parte, script o pregunta):** Parte A, commit
- **Propósito (para qué lo necesitaba):** Seleccionar únicamente los archivos del Lab 8 para el primer commit.
- **Qué hace (explicación técnica personal):** git add selecciona de forma explícita los archivos del kit y las bitácoras, dejando fuera la migración V000 no relacionada. git diff --cached --stat permite revisar qué se ha preparado; git commit registra esa selección con un mensaje vinculado al issue 13. git status comprueba el estado final. La ejecución del commit fue personal.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Commit realizado personalmente; image(5).webp. La migración V000 no se incluyó.

## Entrada 14
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
tenemos que revisar lo de las declaraciones
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Documentación, política IA
- **Propósito (para qué lo necesitaba):** Aclarar cómo preparar la documentación respetando autoría.
- **Qué hace (explicación técnica personal):** Organización de las explicaciones y declaraciones de IA; no hay código ejecutable. Se distinguió entre datos técnicos comprobados y la explicación que debe atribuirse de forma honesta.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 15
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
hay que redactar el uso de ia
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Documentación, declaración IA
- **Propósito (para qué lo necesitaba):** Solicitar ayuda para organizar la declaración; se facilitó un ejemplo de estructura.
- **Qué hace (explicación técnica personal):** Consulta sobre ayuda de redacción y estructura documental. No ejecuta comandos; ayuda a organizar los apartados de autoría y las explicaciones de los resultados.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 16
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Vamos a completar lo que queda del laboratorio y dejamos para el final la declaracion y evidencias
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Plan de entrega
- **Propósito (para qué lo necesitaba):** Acordar completar la documentación al final con las evidencias reales.
- **Qué hace (explicación técnica personal):** Se planificó realizar las pruebas antes de cerrar las bitácoras, para poder redactar a partir de números y archivos reales, sin anticipar resultados.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 17
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
captura adjunta image(5).webp. 
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
docker exec -it oralab-26ai sqlplus / as sysdba
# En SQL*Plus:
ALTER SESSION SET CONTAINER = FREEPDB1;
# En Ubuntu:
caso8 C13 provocar
caso8 C13 entender
caso8 C13 diagnosticar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C13
- **Propósito (para qué lo necesitaba):** Iniciar caso C13 y preparar las dos sesiones de trabajo.
- **Qué hace (explicación técnica personal):** docker exec abre SQL*Plus como administrador en el contenedor; ALTER SESSION selecciona FREEPDB1. Las primeras tres fases de C13 provocan el fallo de la comisión, muestran su efecto sobre el pago y permiten examinar SAVEPOINT y los bloqueos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100010Z_C13_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100012Z_C13_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100028Z_C13_diagnosticar.txt`

## Entrada 18
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C13 ★ · El pago se pierde por una comisión (salidas provocar, entender, diagnosticar)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C13 solucionar
caso8 C13 validar
caso8 C13 observar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C13
- **Propósito (para qué lo necesitaba):** Interpretar diagnóstico y seguir con fases del kit.
- **Qué hace (explicación técnica personal):** Las fases restantes de C13 sustituyen el procedimiento por una versión con SAVEPOINT, comprueban los tres saldos y el registro de comisión pendiente, y muestran las observaciones finales.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100205Z_C13_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100208Z_C13_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100209Z_C13_observar.txt`

## Entrada 19
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C13 ★ · El pago se pierde por una comisión (salidas solucionar, validar, observar)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C01 provocar
caso8 C01 entender
caso8 C01 diagnosticar
t8 bloqueos
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C01
- **Propósito (para qué lo necesitaba):** Orientar comprobaciones de una sesión bloqueadora.
- **Qué hace (explicación técnica personal):** C01 crea una sesión abandonada y tres que esperan; entender reproduce la espera de la aplicación y diagnosticar muestra el bloqueador y su recurso. t8 bloqueos presenta el árbol de sesiones para identificar la raíz.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100426Z_C01_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100433Z_C01_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100434Z_C01_diagnosticar.txt`; árbol t8 en chat, sin archivo independiente.

## Entrada 20
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C01 ★ · La transferencia de Ana no termina (diagnóstico y árbol)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C01 solucionar
caso8 C01 validar
caso8 C01 observar
caso8 C02 provocar
caso8 C02 entender
caso8 C02 diagnosticar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C01/C02
- **Propósito (para qué lo necesitaba):** Interpretar el bloqueador y continuar con el guion.
- **Qué hace (explicación técnica personal):** Se termina el bloqueador de C01, se comprueban los saldos y la prevención y se restaura el entorno de prueba. A continuación las primeras fases de C02 reproducen el interbloqueo, muestran su impacto y consultan la traza.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100811Z_C01_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100812Z_C01_observar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100905Z_C02_diagnosticar.txt`

## Entrada 21
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C01 ★ · La transferencia de Ana no termina (solucionar, validar y observar)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C02 provocar
caso8 C02 entender
caso8 C02 diagnosticar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C02
- **Propósito (para qué lo necesitaba):** Confirmar C01 y recordar el siguiente bloque de C02.
- **Qué hace (explicación técnica personal):** Las primeras fases del segundo caso simulan transferencias cruzadas, recogen el ORA-00060 y muestran qué sesiones poseían y solicitaban cada bloqueo. La salida permite localizar la causa en el orden de adquisición.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100901Z_C02_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100902Z_C02_entender.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T100905Z_C02_diagnosticar.txt`

## Entrada 22
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C02 ★ · El lote nocturno falla con ORA-00060 (provocar, entender, diagnosticar)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C02 solucionar
caso8 C02 validar
caso8 C02 observar
caso8 C03 provocar
caso8 C03 entender
caso8 C03 diagnosticar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C02/C03
- **Propósito (para qué lo necesitaba):** Leer grafo de interbloqueo y orientar fases del guion.
- **Qué hace (explicación técnica personal):** La segunda mitad de C02 introduce el orden fijo de bloqueo, repite el lote y observa su estado final. Las tres primeras fases de C03 provocan el conflicto con la FK sin índice y permiten revisar V$SESSION, V$LOCK y los índices de las columnas referenciadas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T100956Z_C02_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101025Z_C03_diagnosticar.txt`

## Entrada 23
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Caso C02 ★ · El lote nocturno falla con ORA-00060 (solución C02 y diagnóstico C03)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C03 solucionar
caso8 C03 validar
caso8 C03 observar
caso8 C04 provocar
caso8 C04 entender
caso8 C04 diagnosticar
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C03/C04
- **Propósito (para qué lo necesitaba):** Interpretar FK no indexada y continuar con actualización perdida.
- **Qué hace (explicación técnica personal):** C03 crea el índice de la FK y comprueba que la baja ya no espera. C04 reproduce tres ingresos que escriben un saldo calculado a partir de una lectura previa y permite identificar el patrón de actualización perdida.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T101222Z_C03_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101247Z_C04_diagnosticar.txt`

## Entrada 24
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
cuantos casos hay?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Partes B–D
- **Propósito (para qué lo necesitaba):** Aclarar alcance: 11 casos obligatorios y 2 incidentes.
- **Qué hace (explicación técnica personal):** Consulta de alcance, sin comandos: hay once casos con estrella y dos incidencias individuales, además de la documentación y verificación final. Los otros cuatro casos son opcionales.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 25
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Me lo indicas en lista
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte B, método
- **Propósito (para qué lo necesitaba):** Consultar posibilidad de agrupar comandos conservando diagnóstico y planteamiento previo.
- **Qué hace (explicación técnica personal):** Consulta sobre ejecutar en bloques para ahorrar tiempo. Se acordó conservar el análisis entre las fases de diagnóstico y solución y comprobar las validaciones antes de seguir.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 26
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Que hago con el comando de antes
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
grep -E '^(OK|FALLO)' scripts/t8/salidas/C03_validar.txt
tail -n 40 scripts/t8/salidas/C04_diagnosticar.txt
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C03/C04
- **Propósito (para qué lo necesitaba):** Leer salidas existentes en lugar de repetir fases.
- **Qué hace (explicación técnica personal):** grep filtra los resultados OK y FALLO del validador de C03; tail muestra la parte final del diagnóstico de C04. Son consultas a salidas ya existentes y no vuelven a provocar bloqueos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T101222Z_C03_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101247Z_C04_diagnosticar.txt`

## Entrada 27
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
OK    índice que empieza por MOVIMIENTO.ID_CUENTA (1)
OK    el DELETE de la cuenta sin hijos termina al instante con un INSERT abierto en la hija
OK    sesiones esperando un bloqueo TM o TX (0)
------------
           0

1 row selected.

SYS@FREE> SELECT COUNT(*) AS errores_alert_10min FROM v$diag_alert_ext
  2  WHERE  originating_timestamp > SYSTIMESTAMP - INTERVAL '10' MINUTE AND message_text LIKE '%ORA-%';

ERRORES_ALERT_10MIN
-------------------
                  8

1 row selected.

SYS@FREE> -- 2) el patrón: leer (SELECT sin FOR UPDATE), calcular fuera y escribir un valor ABSOLUTO
SYS@FREE> SELECT line, RTRIM(text, CHR(10)) AS text FROM dba_source WHERE owner = 'U8' AND name = 'L8_INGRESAR' ORDER BY line;

      LINE TEXT
---------- ----------------------------------------------------------------------------------------------------
         1 PROCEDURE    l8_ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
         2   v_saldo NUMBER;
         3 BEGIN
         4   SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta; -- 1) leer
         5   DBMS_SESSION.SLEEP(1); -- 2) antifraude
         6   UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta; -- 3) escribir
         7   COMMIT;
         8 END;

8 rows selected.

SYS@FREE> -- 3) ORA_ROWSCN: el último cambio confirmado de la fila (el ingreso que «ganó»)
SYS@FREE> SELECT id_cuenta, saldo, ORA_ROWSCN, SCN_TO_TIMESTAMP(ORA_ROWSCN) AS cambiado FROM u8.cuenta WHERE id_cuenta = 400;

 ID_CUENTA      SALDO ORA_ROWSCN CAMBIADO
---------- ---------- ---------- -----------------------
       400       1100    8469819 2026-12-21 10:12:43.000

1 row selected.

SYS@FREE> Disconnected from Oracle AI Database 26ai Free Release 23.26.3.0.0 - Develop, Learn, and Run for Free
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
for caso in C04 C09 C14; do
    if [ "$caso" != "C04" ]; then
        caso8 "$caso" provocar
        caso8 "$caso" entender
        caso8 "$caso" diagnosticar
    fi

    read -r -p "Revisa el diagnóstico y plantea tu solución para $caso. Pulsa Intro para continuar..."

    caso8 "$caso" solucionar
    caso8 "$caso" validar

    if grep -q '^FALLO' "scripts/t8/salidas/${caso}_validar.txt" || ! grep -q '^OK' "scripts/t8/salidas/${caso}_validar.txt"; then
        echo "Revisar fallo en $caso"
        break
    fi

    caso8 "$caso" observar
    echo "COMPLETADO: $caso"
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, C04/C09/C14
- **Propósito (para qué lo necesitaba):** Agrupar fases con pausa y comprobación automática de validación.
- **Qué hace (explicación técnica personal):** El for recorre C04, C09 y C14. Para C04 omite las tres primeras fases porque ya estaban ejecutadas; para los demás casos las inicia. read detiene el bucle para revisar el diagnóstico. Después aplica solucionar y validar. grep comprueba que no aparezcan FALLO y que exista al menos un OK; break detiene la secuencia ante un problema. observar cierra cada caso y echo informa del progreso.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T101548Z_C04_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101615Z_C09_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T101635Z_C14_validar.txt`

## Entrada 28
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
completado C14
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
grep -H -E '^(OK|FALLO)' scripts/t8/salidas/{C13,C01,C02,C03,C04,C09,C14}_validar.txt
git add docs/bitacora/lab8/evidencia/ \
  docs/bitacora/lab8-respuestas.md \
  docs/bitacora/lab8-ia.md
git commit -m "conc(t8): Part B - C13, C01-C04, C09 and C14 with evidence" -m "Refs #13"
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, commit
- **Propósito (para qué lo necesitaba):** Comprobar todas las validaciones y guardar evidencias.
- **Qué hace (explicación técnica personal):** grep -H muestra resultados de los siete validadores junto con el nombre de archivo. git add selecciona las evidencias y bitácoras y el commit personal registra el avance de la Parte B con el issue correspondiente.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** Resultados y commit personal Parte B; image(6).webp.

## Entrada 29
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
image(6).webp.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
for caso in C05 C06; do
    caso8 "$caso" provocar
    caso8 "$caso" entender
    caso8 "$caso" diagnosticar

    read -r -p "Revisa el diagnóstico de $caso y plantea tu solución. Pulsa Intro..."

    caso8 "$caso" solucionar
    caso8 "$caso" validar

    if grep -q '^FALLO' "scripts/t8/salidas/${caso}_validar.txt" || ! grep -q '^OK' "scripts/t8/salidas/${caso}_validar.txt"; then
        echo "Revisar fallo en $caso"
        break
    fi

    caso8 "$caso" observar
    echo "COMPLETADO: $caso"
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, C05/C06
- **Propósito (para qué lo necesitaba):** Agrupar casos del undo conservando pausa y validación.
- **Qué hace (explicación técnica personal):** El for recorre C05 y C06, prepara y diagnostica cada caso, y read permite revisar la causa antes de resolver. El validador se comprueba mediante grep, deteniendo el bucle si aparece FALLO o falta OK. observar deja el caso cerrado antes de pasar al siguiente, evitando el arrastre de configuraciones de undo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T103129Z_C05_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103210Z_C06_validar.txt`

## Entrada 30
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
ya esta
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C12 provocar
caso8 C12 entender
caso8 C12 diagnosticar
caso8 C12 solucionar
caso8 C12 validar
caso8 C12 observar
docker ps --filter name=oralab-26ai
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, C12
- **Propósito (para qué lo necesitaba):** Orientar la caída controlada y la recuperación con el kit.
- **Qué hace (explicación técnica personal):** El kit de C12 reproduce una caída controlada de la instancia con SHUTDOWN ABORT, diagnostica la situación y arranca Oracle para que ejecute su recuperación automática. validar comprueba la apertura y los valores confirmados y pendientes; observar muestra las métricas y restaura los datos de trabajo. docker ps verifica que el contenedor continúa healthy.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T103310Z_C12_provocar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103349Z_C12_solucionar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103355Z_C12_validar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103358Z_C12_observar.txt`

## Entrada 31
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== Caso C12 ★ · La base se cae con SHUTDOWN ABORT (arranque, validar, observar y docker ps)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 C15 provocar
caso8 C15 entender
caso8 C15 diagnosticar
caso8 C15 solucionar
caso8 C15 validar
caso8 C15 observar
git add docs/bitacora/lab8/evidencia/ \
  docs/bitacora/lab8-respuestas.md \
  docs/bitacora/lab8-ia.md
git commit -m "conc(t8): Part C - C05, C06, C12 and C15 with evidence" -m "Refs #13"
incidente8 --mios
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, C15
- **Propósito (para qué lo necesitaba):** Interpretar recuperación, orientar flashback y cierre Parte C.
- **Qué hace (explicación técnica personal):** Las seis fases de C15 prueban AS OF SCN, la recuperación de filas, undo temporal y cambio de tablespace. Se seleccionan evidencias y bitácoras para el commit personal de Parte C; incidente8 --mios muestra los incidentes asignados por el código E016.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261221T103813Z_C15_diagnosticar.txt`; `docs/bitacora/lab8/evidencia/casos/20261221T103828Z_C15_validar.txt`; commit ea3fe3b.

## Entrada 32
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
[conc/13-concurrencia ea3fe3b] conc(t8): Part C (incluye incidentes asignados)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
incidente8 INC-806 romper
incidente8 INC-806 pistas
incidente8 INC-806 verificar
t8 bloqueos
# En Ubuntu, segunda terminal:
docker exec -it oralab-26ai sqlplus / as sysdba
# En SQL*Plus:
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT line, text
FROM dba_source
WHERE owner = 'U8' AND name = 'INGRESAR'
ORDER BY line;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-806
- **Propósito (para qué lo necesitaba):** Diagnosticar actualización perdida con herramientas y código de producción.
- **Qué hace (explicación técnica personal):** romper reproduce el problema de la cuenta 416; pistas muestra el ticket y verificar confirma el saldo incorrecto. t8 bloqueos comprueba el árbol actual. docker exec y ALTER SESSION permiten consultar FREEPDB1 como administrador. DBA_SOURCE devuelve las líneas de INGRESAR ordenadas para identificar el cálculo del saldo a partir de una lectura antigua.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261221T104159Z_INC-806_romper.txt`; `docs/bitacora/lab8/evidencia/incidentes/20261221T104205Z_INC-806_verificar.txt`; salida DBA_SOURCE en chat, no spool independiente.

## Entrada 33
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== INC-806 · romper · alumno E016 · semilla 16
Tres ingresos de 100 sobre 1000 en la cuenta 416: saldo 1200 (debe ser 1300)
Roto: el procedimiento U8.INGRESAR está en producción y la cuenta 416 no cuadra.
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T104159Z_INC-806_romper.txt
   Lee el ticket:  incidente8 INC-806 pistas
# INC-806 · Los ingresos simultáneos en una cuenta no cuadran

**Ticket (Atención al cliente, prioridad crítica).** «El cliente de la cuenta 416 recibió tres ingresos de 100 € a la vez y el saldo solo subió 100. No hay ningún error en los registros. El procedimiento en producción es U8.INGRESAR.»

**Lo que ve el usuario.** Saldo final 1100 en lugar de 1300. Ningún error, ninguna espera.

**Por dónde empezar (sin la solución).**
1. Lee el procedimiento: `SELECT text FROM user_source WHERE name = 'INGRESAR' ORDER BY line;`
2. ¿Qué anomalía es? Lee y escribe con un hueco en medio (Tema 8, 8.3.3).
3. Hay al menos dos arreglos correctos: bloquear la fila al leer o que la escritura no dependa de un valor leído antes. Elige uno y explica qué pierdes.
4. Subir a SERIALIZABLE no es gratis: si lo eliges, explica qué hará la aplicación con ORA-08177.

**Hecho cuando** `incidente8 INC-806 verificar` repita los tres ingresos simultáneos y la cuenta 416 termine en 1300.

**Caso que lo prepara:** C04 (actualización perdida).
== INC-806 · verificar · alumno E016 · semilla 16
OK    Incidente INC-806 roto para E016 (semilla 16) el 2026-12-21 10:41 · cuenta 416
   Tres ingresos de 100 sobre 1000 en la cuenta 416: saldo 1200 (debe ser 1300)
FALLO saldo de la cuenta 416 tras tres ingresos simultáneos de 100: hay '1200', se esperaba '1300'
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T104205Z_INC-806_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook PB-8

== Árbol de bloqueos (raíz = bloqueador; debajo, quien le espera)

== Bloqueadores raíz y la orden para terminarlos (compruébalo antes: su transacción se DESHARÁ)

SELECT line, text
FROM dba_source
WHERE owner = 'U8' AND name = 'INGRESAR'
ORDER BY line;
Session altered.

10:43:09 E016 SYS@FREE> 10:43:09 E016 SYS@FREE> 10:43:09   2  10:43:09   3  10:43:09   4

      LINE
----------
TEXT
--------------------------------------------------------------------------------
         1
PROCEDURE    ingresar (p_cuenta NUMBER, p_importe NUMBER) AS

         2
  v_saldo NUMBER;

         3
BEGIN


      LINE
----------
TEXT
--------------------------------------------------------------------------------
         4
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta;

         5
  DBMS_SESSION.SLEEP(1);                      -- validaciones de la aplicacion (
antifraude, limites...)

         6
  UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta;

      LINE
----------
TEXT
--------------------------------------------------------------------------------

         7
  COMMIT;

         8
END;


8 rows selected.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE PROCEDURE u8.ingresar (
    p_cuenta NUMBER,
    p_importe NUMBER
) AS
BEGIN
    DBMS_SESSION.SLEEP(1);

    UPDATE u8.cuenta
    SET saldo = saldo + p_importe
    WHERE id_cuenta = p_cuenta;

    COMMIT;
END;
/

SHOW ERRORS
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-806
- **Propósito (para qué lo necesitaba):** Corregir el procedimiento con actualización atómica conservando el trabajo de aplicación.
- **Qué hace (explicación técnica personal):** CREATE OR REPLACE sustituye el procedimiento existente. p_cuenta identifica la cuenta y p_importe es el incremento. DBMS_SESSION.SLEEP(1) conserva la demora que simula las validaciones. UPDATE suma p_importe al saldo actual de la fila y WHERE limita el cambio a la cuenta solicitada; el cálculo no usa una variable con una lectura previa. COMMIT confirma la operación y libera el bloqueo. SHOW ERRORS comprueba los errores de compilación.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261221T104539Z_INC-806_verificar.txt` (el verificador ejecuta tres llamadas al procedimiento y confirma 1300).

## Entrada 34
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
si esta todo ok podemos empezar con el segundo incidente
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-806
- **Propósito (para qué lo necesitaba):** Comprobar el resultado del primer incidente (captura image(7).webp).
- **Qué hace (explicación técnica personal):** La captura de verificar permitió confirmar que los tres ingresos llegaban al saldo esperado de 1300 y que el primer incidente quedaba corregido. No se recibió otro fragmento de código en esa intervención.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.

## Entrada 35
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
vale estoy de vuleta que he teneidoq ue ir a comprrar
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
incidente8 INC-808 romper
incidente8 INC-808 pistas
incidente8 INC-808 verificar
# En SQL*Plus:
SET LINESIZE 150
SET LONG 5000
SELECT segmento, COUNT(*)
FROM u8.segmento_vetado
GROUP BY segmento;
SELECT text
FROM dba_views
WHERE owner = 'U8' AND view_name = 'V_CAMPANA';
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-808
- **Propósito (para qué lo necesitaba):** Orientar el diagnóstico del segundo incidente.
- **Qué hace (explicación técnica personal):** romper deja la vista vacía, pistas identifica la regla de Marketing y verificar muestra las comprobaciones iniciales. SET LINESIZE y SET LONG ajustan la presentación de SQL*Plus. GROUP BY cuenta las filas por segmento y muestra PREMIUM y el NULL. DBA_VIEWS obtiene el SQL de la vista existente para localizar NOT IN.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261221T122325Z_INC-808_romper.txt`; `docs/bitacora/lab8/evidencia/incidentes/20261221T122329Z_INC-808_verificar.txt`; salida DBA_VIEWS compartida en chat.

## Entrada 36
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== INC-808 · romper · alumno E016 · semilla 16
Roto: SELECT COUNT(*) FROM u8.v_campana devuelve 0.
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T122325Z_INC-808_romper.txt
   Lee el ticket:  incidente8 INC-808 pistas
# INC-808 · La campaña de marketing sale vacía

**Ticket (Marketing, prioridad media).** «La vista U8.V_CAMPANA, que lista los clientes de la campaña (todos menos los de segmentos vetados), devuelve 0 filas desde que alguien añadió una fila a U8.SEGMENTO_VETADO. El segmento vetado este trimestre es PREMIUM.»

**Lo que ve el usuario.** `SELECT COUNT(*) FROM u8.v_campana;` devuelve 0. Ningún error.

**Por dónde empezar (sin la solución).**
1. `SELECT segmento, COUNT(*) FROM u8.segmento_vetado GROUP BY segmento;` ¿Qué fila hay que no esperabas?
2. Lee la vista (`SELECT text FROM user_views WHERE view_name = 'V_CAMPANA'`). ¿Qué hace NOT IN cuando la lista contiene un NULL? (Tema 8, 8.1.1, lógica de tres valores).
3. El dato no es tuyo: Marketing usa ese NULL para otra cosa. **No lo borres**; arregla la consulta.
4. Marketing confirma que los clientes **sin segmento** no entran en la campaña. Explica en lab8-respuestas.md por qué NOT EXISTS no tiene el problema de NOT IN.

**Hecho cuando** `incidente8 INC-808 verificar` cuente los clientes con segmento no vetado y el NULL siga en la tabla.

**Caso que lo prepara:** C07 (NOT IN y NULL).
== INC-808 · verificar · alumno E016 · semilla 16
OK    Incidente INC-808 roto para E016 (semilla 16) el 2026-12-21 12:23 · segmento vetado PREMIUM
FALLO clientes de la campaña (con segmento y no vetado): hay '0', se esperaba '1200'
OK    la lista de vetados sigue teniendo su NULL (no se arregla borrando datos) (1)
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T122329Z_INC-808_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook PB-8

10:45:14 E016 SYS@FREE> SET LINESIZE 150
SET LONG 5000

SELECT segmento, COUNT(*)
FROM u8.segmento_vetado
GROUP BY segmento;

SELECT text
FROM dba_views
WHERE owner = 'U8' AND view_name = 'V_CAMPANA';12:23:37 E016 SYS@FREE> 12:23:37 E016 SYS@FREE> 12:23:37 E016 SYS@FREE> 12:23:37   2  12:23:37   3
SEGMENTO     COUNT(*)
---------- ----------
PREMIUM             1
                    1

12:23:37 E016 SYS@FREE> 12:23:37 E016 SYS@FREE> 12:23:37   2  12:23:37   3

TEXT
--------------------------------------------------------------------------------
SELECT id_cliente, nombre FROM u8.cliente WHERE segmento NOT IN (SELECT segmento
 FROM u8.segmento_vetado)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE VIEW u8.v_campana AS
SELECT c.id_cliente, c.nombre
FROM u8.cliente c
WHERE c.segmento IS NOT NULL
AND NOT EXISTS (
    SELECT 1
    FROM u8.segmento_vetado v
    WHERE v.segmento = c.segmento
);
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-808
- **Propósito (para qué lo necesitaba):** Corregir vista sin eliminar los datos de Marketing.
- **Qué hace (explicación técnica personal):** CREATE OR REPLACE VIEW redefine V_CAMPANA con id_cliente y nombre. IS NOT NULL descarta los clientes sin segmento. NOT EXISTS comprueba que no haya una fila de SEGMENTO_VETADO con el mismo segmento: la comparación se correlaciona con cada cliente y los NULL de la lista no producen coincidencia. No se borra ni modifica ningún registro vetado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261221T122458Z_INC-808_verificar.txt` (1200 clientes y 1 NULL conservado).

## Entrada 37
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
== INC-808 · verificar · alumno E016 · semilla 16
OK    Incidente INC-808 roto para E016 (semilla 16) el 2026-12-21 12:23 · segmento vetado PREMIUM
OK    clientes de la campaña (con segmento y no vetado) (1200)
OK    la lista de vetados sigue teniendo su NULL (no se arregla borrando datos) (1)
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T122458Z_INC-808_verificar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
git add docs/bitacora/lab8/evidencia/
git commit -m "conc(t8): Part D - my two incidents fixed with evidence" -m "Refs #13"
python3 -m zipfile -c ~/Lab8_E016_evidencias.zip docs/bitacora/lab8/evidencia/
explorer.exe "$(wslpath -w "$HOME")"
```
- **Dónde lo usé (parte, script o pregunta):** Partes D/E
- **Propósito (para qué lo necesitaba):** Guardar evidencias y empaquetarlas para revisión.
- **Qué hace (explicación técnica personal):** git add selecciona la evidencia de los incidentes y git commit registra ese bloque si se ejecuta. El módulo zipfile empaqueta la carpeta de evidencias con sus TXT, sin incluir .env ni backups. explorer.exe abre el HOME de WSL en el Explorador de Windows para localizar el ZIP. El ZIP está acreditado; aún se debe confirmar el commit D.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** ZIP Lab8_E016_evidencias.zip recibido y contiene 73 TXT; falta confirmar el commit D en Git.

## Entrada 38
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
Mensaje original sin texto, ZIP adjunto Lab8_E016_evidencias.zip
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (tutoría/organización).
- **Dónde lo usé (parte, script o pregunta):** Parte E, revisión de evidencias
- **Propósito (para qué lo necesitaba):** Comprobar cifras, cabeceras, 66 fases y validaciones; guía de apoyo fuera de la entrega.
- **Qué hace (explicación técnica personal):** La revisión externa del ZIP permitió relacionar los nombres de los ficheros, resultados y cabeceras con E016. No se cambió la evidencia original ni se generó una nueva ejecución de Oracle.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica.
