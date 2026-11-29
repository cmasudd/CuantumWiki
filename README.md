# CuantumWiki - Tone Detection AI Network

Detector de tono de texto (Neutral, Positivo, Urgente, Molesto, Formal) con procesamiento de inferencia verdaderamente distribuido utilizando TinyML sobre microcontroladores ESP32.

Este proyecto implementa una red neuronal profunda con *Embedding*, *Global Average Pooling* y capazas *Dense* directamente en C puro (sin dependencias como TFLite Micro), distribuida a través de un bus I2C.

## 🚀 Arquitectura del Sistema

El proyecto tiene tres componentes principales que funcionan en cadena:

1. **Frontend Web (Tokenizador UI)**
   - Extrae el vocabulario, tokeniza el texto en el navegador y se comunica con el hardware vía **Web Serial API** usando JSONL.
   - Hosted directamente en [GitHub Pages](./docs/index.html). La wiki técnica está en [wiki.html](./docs/wiki.html).

2. **Coordinador Master (ESP32-S3)**
   - Actúa como puente entre la Web (Serial) y los nodos esclavos (I2C).
   - Encola peticiones, asigna trabajadores usando Round-Robin o selección directa.
   - Cuenta con una pantalla OLED para monitoreo, RTC, guardado de logs en tarjeta SD y sensor ambiental BME280.
   - *Directorio:* `firmware/coordinator_s3/`

3. **Workers de Inferencia (ESP32-C3 x4)**
   - Nodos esclavos I2C que ejecutan el modelo de Machine Learning (`model_weights.h`).
   - El modelo (1.3MB de código fuente que compila a ~450KB físicos de Flash) predice el tono basándose en los tokens y devuelve el resultado con su porcentaje de confianza al master.
   - *Directorio:* `firmware/worker_c3/`

---

## 🛠️ Instrucciones de Instalación y Uso

### 1. Despliegue de la Web UI
La web es 100% estática (HTML/CSS/JS). Para usarla, simplemente abre `docs/index.html` en un navegador compatible con **Web Serial API** (Chrome, Edge, Opera).
Para pruebas locales tipo servidor, puedes ejecutar:
```bash
cd docs
python -m http.server 8080
```
Y abrir `http://localhost:8080/`.

### 2. Flasheo del Firmware
El proyecto usa el framework Arduino. Necesitarás instalar las placas ESP32 en el Board Manager.

**A. Coordinador ESP32-S3:**
- Abre `firmware/coordinator_s3/coordinator_s3.ino`.
- Asegúrate de tener las librerías necesarias (*Adafruit BME280, Adafruit NeoPixel, U8g2, ArduinoJson, RTClib*).
- Selecciona tu placa ESP32-S3 y súbelo.

**B. Workers ESP32-C3 (¡CRÍTICO!):**
- Abre `firmware/worker_c3/worker_c3.ino`.
- **🚨 PRECAUCIÓN DE DIRECCIONES I2C:** Cada uno de los 4 nodos *DEBE* tener una dirección I2C única. Antes de compilar y subir el código a cada ESP32-C3 físico, debes cambiar esta línea:
  ```cpp
  // CAMBIAR ESTO POR NODO: 0x10, 0x11, 0x12, 0x13
  #define SLAVE_ADDRESS 0x10
  ```
- *Hardware Note:* Si conectas 4 esclavos al bus I2C del S3, es altamente recomendable usar **resistencias Pull-Up externas de 4.7kΩ** en las líneas SDA y SCL hacia 3.3V para garantizar la sincronización a 100kHz.

### 3. Pipeline de Entrenamiento TinyML
Si deseas re-entrenar el modelo neuronal con nuevos datos:
1. Instala Python y dependencias: `pip install tensorflow numpy pandas datasets regex`.
2. Ejecuta el pipeline:
   ```bash
   python firmware/train_tone_model.py
   ```
3. El script combinará datasets sintéticos con reales descargados de HuggingFace, balanceará las clases, entrenará la red con *Data Augmentation* y exportará dos archivos vitales:
   - `model/model_weights.h` (Copiado automáticamente a `worker_c3/`)
   - `model/vocab_web.js` (Copiado automáticamente a `docs/`)

Re-compila los C3 y recarga la web para aplicar los cambios del modelo.

---

## 📊 Especificaciones del Modelo
- **Vocabulario:** 3500 tokens (límite de memoria del C3).
- **Dimensiones:** Embedding(32) → GlobalAvgPool → Dense(64) → Dense(5).
- **Tamaño:** ~1.3MB en archivo header (`.h`), ocupando ~55% de la Flash en el binario compilado.
- **Precisión:** ~100% en validación con Datasets Mixtos limpios.
- **Clases:** `neutral`, `positivo`, `urgente`, `molesto`, `formal`.


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (MIT) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
