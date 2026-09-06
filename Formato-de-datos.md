# Formato de datos

El sistema consume **dos archivos JSON** con el mismo esquema: la fotografía de
planificación y la del estado actual. El registro diario viaja dentro del archivo del
estado actual, que es donde vive la observación más reciente.

## Esquema

```json
{
  "sprint": {
    "id": "SPRINT-1",
    "objetivo": "Dejar caracterizadas las variables del conjunto de datos",
    "fecha_inicio": "2026-09-07",
    "dias_habiles": 15,
    "capacidad_horas": 70.0
  },
  "historias": [
    {
      "id": "HU-VAR-001",
      "titulo": "Caracterización de las variables candidatas",
      "puntos": 5,
      "prioridad": "MUST",
      "estado": "TERMINADA",
      "tareas": [
        {
          "id": "T-001",
          "descripcion": "Consolidar la matriz de variables",
          "horas_estimadas": 8.0,
          "horas_ejecutadas": 8.0,
          "estado": "TERMINADA",
          "depende_de": null
        }
      ]
    }
  ],
  "registro_diario": [
    {
      "dia": 1,
      "fecha": "2026-09-07",
      "horas_ejecutadas": 4.0,
      "puntos_quemados": 0,
      "ajuste_alcance_horas": 0.0,
      "impedimento": null,
      "observacion": "Inicio de T-001"
    }
  ]
}
```

## Objeto `sprint`

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `id` | texto | Sí | Debe coincidir en ambas fotografías |
| `objetivo` | texto | Sí | No puede estar vacío |
| `fecha_inicio` | fecha ISO | Sí | Formato `AAAA-MM-DD` |
| `dias_habiles` | entero | No (15) | > 0 |
| `capacidad_horas` | decimal | No | > 0. Si es 0 o falta, se deduce sumando las tareas |

> **Por qué el objetivo es obligatorio:** sin un objetivo declarado no hay forma de
> evaluar si un cambio del backlog lo pone en riesgo, que es justamente lo que el
> algoritmo debe determinar.

## Objeto `historia`

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `id` | texto | Sí | Único dentro del sprint |
| `titulo` | texto | No (`""`) | — |
| `puntos` | entero | Sí | Serie de Fibonacci: 1, 2, 3, 5, 8, 13, 21 |
| `prioridad` | texto | No (`MUST`) | `MUST`, `SHOULD`, `COULD`, `WONT`. Admite también `"Must have"` |
| `estado` | texto | No (`PENDIENTE`) | `PENDIENTE`, `EN_PROGRESO`, `TERMINADA` |
| `tareas` | lista | No (`[]`) | — |

> **Por qué solo Fibonacci:** los puntos de historia son una estimación *relativa*, no
> una medida de tiempo. La escala no lineal reconoce que la imprecisión crece con el
> tamaño: distinguir entre 1 y 2 es razonable; entre 20 y 21 es ilusorio.

> **`estado: "TERMINADA"` significa que la historia satisface la Definición de
> Terminado**, no que se haya trabajado en ella. Es la única condición bajo la cual sus
> puntos se descuentan del burndown.

## Objeto `tarea`

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `id` | texto | Sí | Único dentro de la historia |
| `descripcion` | texto | No (`""`) | — |
| `horas_estimadas` | decimal | Sí | > 0 |
| `horas_ejecutadas` | decimal | No (`0`) | ≥ 0 |
| `estado` | texto | No (`POR_HACER`) | `POR_HACER`, `EN_PROGRESO`, `TERMINADA` |
| `depende_de` | texto o `null` | No | No puede ser el propio `id` |

Las horas de una historia **no se declaran**: se derivan sumando las de sus tareas. Con
un campo independiente, ambos números divergirían en cuanto alguien editara uno de los
dos.

## Objeto `registro_diario`

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `dia` | entero | Sí | ≥ 1, sin repeticiones, ≤ `dias_habiles` |
| `fecha` | fecha ISO | Sí | Formato `AAAA-MM-DD` |
| `horas_ejecutadas` | decimal | No (`0`) | ≥ 0 |
| `puntos_quemados` | entero | No (`0`) | ≥ 0. Solo cuando una historia cumple la DoD |
| `ajuste_alcance_horas` | decimal | No (`0`) | Horas que ingresan por trabajo emergente |
| `impedimento` | texto o `null` | No | Código o descripción del impedimento vigente |
| `observacion` | texto | No (`""`) | Nota cualitativa de la jornada |

> **`ajuste_alcance_horas` es la columna que separa un incremento de alcance de una
> jornada perdida.** Ambos aplanan la curva; sin esta columna son indistinguibles.

## Mensajes de error

La capa de entrada identifica el campo y su ubicación. No emite trazas internas:

```
Error en los datos de entrada: cierre.json.historias[HU-VAR-001]:
    HU-VAR-001: 7 no pertenece a la serie de Fibonacci admitida (1, 2, 3, 5, 8, 13, 21).
```

```
Error en los datos de entrada: cierre.json.sprint.fecha_inicio:
    '07/09/2026' no es una fecha ISO válida (AAAA-MM-DD).
```

## Generación desde otras herramientas

El esquema es deliberadamente plano para poder producirse desde una exportación de Jira,
Azure Boards o una hoja de cálculo. La conversión vive por completo en
`serializacion.py`: sustituir ese módulo permite alimentar el algoritmo desde otra
fuente sin tocar una línea del resto del sistema.

```python
import json
from scrum_tracker.serializacion import sprint_a_diccionario

# Operación inversa: exportar un sprint construido en memoria
with open("planificacion.json", "w", encoding="utf-8") as f:
    json.dump(sprint_a_diccionario(sprint), f, ensure_ascii=False, indent=2)
```
