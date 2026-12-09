# BBVA Hackathon 2026 · Estrategia de despacho de tarjetas

Mi solución a la prueba técnica del **BBVA Hackathon 2026**: mejorar la estrategia que decide con qué transportista y cuándo se despacha cada tarjeta bancaria, sobre un simulador de eventos que mide coste, tiempo de entrega y satisfacción.

## Resultado

La estrategia inicial (round-robin, una tarjeta por lote) **no cumplía los requisitos**. La final los cumple y mejora en todas las métricas puntuadas en los dos escenarios públicos:

| Métrica | 5k inicial | 5k final | 150k inicial | 150k final |
|---|---:|---:|---:|---:|
| Infracciones de retención | 42 | **0** | 837 | **0** |
| Tarjetas sin resolver | 16 | **0** | 168 | **0** |
| Incumplimiento SLA | 0,66 % | **0,24 %** | 0,578 % | **0,437 %** |
| Satisfacción (RCP) | 9,869 | **9,962** | 9,876 | **9,924** |
| Coste total (céntimos) | 4.443.213 | **4.248.872** | 138.126.792 | **127.513.811** |
| Tiempo medio (min) | 230,6 | **191,0** | 225,6 | **188,5** |
| Rechazos de despacho | 9.901 | **0** | 207.353 | **0** |
| Memoria pico (MiB) | 27,9 | 25,5 | 110,9 | **25,1** |

También se probó en escenarios de estrés (pico ×3, zonas rurales con festivos, flota mínima): en todos bajan a cero las infracciones y las tarjetas sin resolver.

## Cómo funciona

Cada tarjeta se asigna al transportista con menor puntuación:

```text
puntuación = coste_del_lote / tarjetas + LAMBDA × minutos_esperados
minutos_esperados = recogida + trayecto + P(fallo) × (1.440 + recogida + trayecto)
```

- **Coste exacto** del motor (tarifa, recargo de zona, noche, festivos) y **probabilidad de fallo** que combina ruta inaccesible, ausencia del cliente y fallo operativo.
- **Despacho inmediato** al llegar las tarjetas, sin esperar al siguiente tick.
- **Agrupación por destino:** si un destino acaba de recibir una tarjeta, las siguientes esperan hasta 15 minutos para viajar juntas (−4 % de coste sin empeorar el tiempo).
- **Retención estricta de 45 minutos** reproduciendo el instante exacto de auditoría del motor.
- **Modelo local de la flota** para no pedir unidades ocupadas: 0 rechazos.
- **Upgrades mensuales** (unidades extra y turnos rápidos) según la congestión medida en el periodo anterior.

El análisis completo, la calibración de parámetros, las alternativas descartadas y las limitaciones están en [`submission/STRATEGY.md`](submission/STRATEGY.md).

## Ejecutar

Requisitos: Python 3.11 o superior (sin dependencias externas).

```bash
python run.py                              # escenario público de 5.000 tarjetas
python run_150k.py                         # escenario de 150.000 tarjetas
python -m unittest discover -s tests -v    # pruebas
```

> De las 11 pruebas, 10 pasan. `test_starter_completes_the_public_happy_path` es una prueba del reto escrita para la estrategia inicial: revisa el atributo `pending`, que la estrategia final ya no usa porque guarda los envíos agrupados por lote.

## Estructura

```
submission/
├── candidate_strategy.py   Solución final
├── STRATEGY.md             Informe técnico
├── generated_artifacts/    Scripts de análisis y prototipos
└── ai_conversations/       Conversaciones con IA usadas durante la prueba
candidate_strategy.py       Copia de trabajo usada por run.py y las pruebas
engine/, interfaces.py      Simulador y contratos del reto (no modificados)
scenarios/, data/           Escenarios públicos
tests/                      Pruebas de la estrategia
MANUAL_CANDIDATO.md         Enunciado original del reto
```

Los archivos del simulador, las reglas ([`REGLAS_PUBLICAS.md`](REGLAS_PUBLICAS.md)), la evaluación ([`EVALUACION.md`](EVALUACION.md)) y el enunciado ([`PRUEBA_TECNICA.md`](PRUEBA_TECNICA.md)) son material del reto organizado por BBVA.
