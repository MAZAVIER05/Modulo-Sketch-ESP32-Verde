# Propuesta de ESP-IDF

- `src/esp_idf_backend.py`: adaptador que invoca `idf.py` (set-target, build y flash) y exporta los binarios.
- `examples/hello_idf/`: proyecto de ejemplo en C con la estructura que espera ESP-IDF.
- `docs/_ESP_IDF.md`: instrucciones y limitaciones de la migracion.

Estado (03/12/2026), igual que en `README.md`:

- Compilacion real con ESP-IDF 6.1: `esp32` en Windows (12/11) y `esp32s3` en Linux (02/12 y 03/12).
- Exportacion y diagnostico de errores probados con ESP-IDF real en Linux (03/12).
- Carga en una placa fisica (`subir`) y deteccion de puertos: implementadas, sin probar con hardware.

La tabla completa de que esta probado con ESP-IDF real, con simulacion o pendiente de hardware esta en la seccion "Estado actual" de `README.md`.
