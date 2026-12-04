# Bitacora de trabajo - Modulo Sketch ESP32

## 22/10/2026 - Prueba de compilacion para ESP32

**Responsable:** Leonardo Villanueva.

**Objetivo:** Verificar la compilacion de un programa de prueba para ESP32 y la generacion de archivos binarios mediante Arduino CLI.

**Procedimiento realizado:**

- Se preparo un sketch de prueba llamado `PruebaESP32.ino`.
- Se configuro Arduino CLI con el paquete de soporte ESP32.
- Se compilo el sketch para la configuracion de placa `esp32:esp32:esp32`.
- Se especifico una carpeta de salida para conservar los archivos generados.

**Resultado observado:** Se generaron archivos binarios, incluidos `PruebaESP32.ino.bin`, `PruebaESP32.ino.merged.bin` y `PruebaESP32.ino.partitions.bin`, ademas de archivos de compilacion `.elf` y `.map`.

**Evidencia:** `evidence/compilacion_esp32_2026-10-22.png`.

**Alcance y limitaciones:** Se comprobo la generacion de archivos de compilacion para la configuracion seleccionada. No se realizo una carga en una placa fisica ni se valido el funcionamiento del programa en hardware. Esta prueba constituye un avance tecnico del modulo Sketch y no representa la finalizacion de su integracion.

**Pendiente en ese momento:** Integrar el proceso de compilacion en el modulo propio, continuar con las pruebas previstas y coordinar la integracion con los demas equipos.

---

## 12/11/2026 - Correccion del entorno y compilacion con ESP-IDF

**Responsable:** Leonardo Villanueva.

**Objetivo:** Verificar el funcionamiento del backend de Sketch mediante ESP-IDF 6.1 desde una terminal PowerShell normal y conservar evidencia de una compilacion exitosa.

**Problema detectado:**

Durante las pruebas se identifico que el backend podia seleccionar el Python global de Windows en lugar del Python correspondiente al entorno virtual de ESP-IDF. Esto ocasionaba errores al ejecutar las herramientas del framework por la falta de dependencias en el Python global.

**Correccion realizada:**

- Se reviso la salida de `export.bat` de ESP-IDF.
- Se identifico que Windows proporcionaba la variable de entorno como `Path`, mientras que el backend consultaba `PATH`.
- Se normalizo la clave de la variable de entorno para conservar correctamente la ruta de ESP-IDF.
- Se verifico que el backend seleccionara el ejecutable Python ubicado en `idf6.1_py3.14_env`.

**Procedimiento de validacion:**

- Se ejecuto el backend desde PowerShell normal, sin activar manualmente el entorno ESP-IDF.
- Se compilo el proyecto de ejemplo `hello_idf` mediante ESP-IDF 6.1.
- Se verifico el resultado JSON generado por el backend.
- Se comprobaron el codigo de salida y las rutas de los archivos binarios.

**Resultado obtenido:**

La compilacion finalizo correctamente con `success: true` y `returncode: 0`. El backend identifico tres archivos binarios:

- `bootloader.bin`
- `hello_idf.bin`
- `partition-table.bin`

**Evidencias:**

- `evidence/compilacion_hello_idf_2026-11-12.json`: resultado de la compilacion exitosa.
- `evidence/diagnostico_entorno_python_2026-11-12.json`: diagnostico inicial del problema de seleccion de Python.

**Alcance y limitaciones:** Esta prueba valida la preparacion automatica del entorno y la compilacion del proyecto de ejemplo mediante ESP-IDF 6.1. No demuestra la carga del firmware en una placa fisica ni la integracion completa con la interfaz Sketch, el modulo Compilador, Log o el IDE principal.

**Pendiente:** Continuar con las pruebas de proyectos adicionales, acordar el contrato de intercambio de archivos con Compilador, coordinar la integracion con los demas equipos y realizar las pruebas de hardware correspondientes.

---

## 28/11/2026 - Correcciones de depuracion, diagnostico y operaciones del menu Sketch

**Objetivo:** Incorporar al repositorio las correcciones de `docs/07_depuracion.md`, conectar el modulo de diagnostico y agregar las operaciones del menu Sketch que faltaban.

**Cambios realizados:**

- Backend: correcciones D-01 a D-07 y opcion `--json-out`.
- Nuevas acciones: `subir`, `exportar`, `puertos` y `carpeta`, ademas de `compilar`.
- Campo `events` con los eventos del contrato y campo `diagnostics` con los errores clasificados.
- `esp32_debugger.py`: patrones adaptados a ESP-IDF (cabeceras y componentes, simbolos no declarados en C, objetivo distinto, particion insuficiente, puerto ocupado).
- `examples/hello_idf/` con estructura ESP-IDF valida.
- 43 pruebas automatizadas con `idf.py` simulado; todas pasan.

