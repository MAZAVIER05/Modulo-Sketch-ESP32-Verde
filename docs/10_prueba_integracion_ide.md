# Prueba de integración con la IDE (Archivo + Editor + Sketch)

> **Alcance.** Estas pruebas se hicieron sobre la IDE general (`Monchito5/ide-esp32`), no sobre este repositorio por sí solo. La IDE tiene su propia copia del módulo Sketch (I-03) y, en `develop`, su interfaz compila y exporta con el módulo Compilador (I-04). Demuestran que el flujo de la IDE funciona; las capacidades de este repositorio están en el `README.md`.

Fecha: 03/12/2026 · Repositorio de la IDE: `Monchito5/ide-esp32`, rama `develop`, commit `0e99b3f`

## Resultado

Desde la API que usa la interfaz de Sketch se pueden **crear, abrir, editar y guardar archivos, compilar para ESP32-S3 y exportar los `.bin`**: 18 de 21 pasos correctos. Las 3 fallas vienen del módulo Archivo (extensiones permitidas y plantilla de "Nuevo"), no de Sketch. Los `.bin` descargados se ejecutaron en el emulador ESP32-S3 y muestran el código editado.

## Cómo se probó

- Se levantó el backend real de la IDE (Core FastAPI con sus 7 módulos: herramientas, archivo, simulación, sketch, editor, menu-log y compilador) en `http://127.0.0.1:8765`.
- `scripts/prueba_integracion_ide.py` hace, en orden, las mismas llamadas HTTP que la interfaz de Sketch (`modules/sketch/frontend/lib/ui/vistas/vista_principal.dart`) y la de Archivo.
- Entorno: Linux en la nube, ESP-IDF v6.1, objetivo `esp32s3`, gestor de componentes desactivado (`IDF_COMPONENT_MANAGER=0`, sin acceso a PyPI).
- **No se usó la interfaz gráfica de Flutter**: su SDK no se pudo descargar en ese entorno. La prueba cubre todo lo que hay detrás de cada botón, pero no los clics.

## Pasos y resultados

| # | Paso (botón de la interfaz) | Llamada | Resultado |
| --- | --- | --- | --- |
| 1 | Archivo > Nuevo | `POST /api/v1/archivo/nuevo` | Correcto. La plantilla es de Arduino (`setup()` / `loop()`) |
| 2 | Archivo > Guardar (sketch nuevo) | `POST /archivo/guardar` | Correcto: `prueba_sketch/prueba_sketch.ino` |
| 3 | Archivo > Abrir | `POST /archivo/abrir` | Correcto: contenido idéntico |
| 4 | Archivo > Guardar `CMakeLists.txt` del proyecto | `POST /archivo/guardar` | **Falla**: "Extensión de archivo no soportada: '.txt'" |
| 5 | Archivo > Guardar `main/CMakeLists.txt` | `POST /archivo/guardar` | **Falla**: misma causa |
| 6 | Guardar `main.c` en un proyecto ESP-IDF existente | `POST /archivo/guardar` | Correcto |
| 7 | Sketch > Explorar archivos | `GET /sketch/archivos` | Correcto: `CMakeLists.txt`, `main/CMakeLists.txt`, `main/main.c` |
| 8 | Sketch > Abrir `main.c` en el Editor | `POST /archivo/abrir` | Correcto |
| 9 | Editor > Guardar cambios | `POST /archivo/guardar` | Correcto |
| 10 | Volver a abrir (verificar la edición) | `POST /archivo/abrir` | Correcto: conserva el texto editado |
| 11 | Sketch > Compilar carpeta ESP-IDF | `POST /sketch/compilar` | Correcto: HTTP 202 con `task_id` |
| 12 | Sketch > Consultar tarea | `GET /sketch/tareas/{id}` | Correcto: `running` → `completed`, 82 a 90 s, 3 binarios |
| 13–15 | Sketch > Descargar cada `.bin` | `GET /sketch/tareas/{id}/binarios/{nombre}` | Correcto: `bootloader.bin` 21 120 B, `hello_idf.bin` 169 936 B, `partition-table.bin` 3 072 B, idénticos a los de `build` |
| 16 | Pedir un archivo que no es `.bin` | Misma ruta con `../../CMakeLists.txt` | Correcto: rechazado con HTTP 404 |
| 17 | Sketch > Compilar código del Editor | `POST /sketch/compilar-codigo` | Correcto: 81 a 120 s, 3 binarios con dirección (0x0, 0x8000, 0x10000) |
| 18–20 | Descargar los `.bin` de esa compilación | `GET /archivo/espidf/{id}/descargar-bin` | Correcto |
| 21 | Compilar la plantilla de Archivo > Nuevo tal cual | `POST /sketch/compilar-codigo` | **Falla**: `'Serial' undeclared` (código Arduino) |

