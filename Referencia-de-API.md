# Referencia de API

Todo lo listado aquí es API pública y estable dentro de la versión mayor 1.

```python
from scrum_tracker import (
    # Entidades
    Tarea, HistoriaUsuario, Sprint, RegistroDiario,
    EstadoTarea, EstadoHistoria, Prioridad, ErrorDeDominio,
    # Análisis
    comparar, AnalisisCambios, Cambio, TipoCambio,
    construir_serie, SerieBurndown, Unidad,
    MetricasSprint, Alerta, Severidad, evaluar_alertas,
    # Entrada/salida y orquestación
    leer_instantanea, ErrorDeFormato,
    analizar_sprint, analizar_desde_archivos, ResultadoAnalisis,
)
```

---

## Entidades

### `Tarea`

```python
Tarea(id, descripcion, horas_estimadas, horas_ejecutadas=0.0,
      estado=EstadoTarea.POR_HACER, depende_de=None)
```

| Propiedad | Tipo | Descripción |
|---|---|---|
| `horas_restantes` | `float` | `horas_estimadas − horas_ejecutadas`, nunca negativa |
| `esta_terminada` | `bool` | El estado es `TERMINADA` |

**Lanza** `TareaInvalida` si el identificador está vacío, si las horas estimadas no son
positivas, si las ejecutadas son negativas o si la tarea depende de sí misma.

### `HistoriaUsuario`

```python
HistoriaUsuario(id, titulo, puntos, prioridad=Prioridad.MUST,
                estado=EstadoHistoria.PENDIENTE, tareas=())
```

| Propiedad | Tipo | Descripción |
|---|---|---|
| `horas_estimadas` | `float` | Suma de las tareas |
| `horas_ejecutadas` | `float` | Suma de las tareas |
| `horas_restantes` | `float` | Suma de las tareas |
| `esta_terminada` | `bool` | Satisface la Definición de Terminado |
| `avance_por_esfuerzo` | `float` | Fracción de horas consumidas, acotada a 1 |

| Método | Devuelve |
|---|---|
| `tarea(id_tarea)` | La tarea o `None` |
| `indice_tareas()` | `Mapping[str, Tarea]` |

**Lanza** `HistoriaInvalida` si los puntos no pertenecen a la serie de Fibonacci o si hay
identificadores de tarea repetidos.

### `Sprint`

```python
Sprint(id, objetivo, fecha_inicio, dias_habiles, capacidad_horas, historias=())
```

| Propiedad | Tipo |
|---|---|
| `puntos_comprometidos` · `puntos_entregados` · `puntos_pendientes` | `int` |
| `horas_comprometidas` · `horas_ejecutadas` · `horas_restantes` | `float` |
| `total_tareas` | `int` |

| Método | Devuelve |
|---|---|
| `historia(id_historia)` | La historia o `None` |
| `indice_historias()` | `Mapping[str, HistoriaUsuario]` |
| `historias_por_prioridad()` | Tupla ordenada por MoSCoW |

**Lanza** `SprintInvalido` si falta el objetivo, si los días hábiles o la capacidad no son
positivos, o si hay identificadores de historia repetidos.

### `RegistroDiario`

```python
RegistroDiario(dia, fecha, horas_ejecutadas=0.0, puntos_quemados=0,
               ajuste_alcance_horas=0.0, impedimento=None, observacion="")
```

| Propiedad | Descripción |
|---|---|
| `tuvo_impedimento` | Hay un impedimento declarado |

---

## Análisis de cambios

### `comparar(antes, despues) -> AnalisisCambios`

Compara dos fotografías del **mismo** sprint. Lanza `ValueError` si los identificadores
difieren.

### `AnalisisCambios`

| Propiedad | Tipo | Descripción |
|---|---|---|
| `cambios` | `tuple[Cambio, ...]` | Todos los cambios detectados |
| `hubo_cambios` | `bool` | — |
| `puntos_agregados` · `puntos_retirados` | `int` | Magnitudes brutas |
| `horas_agregadas` · `horas_retiradas` | `float` | Magnitudes brutas |
| `delta_neto_puntos` · `delta_neto_horas` | `int` / `float` | Variación neta |
| `scope_creep` | `float` | Puntos que ingresaron ÷ compromiso inicial |
| `indice_volatilidad` | `float` | Historias con cambios **estructurales** ÷ historias |
| `cambios_criticos` | `tuple[Cambio, ...]` | Los marcados como críticos |
| `cambios_estructurales` | `tuple[Cambio, ...]` | Excluye el avance normal de estado |

| Método | Devuelve |
|---|---|
| `por_tipo(tipo)` | Cambios de ese tipo |
| `resumen_por_tipo()` | `dict[TipoCambio, int]`, omitiendo los tipos sin ocurrencias |

### `Cambio`

