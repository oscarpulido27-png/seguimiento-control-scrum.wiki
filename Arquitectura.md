# Arquitectura

## Principio rector

El sistema se organiza en capas ordenadas por **estabilidad**: lo que menos cambia
queda abajo y no conoce a lo que está arriba. Las reglas de negocio de Scrum llevan
décadas estables; los formatos de archivo y las interfaces cambian cada temporada. Por
eso el dominio no importa nada y la línea de comandos lo importa casi todo.

```
┌──────────────────────────────────────────────────────────────┐
│  cli.py            Interfaz de línea de comandos             │  ← volátil
│  servicio.py       Orquestación del flujo completo           │
├──────────────────────────────────────────────────────────────┤
│  serializacion.py  JSON  ⇄  dominio                          │
│  informe.py        Dominio  →  texto / Markdown / JSON       │
├──────────────────────────────────────────────────────────────┤
│  alertas.py        Motor de reglas  (decisión)               │
├──────────────────────────────────────────────────────────────┤
│  cambios.py        Análisis de cambios del backlog           │
│  burndown.py       Series de trabajo pendiente               │  (funciones puras)
│  metricas.py       Indicadores agregados                     │
├──────────────────────────────────────────────────────────────┤
│  dominio.py        Entidades y reglas de negocio             │  ← estable
└──────────────────────────────────────────────────────────────┘
                    ▲  Las flechas de dependencia apuntan SIEMPRE hacia abajo
```

## Responsabilidad de cada módulo

| Módulo | Responsabilidad única | Depende de |
|---|---|---|
| `dominio` | Definir qué es una tarea, una historia, un sprint y una jornada; hacer cumplir sus invariantes | — |
| `cambios` | Comparar dos fotografías del backlog y clasificar las diferencias | `dominio` |
| `burndown` | Construir las series de trabajo pendiente y proyectar el cierre | `dominio` |
| `metricas` | Agregar los indicadores del sprint | `dominio`, `burndown`, `cambios` |
| `alertas` | Traducir indicadores en diagnósticos y recomendaciones | `metricas`, `burndown`, `cambios` |
| `serializacion` | Leer y escribir el formato de intercambio | `dominio` |
| `informe` | Formatear resultados. **No calcula nada** | capas inferiores |
| `servicio` | Encadenar el flujo. Único módulo que conoce el orden completo | todas |
| `cli` | Interpretar argumentos y escribir la salida | `servicio` |

## Decisiones de diseño

### 1. Entidades inmutables

Todas las entidades son `@dataclass(frozen=True, slots=True)`.

Un sprint que ya ocurrió no se modifica: se compara con otro. Esa restricción es la que
hace posible el análisis de cambios — si las entidades fueran mutables, la «fotografía
anterior» iría cambiando bajo nuestros pies y no habría con qué comparar. `slots=True`
añade además una ventaja práctica: un error de tipografía en un nombre de atributo falla
al instante en lugar de crear silenciosamente un atributo nuevo.

### 2. El esfuerzo se deriva, no se declara

`HistoriaUsuario` **no** tiene un campo `horas`. Sus horas se calculan sumando las de
sus tareas. Con un campo independiente, el esfuerzo declarado de una historia y el de
sus tareas divergirían en cuanto alguien editara una de las dos cosas, y no habría forma
de saber cuál de los dos números es el bueno.

### 3. Funciones puras en la capa de análisis

`comparar`, `construir_serie` y `calcular` son funciones sin estado ni efectos
colaterales: las mismas entradas producen siempre la misma salida. Esto hace las pruebas
triviales —sin dobles, sin preparación de contexto, sin limpieza— y garantiza que el
mismo informe pueda regenerarse meses después como evidencia de la retrospectiva.

### 4. Las reglas son datos, no condicionales

Cada regla de `alertas.py` es una función `(Contexto) -> Alerta | None` registrada en la
tupla `REGLAS`. Añadir una regla es escribir una función y añadirla al registro:
**ninguna regla existente se toca**. Esto es el principio abierto/cerrado aplicado donde
más rinde, porque las reglas de control son precisamente lo que cada organización quiere
ajustar.

### 5. Umbrales con nombre

Ningún número suelto dentro de un `if`. Los umbrales viven al inicio de `alertas.py`
como constantes nombradas (`UMBRAL_SCOPE_CREEP`, `UMBRAL_VOLATILIDAD`, …). Cuando
alguien pregunte «¿por qué el 15 %?», la respuesta está en un solo sitio y se cambia en
un solo sitio.

### 6. Cero dependencias externas

El paquete usa únicamente la biblioteca estándar. En un contexto académico y de gestión
—donde el software debe poder ejecutarse en la máquina de un evaluador, sin permisos de
administrador y quizá sin red— cada dependencia es un motivo de fallo. La ausencia de
dependencias no es minimalismo: es reducción de superficie de riesgo.

## Flujo de ejecución

```
  planificacion.json          cierre.json
          │                        │
          └────────┬───────────────┘
                   ▼
          serializacion.leer_instantanea
                   ▼
         ┌─────────────────────┐
         │ 1. cambios.comparar │  ← PRIMERO: condiciona todo lo demás
         └─────────────────────┘
                   ▼
      burndown.construir_serie  ×2  (horas y puntos)
                   ▼
            metricas.calcular
                   ▼
             alertas.evaluar
                   ▼
        informe.{consola|markdown}
```

El orden no es negociable. Medir el avance contra un alcance que fue alterado sin
advertirlo es exactamente el error que este algoritmo existe para evitar.
