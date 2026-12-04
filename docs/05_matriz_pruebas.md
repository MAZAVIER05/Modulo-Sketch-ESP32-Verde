# Matriz de pruebas

**Estado:** actualizar cada prueba unicamente despues de ejecutarla y conservar evidencia verificable.

| ID | Prueba | Criterio de aceptacion | Estado | Evidencia |
|---|---|---|---|---|
| P-01 | Consultar y seleccionar Python | Python responde con su version y el backend selecciona el entorno virtual de ESP-IDF | Completada | Python 3.14.0; seleccion verificada de `idf6.1_py3.14_env` el 12/11/2026 |
| P-02 | Consultar version de ESP-IDF | ESP-IDF responde con su version | Completada | ESP-IDF v6.1 |
| P-03 | Configurar objetivo ESP32 | El backend ejecuta `set-target esp32` correctamente | Completada (evidencia incompleta) | Verificada el 12/11, pero el JSON guardado tiene `target: null`; falta guardar uno con `--target esp32 --json-out` (D-08). `esp32s3`: `exportar_tras_fallo_2026-12-03/1_compilar_ok.json` (Linux) y `compilacion_windows_esp32s3_2026-12-04.json` (Windows, `target: esp32s3`) |
| P-04 | Compilar proyecto de ejemplo | La compilacion termina con codigo de salida 0 | Completada | Compilacion real de `hello_idf` mediante el backend desde PowerShell normal. `compilacion_hello_idf_2026-11-12.json` |
| P-05 | Identificar archivos `.bin` | Se identifican los artefactos relevantes sin archivos auxiliares de CMake | Completada | JSON del 12/11/2026 con `hello_idf.bin`, `bootloader.bin` y `partition-table.bin` |
| P-06 | Manejar una ruta inexistente | El backend informa el error sin declarar exito | Completada | JSON con `success: false` y error de carpeta inexistente |
| P-07 | Manejar un proyecto invalido | El backend informa la ausencia de `CMakeLists.txt` | Completada | JSON con `success: false` y error por falta de `CMakeLists.txt` |
| P-08 | Detectar puertos | Se identifican los puertos disponibles mediante una implementacion definida | Pendiente (implementado) | Ejecutar `--accion puertos --json-out` con la placa conectada |
| P-09 | Cargar firmware en hardware | La carga termina correctamente en una placa real | Pendiente (implementado) | Ejecutar `--accion subir --puerto ... --json-out`; registrar modelo de placa |
| P-10 | Compilar un proyecto con biblioteca | Un proyecto que utiliza la biblioteca compila correctamente | Pendiente | Proyecto y registro de compilacion |
| P-11 | Integracion con otros modulos | Los modulos intercambian datos conforme al contrato | Parcial | En la IDE `ide-esp32` (03/12, `docs/10`): por su API, 18 de 21 pasos; en su interfaz grafica, crear, abrir, editar, guardar, compilar y exportar funcionan. La IDE usa su propia copia del modulo y su modulo Compilador, no este repositorio (I-03, I-04) |
| P-12 | Probar otros objetivos ESP32 | Cada objetivo requerido compila correctamente | Completada (`esp32`, `esp32s3`) | `esp32` en Windows (12/11). `esp32s3` con ESP-IDF real en Linux (02/12 y 03/12, `compilacion_hello_idf_esp32s3_nube_2026-12-02.json`, ejecutado en emulador) y en Windows con ESP-IDF v6.1.1 (04/12): compilacion completa de 1082 pasos, `compilacion_windows_esp32s3_2026-12-04.json` |
| P-13 | Exportar artefactos | Los archivos se guardan o exportan segun el contrato acordado | Completada | Windows (04/12): exporta `bootloader.bin` (0x0), `partition-table.bin` (0x8000) y `hello_idf.bin` (0x10000), `exportacion_windows_2026-12-04.json`. Linux (03/12): ademas se niega tras un fallo, `exportar_tras_fallo_2026-12-03/` (pasos 3 y 5). La prueba de Windows se hizo con la version de `main` anterior a D-14, por lo que el bloqueo tras un fallo solo esta probado en Linux |
| P-14 | Diagnosticar errores | Una compilacion con un error conocido devuelve `diagnostics` con la categoria correcta | Completada (Linux) | Error de sintaxis intencional: `ERROR_COMPILACION` en `main.c` linea 11, `exportar_tras_fallo_2026-12-03/2_compilar_con_error.json`. Otras categorias solo con simulacion |

"Linux" significa un entorno de prueba en la nube con ESP-IDF 6.1; "Windows", el equipo del autor. "Pendiente (implementado)" significa que el codigo existe y pasa las pruebas automatizadas, pero falta la prueba real con evidencia.

## Pruebas automatizadas

`python -m unittest discover -s tests -v` ejecuta 48 pruebas con `idf.py` simulado (backend y diagnostico). Todas pasan al 03/12/2026. No sustituyen las pruebas de esta matriz.

## Incidencia corregida

El 12/11/2026 se detecto que Windows podia entregar la variable de entorno como `Path`, mientras el backend consultaba `PATH`. Esto ocasionaba que se seleccionara el Python global en lugar del entorno virtual de ESP-IDF.

Se normalizo la clave de la variable de entorno y se verifico que el backend seleccionara el ejecutable correcto. Posteriormente se realizo una compilacion real exitosa de `hello_idf`.

El diagnostico inicial se conserva en `evidence/diagnostico_entorno_python_2026-11-12.json`.

## Alcance de las pruebas

Las pruebas completadas validan el entorno ESP-IDF 6.1, la preparacion automatica del entorno de ejecucion, la seleccion del Python correspondiente, la compilacion de un proyecto de ejemplo mediante el backend, la identificacion de los archivos `.bin` y el manejo de dos entradas invalidas.

Tambien se comprobo que el backend puede ejecutarse desde una terminal PowerShell normal, sin necesidad de activar manualmente el entorno ESP-IDF.

Estas pruebas no demuestran por si solas la integracion completa con el Editor, el IDE principal ni Log, tampoco la deteccion de puertos o la carga del firmware en una placa fisica.

Las pruebas de integracion deben ejecutarse cuando esten disponibles los modulos participantes y se hayan acordado sus interfaces.
