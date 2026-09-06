# Guía de uso

## Línea de comandos

### Sintaxis

```
scrum-tracker -i <planificacion.json> -a <actual.json> [opciones]
```

| Opción | Abreviatura | Descripción |
|---|---|---|
| `--inicial` | `-i` | Fotografía del backlog en la planificación (día 0). **Obligatoria** |
| `--actual` | `-a` | Fotografía en el momento del análisis. **Obligatoria** |
| `--formato` | `-f` | `texto` (por defecto), `markdown` o `json` |
| `--salida` | `-o` | Archivo de destino. Sin él, escribe en la salida estándar |
| `--estricto` | | Devuelve código 1 si hay alertas críticas. Para integración continua |

### Ejemplos

Análisis rápido en la terminal:

```bash
scrum-tracker -i examples/sprint1_planificacion.json \
              -a examples/sprint1_cierre.json
```

```
==============================================================================
 SEGUIMIENTO Y CONTROL · SPRINT-1
==============================================================================
 Jornada 15/15   ·   Cumplimiento 61.9%   ·   Ejecución 89.2%
 Puntos 13/21   ·   Horas pendientes 8   ·   Brecha esfuerzo–valor +27.3%
------------------------------------------------------------------------------
 CAMBIOS DEL BACKLOG
   5 cambios (1 críticos) · scope creep 0.0% · volatilidad 25.0%
   ...
------------------------------------------------------------------------------
 ALERTAS
   [!] AVA-04 · El esfuerzo consumido no se tradujo en valor entregado
       → El esfuerzo se dispersó en historias que no alcanzaron la Definición
         de Terminado. Limitar el trabajo en curso: cerrar una historia antes
         de iniciar la siguiente.
   ...
==============================================================================
```

Informe para la wiki o para adjuntar a un *pull request*:

```bash
scrum-tracker -i planificacion.json -a cierre.json -f markdown -o informes/sprint-1.md
```

Salida estructurada para alimentar un tablero:

```bash
scrum-tracker -i planificacion.json -a cierre.json -f json | jq '.metricas'
```

Control automático en la canalización de CI:

```bash
scrum-tracker -i planificacion.json -a actual.json --estricto || \
  echo "El sprint requiere una decisión del Scrum Master"
```

## Uso como biblioteca

### Análisis desde archivos

```python
from scrum_tracker import analizar_desde_archivos

resultado = analizar_desde_archivos("planificacion.json", "cierre.json")

print(resultado.metricas.cumplimiento_compromiso)   # 0.619
print(resultado.metricas.brecha_esfuerzo_valor)     # 0.2731
print(len(resultado.alertas))                       # 5

for alerta in resultado.alertas:
    print(f"{alerta.codigo}: {alerta.titulo}")
    print(f"   → {alerta.recomendacion}")
```

### Construcción del sprint en memoria

Útil cuando los datos vienen de una base de datos o de una API, no de un archivo:

```python
from datetime import date
from scrum_tracker import (
    EstadoHistoria, HistoriaUsuario, Prioridad, RegistroDiario, Sprint, Tarea,
    analizar_sprint,
)

tareas = (
    Tarea(id="T-001", descripcion="Consolidar la matriz de variables",
          horas_estimadas=8.0),
    Tarea(id="T-002", descripcion="Homologar denominaciones",
          horas_estimadas=5.0, depende_de="T-001"),
)

historia = HistoriaUsuario(
    id="HU-VAR-001",
    titulo="Caracterización de las variables candidatas",
    puntos=5,
    prioridad=Prioridad.MUST,
    tareas=tareas,
)

planificacion = Sprint(
    id="SPRINT-1",
    objetivo="Dejar caracterizadas las variables del conjunto de datos",
    fecha_inicio=date(2026, 9, 7),
    dias_habiles=15,
    capacidad_horas=70.0,
    historias=(historia,),
)

# … al cierre, la misma historia con su estado y sus horas ejecutadas …

resultado = analizar_sprint(planificacion, cierre, registros)
print(resultado.como_texto())
```

### Uso de los módulos por separado

Cada capa es utilizable de forma independiente:

```python
from scrum_tracker import comparar, construir_serie, Unidad

# Solo el análisis de cambios
analisis = comparar(planificacion, cierre)
print(f"Scope creep: {analisis.scope_creep:.1%}")
for cambio in analisis.cambios_criticos:
    print(cambio)

# Solo la curva de puntos
serie = construir_serie(planificacion, registros, Unidad.PUNTOS)
print(serie.a_filas())          # listo para pandas o para graficar
```

### Personalización de las reglas

Se puede evaluar un subconjunto de reglas, o añadir una propia sin tocar el paquete:

```python
from scrum_tracker.alertas import Alerta, Contexto, REGLAS, Severidad, evaluar

def regla_de_la_organizacion(ctx: Contexto) -> Alerta | None:
    """Ninguna historia de más de 8 puntos debe entrar a un sprint."""
    grandes = [h for h in ctx.analisis.cambios if h.delta_puntos > 8]
    if not grandes:
        return None
    return Alerta(
        codigo="ORG-01",
        severidad=Severidad.ATENCION,
        titulo="Ingresó una historia demasiado grande",
        evidencia=", ".join(c.entidad for c in grandes),
        recomendacion="Dividir la historia antes de comprometerla.",
    )

alertas = evaluar(contexto, reglas=REGLAS + (regla_de_la_organizacion,))
```

### Integración con pandas

```python
import pandas as pd
from scrum_tracker import analizar_desde_archivos

resultado = analizar_desde_archivos("planificacion.json", "cierre.json")

burndown = pd.DataFrame(resultado.serie_horas.a_filas())
burndown.plot(x="dia", y=["pendiente_real", "pendiente_ideal"])

cambios = pd.DataFrame([
    {"tipo": c.tipo.name, "entidad": c.entidad, "delta_puntos": c.delta_puntos,
     "delta_horas": c.delta_horas, "critico": c.critico}
    for c in resultado.analisis_cambios.cambios
])
```

## Flujo de trabajo recomendado

1. **Al cerrar la planificación**, exportar el Sprint Backlog acordado como
   `planificacion.json` y **congelarlo** en el repositorio. Esta fotografía no se toca
   más: es la referencia contra la cual se mide todo.
2. **Al cierre de cada jornada**, actualizar `actual.json` con el estado del backlog y
   añadir la fila del día al `registro_diario`.
3. **Ejecutar el análisis** y revisar las alertas en la reunión diaria.
4. **Al cierre del sprint**, generar el informe en Markdown y adjuntarlo a la revisión y
   a la retrospectiva como evidencia objetiva.