Después, los tres `.bin` de los pasos 13 a 15 se combinaron en una imagen de 2 MB y se ejecutaron en QEMU (`-machine esp32s3`). El programa imprime "Editado desde el IDE: hola ESP32-S3" cada 500 ms, el texto e intervalo que se escribieron en el paso 9.

## Hallazgos para otros equipos

| Id | Módulo | Hallazgo | Efecto | Propuesta |
| --- | --- | --- | --- | --- |
| I-01 | Archivo (Café) | Solo permite guardar `.ino`, `.cpp`, `.c` y `.h` (`SUPPORTED_EXTENSIONS` en `config.py`) | Desde la IDE no se puede crear un proyecto ESP-IDF desde cero; "Compilar carpeta" falla con "Falta CMakeLists.txt" | Permitir `CMakeLists.txt`, o que "Nuevo proyecto" genere la estructura ESP-IDF |
| I-02 | Archivo (Café) | La plantilla de "Nuevo" usa `setup()`, `loop()` y `Serial` | ESP-IDF no la compila | Plantilla con `void app_main(void)`, como `examples/hello_idf` |
| I-03 | Sketch / integrador | `ide-esp32/modules/sketch` tiene su propia copia de `esp_idf_backend.py`, distinta de este repositorio | Las correcciones de un lado no llegan al otro | Acordar una sola versión del backend |

## Evidencia

- `evidence/prueba_integracion_ide_2026-12-03.json`: registro paso a paso y respuestas de la API.
- `evidence/captura_integracion_ide_2026-12-03.png`: los 21 pasos.
- `evidence/ejecucion_bin_exportado_qemu_2026-12-03.log` y `evidence/captura_bin_exportado_qemu_2026-12-03.png`: los `.bin` exportados ejecutándose en el emulador.

## Cómo repetirla en Windows

1. Arrancar el backend de la IDE desde la raíz de `ide-esp32` (ver su README), con ESP-IDF 6.1 instalado.
2. Desde la raíz de este repositorio: `python scripts/prueba_integracion_ide.py evidence\prueba_integracion_ide_windows.json`
3. Opcional: `IDE_API` cambia la URL de la API y `SKETCH_E2E_DIR` la carpeta de trabajo (por defecto `e2e_sketchbook/`, ignorada por git).


## Prueba con la interfaz gráfica (03/12/2026, tarde)

Se compiló la interfaz Flutter de `ide-esp32` (rama `develop`, commit `fbc2e3b`) para web con Flutter 3.50.1 y se manejó en Chrome con clics y teclado reales, conectada al backend de la IDE y a ESP-IDF 6.1.

| # | Acción en la interfaz | Resultado |
| --- | --- | --- |
| 1 | Archivo > Nuevo | Correcto: `main.c` con plantilla `app_main()` (I-02 ya resuelto en `develop`) |
| 2 | Editar el código | Correcto: cambio del mensaje y del retardo a 500 ms; el título marca cambios sin guardar |
| 3 | Archivo > Guardar como... | Correcto: `POST /archivo/guardar-como` → 200; archivo en disco con las ediciones |
| 4 | Archivo > Cerrar documento y Archivo > Abrir... | Correcto: `POST /archivo/abrir` → 200; vuelve con las ediciones |
| 5 | Editar otra vez y Archivo > Guardar | Correcto: `POST /archivo/guardar` → 200; mismo archivo, sin pedir ruta |
| 6 | Sketch > Verificar / Compilar | Correcto: "Compilado (166.0 KB)" para `esp32s3` |
| 7 | Sketch > Exportar binario | Correcto: `bootloader.bin` 0x0, `partition-table.bin` 0x8000, `prueba_ui.bin` 0x10000 |
| 8 | Ejecutar los `.bin` exportados en QEMU ESP32-S3 | Correcto: imprime el texto editado en la interfaz |

Observaciones:

- Los pasos 6 y 7 llaman a `/api/v1/compilador/compile`: el menú Sketch usa el módulo Compilador de la IDE (I-04).
- En la versión web, Guardar y Abrir piden la ruta en un cuadro de texto; en Windows de escritorio usan el selector nativo.
- El backend de la IDE avisa "No se pudo registrar historial compilador en SQLite: El pool no ha sido inicializado" al compilar; no impide la compilación.
- No se probó Subir: requiere la placa.

Evidencia: `evidence/captura_interfaz_ide_pasos_2026-12-03.png`, `evidence/captura_interfaz_compilar_2026-12-03.png`, `evidence/captura_interfaz_exportar_2026-12-03.png` y `evidence/ejecucion_bin_interfaz_qemu_2026-12-03.log`.

## Pendiente

- Repetir la prueba con la interfaz de escritorio en Windows.
- Acordar con el integrador qué backend usa el menú Sketch (I-03, I-04).
- Corregir I-01 con el equipo Archivo (I-02 ya está resuelto en `develop`).
- Probar "Subir" con una placa ESP32-S3 física (P-09).