| Campo / propiedad | Tipo | Descripción |
|---|---|---|
| `tipo` | `TipoCambio` | — |
| `entidad` | `str` | `HU-01` o `HU-01.T-03` para tareas |
| `descripcion` | `str` | Texto legible |
| `valor_anterior` · `valor_nuevo` | `object` | — |
| `delta_puntos` · `delta_horas` | `int` / `float` | Con signo |
| `critico` | `bool` | Compromete la interpretación del avance |
| `es_estructural` | `bool` | Altera el backlog, no solo su avance |
| `impacto` | `ImpactoAlcance` | `AMPLIA`, `REDUCE` o `NEUTRO` |

---

## Burndown

### `construir_serie(sprint, registros, unidad=Unidad.HORAS) -> SerieBurndown`

Lanza `ValueError` si algún registro excede los días hábiles del sprint.

### `linea_ideal(total, dias_habiles, dia) -> float`

$TP_0 \times (1 - d/D)$, saturada en cero.

### `SerieBurndown`

| Propiedad | Tipo | Descripción |
|---|---|---|
| `puntos` | `tuple[PuntoSerie, ...]` | Incluye el día 0 |
| `dias_registrados` | `int` | Jornadas observadas |
| `pendiente_actual` | `float` | — |
| `alcance_actual` | `float` | Compromiso + ajustes acumulados |
| `completado` · `porcentaje_completado` | `float` | — |
| `velocidad_media` | `float` | Trabajo cerrado por jornada |
| `ritmo_requerido` | `float` | `inf` si queda trabajo y no quedan jornadas |
| `jornadas_planas` | `tuple[int, ...]` | Días sin avance |
| `cerrara_a_tiempo` | `bool \| None` | `None` sin evidencia suficiente |

| Método | Devuelve |
|---|---|
| `proyectar_dia_de_cierre()` | `float \| None` |
| `a_filas()` | Tupla de diccionarios, apta para `pandas` |

---

## Métricas

### `MetricasSprint`

| Propiedad | Descripción |
|---|---|
| `cumplimiento_compromiso` | Puntos entregados ÷ **compromiso original** |
| `ejecucion_sobre_alcance` | Horas ejecutadas ÷ **alcance final** |
| `brecha_esfuerzo_valor` | Ejecución − cumplimiento |
| `velocidad` | Puntos entregados |
| `avance_temporal` | Jornadas transcurridas ÷ jornadas totales |
| `sprint_finalizado` | — |

| Método | Devuelve |
|---|---|
| `como_diccionario()` | Campos y propiedades derivadas, listo para serializar |

---

## Alertas

### `evaluar(contexto, reglas=REGLAS) -> tuple[Alerta, ...]`

Devuelve las alertas ordenadas por severidad decreciente. El parámetro `reglas` permite
inyectar un subconjunto o añadir reglas propias.

### `Alerta`

| Campo | Descripción |
|---|---|
| `codigo` | `BKL-01`, `AVA-03`, `CIE-02`, … |
| `severidad` | `INFORMATIVA`, `ATENCION`, `CRITICA` |
| `titulo` | Qué ocurre |
| `evidencia` | Los números que lo sustentan |
| `recomendacion` | Qué hacer |

### Umbrales configurables

```python
from scrum_tracker import alertas

alertas.UMBRAL_SCOPE_CREEP      # 0.15
alertas.UMBRAL_VOLATILIDAD      # 0.30
alertas.UMBRAL_DESVIACION       # 0.10
alertas.UMBRAL_BRECHA_VALOR     # 0.20
alertas.UMBRAL_JORNADAS_PLANAS  # 2
alertas.UMBRAL_CUMPLIMIENTO     # 0.80
```

---

## Orquestación

### `analizar_sprint(sprint_inicial, sprint_actual, registros) -> ResultadoAnalisis`
### `analizar_desde_archivos(ruta_inicial, ruta_actual) -> ResultadoAnalisis`

### `ResultadoAnalisis`

| Campo / propiedad | Tipo |
|---|---|
| `sprint_inicial` · `sprint_actual` | `Sprint` |
| `analisis_cambios` | `AnalisisCambios` |
| `serie_horas` · `serie_puntos` | `SerieBurndown` |
| `metricas` | `MetricasSprint` |
| `alertas` | `tuple[Alerta, ...]` |
| `hay_alertas_criticas` | `bool` |

| Método | Devuelve |
|---|---|
| `como_markdown()` | Informe completo en Markdown |
| `como_texto()` | Informe de consola, 80 columnas |

---

## Excepciones

```
ValueError
└── ErrorDeDominio          scrum_tracker.dominio
    ├── TareaInvalida
    ├── HistoriaInvalida
    └── SprintInvalido
└── ErrorDeFormato          scrum_tracker.serializacion
```

Capturar `ErrorDeDominio` recoge cualquier violación de una regla de negocio;
`ErrorDeFormato` recoge cualquier problema del documento de entrada.
