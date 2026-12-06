# Extracción y Clasificación de Requerimientos Operativos en Grabaciones de Discovery Industrial (MES)

Trabajo Práctico Final — **Procesamiento del Lenguaje Natural (NLP)** (Modalidad A: Implementación)  
**Universidad de Palermo** | **Integrantes:** Samuel Eduardo Salazar Martínez y Dany | **Docente:** Hernán Ordiales

---

## 1. Descripción del Proyecto
Este repositorio implementa y evalúa un pipeline reproducible de **ASR + NLP** que procesa grabaciones reales de relevamientos técnicos (*discovery*) en plantas industriales (Autopartes, Helados y Lácteos) con distintos niveles de ruido ambiental, transformando audio crudo en una **matriz estructurada de relevamiento (CSV/JSON)** con fragmentos de respaldo.

El proyecto responde a dos objetivos experimentales:
1. Comparar tres modelos ASR en español sobre ruido industrial: **Whisper `small`**, **NVIDIA `Parakeet-TDT-0.6B-v3`** y **NVIDIA `Canary-1B-v2`** (midiendo WER, CER, errores fonéticos, alucinaciones y fugas de idioma).
2. Evaluar un **Baseline** (reglas léxicas + regex) frente a una **Alternativa open-source local** (**`Qwen2.5-7B-Instruct`** en 4-bit NF4) bajo un protocolo de **evaluación dual** (transcripción automática vs. transcripción corregida manualmente) para cuantificar el impacto del ruido acústico en clasificación y extracción de entidades (NER).

---

## 2. Estructura del Repositorio

```text
tp-nlp-discovery-mes/
├── README.md
├── requirements.txt
├── Informe_TP_NLP_Discovery_MES.pdf
├── notebooks/
│   ├── 01_Transcripcion_ASR.ipynb         # Preprocesamiento 16kHz + transcripción 3 ASR
│   └── 02_Evaluacion_ASR_y_NLP.ipynb      # Evaluación WER/CER, Baseline vs. Qwen, gráficos y producto
├── data/
│   ├── transcripciones_comparativas_limpio.csv   # Corpus completo (73 chunks, anonimizado)
│   └── anotacion_test_gt.csv                     # Muestra de prueba anotada (34 chunks, Ground Truth)
└── outputs/
    ├── metricas_asr_wer.csv
    ├── resultados_baseline.csv
    ├── resultados_qwen_alternativa.csv
    ├── matriz_relevamiento_mes.csv               # Producto final (tabular)
    ├── matriz_relevamiento_mes.json              # Producto final (JSON)
    ├── registro_reproducibilidad.json
    └── figuras/
        ├── wer_por_ruido.png
        └── matrices_confusion_qwen_canary.png
```

> **Nota de privacidad:** Por confidencialidad con las plantas industriales, los archivos de audio crudos (`.wav`) no se incluyen en el repositorio público. Todos los textos y metadatos en `data/` están anonimizados y permiten reproducir el 100% de la evaluación de ASR y NLP.

---

## 3. Cómo Reproducir los Resultados (Google Colab — Recomendado)

1. Abrir `notebooks/02_Evaluacion_ASR_y_NLP.ipynb` en **Google Colab**.
2. Activar aceleración por GPU: **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4**.
3. Ejecutar todas las celdas (**Entorno de ejecución → Ejecutar todas**).
   - La Celda 1 clona automáticamente este repositorio y carga `data/anotacion_test_gt.csv`.
   - Se reproducen las tablas de **WER/CER**, los resultados del **Baseline**, la inferencia determinística de **`Qwen2.5-7B-Instruct` (4-bit, `seed=42`, `do_sample=False`)**, los gráficos y la exportación de `outputs/matriz_relevamiento_mes.json` y `.csv`.

### Instalación local (opcional, requiere GPU NVIDIA con ≥ 8 GB VRAM)
```bash
git clone https://github.com/Samsalaza/tp-nlp-discovery-mes.git
cd tp-nlp-discovery-mes
pip install -r requirements.txt
```

---

## 4. Resumen de Resultados Principales (Test = 34 chunks)

- **Mejor ASR:** `Canary-1B-v2` (**24.32% WER global**, 0 fugas de idioma) frente a `Parakeet-TDT-0.6B-v3` (31.17% WER) y `Whisper small` (45.88% WER).
- **NLP (Texto corregido GT):** `Qwen2.5-7B-Instruct` supera al Baseline en **NER Exact F1 (0.276 vs. 0.222)**, **NER Parcial F1 (0.414 vs. 0.381)** y **Pilar MES (0.386 vs. 0.379)**; el Baseline supera al LLM en **Grado de Digitalización (0.472 vs. 0.304)** debido a sobre-inferencia *zero-shot* del LLM sobre la clase `No mencionado`.
- **Impacto del ASR:** Pasar de `GT` a `Canary-1B-v2` reduce el NER Exact F1 de Qwen de **0.276 a 0.000** por deformación fonética de marcas industriales en zonas de alto ruido.

---

## 5. Declaración de Uso de IA
Se utilizaron asistentes de IA generativa como soporte para estructurar scripts de evaluación, depurar dependencias y revisar la redacción técnica. La selección y anonimización de datos, la anotación manual del conjunto de prueba (34 fragmentos) y la verificación experimental fueron realizadas por los autores.