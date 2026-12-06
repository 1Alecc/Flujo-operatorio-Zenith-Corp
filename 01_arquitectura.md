# Zenith — Arquitectura: Los 10 Cerebros

## La Idea Central: El Sínodo

El error de la mayoría de los sistemas de trading automatizados es
depender de una sola señal o un solo algoritmo.
Si ese algoritmo falla, todo el sistema falla.

Zenith usa un modelo diferente: **10 cerebros independientes que votan.**

Cada cerebro analiza el mercado desde una perspectiva distinta.
Cada uno emite un voto: COMPRAR, VENDER, o ABSTENCIÓN.
El sistema solo ejecuta una operación cuando hay suficiente consenso.

```
┌─────────────────────────────────────────────────────────────┐
│                    EL SINODO DE ZENITH                      │
│                                                             │
│  Cerebro 1  →  voto  ─┐                                    │
│  Cerebro 2  →  voto  ─┤                                    │
│  Cerebro 3  →  voto  ─┤                                    │
│  Cerebro 4  →  voto  ─┼──→  CONSENSO  ──→  DECISION       │
│  Cerebro 5  →  voto  ─┤      (Vc)         COMPRAR/VENDER  │
│  Cerebro 6  →  voto  ─┤                                    │
│  Cerebro 7  →  voto  ─┤                                    │
│  Cerebro 8  →  voto  ─┤                                    │
│  Cerebro 9  →  voto  ─┤                                    │
│  Cerebro 10 →  voto  ─┘                                    │
│                                                             │
│  Solo actúa si el consenso supera el umbral dinámico        │
└─────────────────────────────────────────────────────────────┘
```

La fórmula matemática del consenso:

```
Vc = Σ( acción × confianza × peso )  ∈ [-1.0, +1.0]

  -1.0 = todos gritan VENDER con máxima confianza
   0.0 = sin consenso — no se hace nada
  +1.0 = todos gritan COMPRAR con máxima confianza
```

---

## Los 10 Cerebros

### Cerebro 2 — TitanAI
**Tipo:** Machine Learning (LightGBM — árboles de decisión potenciados)
**Especialidad:** Detectar patrones estadísticos en 49 variables del mercado

TitanAI fue entrenado con años de datos históricos.
Aprendió qué combinaciones de variables preceden a movimientos alcistas o bajistas.
Cuando ve una combinación que históricamente predice un movimiento, vota.

*Analogía:* como un estudiante que estudió miles de exámenes anteriores
y aprendió qué tipos de preguntas aparecen juntas.

---

### Cerebro 3 — Lumen
**Tipo:** Análisis de velocidad de precio
**Especialidad:** Detectar si el precio se mueve con aceleración o desaceleración

Si el precio sube pero cada vez más despacio, algo está cambiando.
Si el precio sube con aceleración creciente, la tendencia es fuerte.
Lumen mide esa "aceleración del mercado" como un velocímetro financiero.

---

### Cerebro 4 — Quant_Delta
**Tipo:** Teoría de la información (Entropía de Shannon)
**Especialidad:** Medir el "desorden" del mercado

La entropía de Shannon — originalmente diseñada para medir información
en telecomunicaciones — se puede aplicar al precio:
- Entropía alta = mercado caótico, impredecible → no operar
- Entropía baja = mercado ordenado, con dirección → oportunidad

*Dato curioso:* Claude Shannon inventó esta fórmula en 1948 para Bell Labs.
Zenith la usa para medir si el mercado tiene dirección o es ruido puro.

---

### Cerebro 5 — Chronos
**Tipo:** Análisis estadístico temporal
**Especialidad:** Rendimiento histórico por hora del día y día de la semana

Los mercados no se comportan igual a las 9am que a las 3pm.
El lunes no es igual al viernes.
Chronos tiene una base de datos de rendimiento por franja horaria
y vota más fuerte cuando el historial de esa hora es favorable.

---

### Cerebro 7 — MacroLiquidity
**Tipo:** Análisis macroeconómico
**Especialidad:** Flujos de capital de bancos centrales (Fed, BCE, PBoC, BoJ)

Cuando la Reserva Federal sube tasas, el dólar se fortalece.
Cuando el Banco Central Europeo imprime dinero, el euro se debilita.
MacroLiquidity rastrea esos flujos institucionales y su impacto
en los activos que Zenith opera.

---

### Cerebro 8 — Lazarus
**Tipo:** Análisis de flujo de órdenes institucionales (VSA)
**Especialidad:** Detectar cuando los "grandes" están comprando o vendiendo

