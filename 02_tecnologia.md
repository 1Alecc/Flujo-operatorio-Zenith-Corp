# Zenith — Stack Tecnológico

## Lenguaje Principal: Python

Todo Zenith está escrito en Python — el lenguaje estándar de la industria
para inteligencia artificial, ciencia de datos y sistemas financieros.

El proyecto tiene más de **8,000 líneas de código** distribuidas en
más de 25 archivos especializados.

---

## Las Tecnologías Usadas

### MetaTrader 5 + MetaAPI
**Para qué:** conexión con el broker y ejecución de operaciones

MetaTrader 5 es la plataforma de trading profesional más usada del mundo.
Zenith se conecta a MT5 mediante la librería oficial de Python
para obtener datos de mercado en tiempo real y ejecutar órdenes.

---

### LightGBM
**Para qué:** TitanAI (Cerebro 2)

LightGBM es una librería de Machine Learning desarrollada por Microsoft.
Implementa un algoritmo llamado Gradient Boosting sobre árboles de decisión —
uno de los algoritmos más efectivos para datos tabulares en el mundo.

TitanAI fue entrenado con este algoritmo sobre más de 2 años de datos históricos,
aprendiendo qué combinaciones de 49 variables predicen movimientos del mercado.

---

### PyTorch + CUDA
**Para qué:** DeepNet (Cerebro 10) — red neuronal en GPU

PyTorch es el framework de deep learning más usado en investigación
(Meta AI, OpenAI, y la mayoría de los laboratorios de IA lo usan).

DeepNet corre en la **GPU NVIDIA RTX 4050** usando CUDA —
el mismo tipo de hardware que entrena los modelos de lenguaje como ChatGPT,
pero aquí dedicado exclusivamente a predecir movimientos del mercado.

La red se re-entrena automáticamente cada 2 horas con los datos más recientes,
adaptándose continuamente al comportamiento del mercado.

---

### Scikit-learn
**Para qué:** K-Means clustering — detección de régimen de mercado

Scikit-learn es la librería estándar de Machine Learning en Python.
Zenith usa su algoritmo K-Means para clasificar el estado actual del mercado
en uno de 3 regímenes: **Tendencia, Rango, o Caos**.

Dependiendo del régimen detectado, los pesos de los 10 cerebros cambian
automáticamente — en un mercado en tendencia, TitanAI y Chronos pesan más;
en caos, Lazarus y Quant_Delta toman el protagonismo.

---

### Pandas + NumPy
**Para qué:** procesamiento de datos de mercado

Pandas y NumPy son las librerías fundamentales de análisis de datos en Python.
Zenith las usa para procesar millones de velas históricas,
calcular los 49 features de TitanAI, y manejar los datos en tiempo real.

---

### Apache Parquet
**Para qué:** almacenamiento eficiente de datos históricos

Los datos históricos de 7 instrumentos en 5 marcos temporales
durante 2+ años representan cientos de miles de registros.
Parquet es el formato de almacenamiento columnar estándar en la industria
(usado por Amazon, Google, Meta para sus data lakes).

Zenith usa Parquet con compresión Snappy para almacenar y acceder
a esos datos en milisegundos.

---

### Telegram Bot API
**Para qué:** notificaciones en tiempo real

Zenith envía alertas al teléfono de forma automática:
- Cuando ejecuta una operación
- Cuando activa el Kill Switch (protección de pérdidas)
- Resumen diario de resultados
- Alertas de eventos extremos

---

### CustomTkinter
**Para qué:** interfaz gráfica de monitoreo

Zenith tiene una terminal gráfica que muestra en tiempo real:
- Los votos de cada cerebro
- El Consenso actual
- Las posiciones abiertas
- El estado del sistema
- El P&L del día

---

## El Hardware

| Componente | Especificación | Uso |
|---|---|---|
| CPU | Intel Core i5-13420H | TitanAI, análisis, lógica principal |
| GPU | NVIDIA RTX 4050 6GB | DeepNet — inferencia y entrenamiento |
| RAM | 16 GB DDR5 | Múltiples procesos simultáneos |
| Almacenamiento | SSD NVMe | Acceso rápido a datos Parquet |

La GPU es el componente crítico: permite que DeepNet haga inferencia
en microsegundos en lugar de milisegundos — diferencia que importa
cuando el mercado se mueve en tiempo real.

---

## El Pipeline de Entrenamiento

```
Cada vez que se re-entrena el sistema:

  data_miner.py
  → Descarga datos OHLCV de MT5
  → Los guarda en formato Parquet

  labeler.py
  → Calcula los 49 features para TitanAI
  → Genera el dataset de entrenamiento

  trainer.py
  → Entrena LightGBM (TitanAI)
  → Entrena K-Means (régimen de mercado)

  scripts/background_trainer.py
  → Re-entrena DeepNet (BiLSTM) cada 2 horas
  → Corre en background sin interrumpir el trading
```

---

## Líneas de Código por Módulo

| Módulo | Archivo | Función |
|---|---|---|
| Nodo principal | master_node_live.py | Coordinación del sistema completo |
| TitanAI | engines/ai_engine.py | LightGBM inference |
| DeepNet | engines/lstm_brain.py | BiLSTM + Atención |
| Ares AI | engines/ares_ai.py | Gestión dinámica de trades |
| Entropy AI | engines/entropy_ai.py | Protección sistémica |
| DXY Guard | engines/dxy_engine.py | Correlación dólar |
| VolProfile | engines/volume_profile_brain.py | Perfil de volumen |
| Risk Manager | core/risk_manager.py | Control de pérdidas |
| SMC Engine | engines/smc_engine.py | Smart Money Concepts |
| Labeler | labeler.py | Generación de features |
| Data Miner | data_miner.py | Descarga de datos |

---

*Zenith Corp — Stack Tecnológico V12.7*
*© 2026 Samuel Esteban Imbrecht Bermudez*