**Alcance y limitaciones:** Los cambios se probaron solo con simulacion. Ninguna operacion nueva se ha ejecutado con ESP-IDF real ni con una placa. Hay que repetir P-04 y ejecutar P-08, P-09, P-13 y P-14 guardando la evidencia antes de marcarlas como completadas.

---

## 02/12/2026 - Compilacion para ESP32-S3 y ejecucion en emulador

**Objetivo:** Validar el backend actualizado con ESP-IDF real.

**Resultado:** `examples/hello_idf` compilo para `esp32s3` con ESP-IDF v6.1 en Linux (`success: true`). Una segunda compilacion omitio `set-target` (D-01) y la exportacion genero `flash_files.json`. El firmware se ejecuto en el emulador QEMU ESP32-S3 e imprimio su mensaje cada segundo.

**Correccion:** En Linux/macOS el backend pasaba la ruta de `export.sh` como `$0` y ESP-IDF lo rechazaba ("This script should be sourced"). Se corrigio pasandola como `$1`. En Windows no aplica.

**Pendiente:** Repetir la compilacion en Windows y probar la carga en una placa real (P-09).

---

## 03/12/2026 - Prueba de integracion con la IDE y documento de requerimientos

**Objetivo:** Comprobar desde la API que usa la interfaz de Sketch que se pueden crear, abrir, editar y guardar archivos, compilar y exportar el `.bin`.

**Resultado:** 18 de 21 pasos correctos con el backend de `ide-esp32` (rama `develop`). Los `.bin` exportados se ejecutaron en el emulador ESP32-S3 con el codigo editado. Las 3 fallas son del modulo Archivo: no permite guardar `CMakeLists.txt` y su plantilla de "Nuevo" es codigo Arduino. Detalle en `docs/10_prueba_integracion_ide.md`.

**Documentacion:** se agrego `docs/09_arquitectura_alcance_requerimientos.md` (rol y arquitectura, alcance, tecnologias, requerimientos funcionales y no funcionales, contratos de API).

**Pendiente:** repetir la prueba con la interfaz grafica en Windows y probar la carga en placa (P-09).

---

## 03/12/2026 - Revision del equipo: exportacion, pruebas y documentacion

**Objetivo:** Atender la revision del equipo antes de cerrar la entrega.

**Cambios:**

- Exportar ya no entrega binarios de una compilacion anterior: se niega si la ultima compilacion fallo o si un archivo fuente es mas nuevo que los `.bin` (D-14). Reproducido y verificado con ESP-IDF real.
- El campo `error` muestra la linea del compilador y no solo "ninja failed" (D-15).
- La prueba de tiempo maximo ya no falla en equipos lentos (D-16). Pruebas: 48 correctas.
- P-14 completada en Linux con un error de compilacion real.
- README y README_ESP alineados, con una tabla de que esta probado con ESP-IDF real, con simulacion o pendiente de hardware.
- Se aclaro que las pruebas con la IDE general usan su propia copia del modulo y su modulo Compilador (I-03, I-04).
- Prueba con la interfaz grafica de la IDE agregada a `docs/10`.

**Pendiente:** compilar y exportar en Windows con esta version, probar subir y puertos con la placa (P-08, P-09) y acordar con el integrador que backend usa la IDE.

---

## 04/12/2026 - Compilacion y exportacion en Windows con ESP-IDF v6.1.1

**Objetivo:** Repetir en el equipo del autor la compilacion para `esp32s3` y la exportacion del `.bin`.

**Entorno:** Windows, ESP-IDF v6.1.1 instalado con el instalador de Espressif (EIM) en `C:\esp\v6.1.1\esp-idf`, compilador `xtensa-esp32s3-elf-gcc` 15.2.0, Git 2.56.1. Se uso la version del modulo en `main`.

**Resultado:**

- Compilacion completa de `hello_idf` (1082 pasos) con `set-target esp32s3`: `success: true`. `hello_idf.bin` ocupa 0x29770 bytes, 84 % libre en la particion.
- Exportacion de `bootloader.bin`, `partition-table.bin` y `hello_idf.bin` con sus direcciones (0x0, 0x8000, 0x10000).
- Evidencia: `compilacion_windows_esp32s3_2026-12-04.json` y `exportacion_windows_2026-12-04.json`. P-12 y P-13 pasan a completadas.

**Problema encontrado:** desde una terminal comun (VS Code) el backend fallo con `El sistema no encuentra la etiqueta por lotes especificada: __error_missing_requirements`. El `export.bat` de ESP-IDF no encontraba `git` en el PATH de esa terminal. Se resolvio ejecutando desde la terminal "IDF PowerShell" que crea el instalador. Ver D-17.

**Pendiente:** P-08 y P-09 con la placa; repetir en Windows el bloqueo de exportacion tras un fallo (D-14) con la version de esta rama.