Los bancos y fondos de inversión mueven miles de millones de dólares.
Esas operaciones dejan huellas en el volumen y el precio.
Lazarus usa Volume Spread Analysis (VSA) para detectar esas huellas
y operar en la misma dirección que el dinero institucional.

*Analogía:* es como ver las pisadas de un elefante en la nieve
y seguirlas en lugar de ir en contra.

---

### Cerebro 9 — SesgoHTF
**Tipo:** Análisis multi-temporal
**Especialidad:** Sesgo direccional en marcos temporales altos (H4, Diario)

Un operador profesional siempre sabe "dónde estamos" en el marco temporal grande
antes de operar en el pequeño.
SesgoHTF analiza las últimas 300 velas en H4 y Diario para determinar
si el mercado tiene sesgo alcista o bajista a nivel institucional.

---

### Cerebro 10 — DeepNet
**Tipo:** Red Neuronal Profunda (BiLSTM + Mecanismo de Atención)
**Especialidad:** Aprender secuencias temporales complejas del mercado

DeepNet es el cerebro más sofisticado tecnológicamente.
Usa una arquitectura **BiLSTM** (Long Short-Term Memory Bidireccional) —
el mismo tipo de red neuronal que usan los modelos de lenguaje para
"recordar" contexto a largo plazo.

En Zenith, DeepNet "lee" las últimas 60 velas (5 horas de mercado)
con 16 variables por vela, y aprende patrones temporales que
ningún algoritmo clásico puede detectar.

Opera en la **GPU RTX 4050** del equipo de desarrollo para
máxima velocidad de inferencia. Se re-entrena automáticamente cada 2 horas.

---

### Cerebro 11 — DXY Guard
**Tipo:** Análisis de correlación cambiaria
**Especialidad:** Fortaleza del dólar americano (Fórmula ICE)

El índice DXY mide el valor del dólar frente a una canasta de 6 monedas.
Cuando el dólar sube, el oro y el petróleo tienden a bajar (y viceversa).
DXY Guard calcula este índice usando la fórmula oficial del ICE
(Intercontinental Exchange) y bloquea operaciones que van en contra
de la fortaleza actual del dólar.

---

### Cerebro 12 — VolProfile
**Tipo:** Análisis de perfil de volumen
**Especialidad:** Identificar zonas de alto y bajo interés institucional

El Perfil de Volumen muestra a qué precios se han negociado más contratos.
Las zonas de alto volumen son zonas de "valor" — precio tiende a volver ahí.
Las zonas de bajo volumen son zonas de "vacío" — precio las cruza rápido.

VolProfile identifica:
- **POC** (Point of Control): precio donde más se ha negociado
- **VAH/VAL**: límites del área de valor (70% del volumen)
- **HVN/LVN**: zonas de alto y bajo volumen

---

## Los Guardianes (No Votan — Protegen)

### Ares AI — El Gestor de Trade
Antes de ejecutar cualquier operación, Ares AI hace 4 preguntas:
1. ¿Hay obstáculos en el camino al objetivo de ganancia?
2. ¿El stop loss tiene sentido dado el volatilidad actual?
3. ¿El mercado tiene suficiente actividad para este trade?
4. ¿Hay señales de evento extremo (cisne negro)?

Si alguna respuesta es negativa: **operación cancelada.**
Una vez en el trade, Ares gestiona el stop loss dinámicamente
y cierra la operación si se queda "zombie" (sin movimiento por 1 hora).

### Entropy AI — El Guardián del Sistema
Monitorea los 7 instrumentos simultáneamente.
Si 3 o más instrumentos muestran volatilidad extrema al mismo tiempo
(señal de evento sistémico: crisis, guerra, colapso), bloquea
todas las nuevas operaciones y puede cerrar las abiertas.

Es el "circuit breaker" del sistema — como el fusible de una casa.

---

## El Flujo Completo

```
Cada 5 minutos:

  Nueva vela de mercado disponible
          ↓
  Los 10 cerebros analizan simultáneamente
          ↓
  Cada cerebro emite su voto con su confianza
          ↓
  Se calcula el Consenso (Vc)
          ↓
  ¿Vc > umbral dinámico? ── NO ──→ No hacer nada
          ↓ SÍ
  Ares AI interroga el trade (4 preguntas)
          ↓
  ¿Aprobado? ── NO ──→ No hacer nada
          ↓ SÍ
  Ejecutar operación en MetaTrader 5
          ↓
  Ares AI gestiona el trade hasta el cierre
```

---

*Zenith Corp — Arquitectura V12.7 (Decagon)*
*© 2026 Samuel Esteban Imbrecht Bermudez*
