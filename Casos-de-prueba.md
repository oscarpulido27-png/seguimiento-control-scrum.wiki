# Casos de prueba

> **203 pruebas automatizadas · 99 % de cobertura · 0,34 s de ejecución**

## Estrategia

La suite se organiza en dos niveles, con propósitos distintos:

| Nivel | Pruebas | Qué verifica | Cuándo falla |
|---|---|---|---|
| **Unitarias** | 177 | Cada función y cada regla **en aislamiento** | El componente está mal |
| **Integración** | 26 | Que los componentes **encajen** en escenarios reales | El contrato entre componentes está mal |

Un principio recorre toda la suite: cada regla se prueba **en los dos sentidos** — que
se dispara cuando debe y que **no** se dispara cuando no debe. Un motor de alertas que
avisa de más se ignora tan rápido como uno que no avisa, de modo que los falsos
positivos son defectos con el mismo rango que los falsos negativos.

## Ejecución

```bash
pytest -q                                        # toda la suite
pytest tests/test_cambios.py -v                  # un módulo
pytest -k "scope_creep" -v                       # por palabra clave
pytest --cov=scrum_tracker --cov-report=html     # informe de cobertura navegable
```

## Distribución

| Archivo | Pruebas | Cobertura del módulo |
|---|---:|---:|
| `test_dominio.py` | 52 | 98 % |
| `test_burndown.py` | 27 | 100 % |
| `test_integracion.py` | 26 | — |
| `test_alertas.py` | 23 | 99 % |
| `test_serializacion.py` | 23 | 96 % |
| `test_cambios.py` | 22 | 100 % |
| `test_informe.py` | 20 | 100 % |
| `test_metricas.py` | 10 | 98 % |
| **Total** | **203** | **99 %** |

---

## Pruebas unitarias

### Dominio · 52 pruebas

Verifican que las reglas de negocio se hagan cumplir en el momento de construir el
objeto, no más tarde.

| Grupo | Casos representativos |
|---|---|
| `TestTarea` | Horas restantes nunca negativas · estimación cero o negativa rechazada · dependencia circular directa rechazada · inmutabilidad |
| `TestHistoriaUsuario` | Las horas se derivan de las tareas · acepta toda la serie de Fibonacci · **rechaza 4, 6, 7, 10, 100** · identificadores de tarea repetidos · `esta_terminada` exige la DoD, no el avance |
| `TestPrioridad` | Admite `MUST` y `Must have` · rechaza prioridades desconocidas · el orden permite comparar |
| `TestSprint` | Agrega puntos y horas · solo cuentan los puntos de historias terminadas · rechaza sprint sin objetivo · rechaza capacidad o días no positivos |
| `TestRegistroDiario` | Rechaza día 0 · rechaza horas y puntos negativos |
| `TestSecuenciaDiaria` | Ordena registros desordenados · rechaza días repetidos |

**Caso destacado — `test_esta_terminada_solo_con_la_definicion_de_terminado`:**
una historia con el 99 % de su esfuerzo ejecutado **no** está terminada. Es la regla que
sostiene toda la medición de valor del sistema.

### Análisis de cambios · 22 pruebas

El módulo que materializa el resultado de aprendizaje de la actividad; recibe la
cobertura más detallada.

| Grupo | Casos representativos |
|---|---|
| `TestSinCambios` | Comparar un sprint consigo mismo no arroja cambios · rechaza comparar sprints distintos |
| `TestAltasYBajas` | Detecta historia agregada y retirada con su delta · impacto `AMPLIA` / `REDUCE` |
| `TestReestimacion` | Aumento y reducción de puntos, ambos críticos |
| `TestPrioridad` | **Degradar** una historia es crítico; **promoverla** no lo es |
| `TestEstado` | El avance normal de estado **no** es estructural · la regresión sí, y es crítica |
| `TestTareas` | Tarea emergente ≥ 4 h es crítica; de 1 h no · reestimación de 8 h es crítica; de 2 h no |
| `TestObjetivo` | Modificar el objetivo es siempre crítico · las diferencias de espacios no cuentan |
| `TestAgregados` | Volatilidad cuenta historias, no cambios · el resumen omite los tipos sin ocurrencias |

**Caso destacado — `test_scope_creep_mide_lo_que_entra_no_el_neto`:**

```python
# Entran 3 puntos y salen 3 puntos: el delta neto es CERO
assert analisis.delta_neto_puntos == 0
# …pero el scope creep sigue siendo visible
assert analisis.scope_creep == pytest.approx(3 / 13)
```

Si el indicador usara el delta neto, esta alteración del alcance sería invisible.

**Caso destacado — `test_el_avance_normal_de_estado_no_es_estructural`:**
protege contra la falsa alarma que el propio desarrollo destapó: un sprint perfecto, con
sus cuatro historias cerradas, reportaba un 100 % de volatilidad.

### Burndown · 27 pruebas

| Grupo | Casos representativos |
|---|---|
| `TestLineaIdeal` | Desciende linealmente hasta cero · se satura pasado el último día · rechaza duración cero |
| `TestConstruccion` | Incluye el día 0 · el ajuste de alcance **eleva** la curva · ordena registros desordenados · rechaza jornadas fuera del sprint · la curva de puntos es escalonada |
| `TestDesviacionYRitmo` | Desviación positiva = retraso · **ritmo `inf`** si queda trabajo sin jornadas · detecta jornadas planas |
| `TestProyeccion` | Proyecta el cierre al ritmo observado · detecta cierre fuera del sprint · **`None` cuando no hay avance del cual extrapolar** |
| `TestSalidaTabular` | `a_filas()` expone todas las columnas · no divide por cero con alcance nulo |

### Motor de reglas · 23 pruebas

Cada una de las 12 reglas tiene al menos una prueba de disparo; las de mayor riesgo de
falso positivo tienen además su prueba de **no disparo**.

| Regla | Prueba de disparo | Prueba de no disparo |
|---|---|---|
| `BKL-01` objetivo modificado | ✓ | — |
| `BKL-02` scope creep | ✓ | ✓ sin ingreso de alcance |
| `BKL-03` descope | ✓ | — |
| `BKL-04` volatilidad | ✓ cambios dispersos | ✓ **avance normal de estado** |
| `BKL-05` trabajo emergente | ✓ | — |
| `BKL-06` regresión de estado | ✓ | — |
| `AVA-01` desviación de la curva | ✓ | ✓ si va adelantado |
| `AVA-02` jornadas planas | ✓ dos jornadas | ✓ una sola jornada |
| `AVA-03` ritmo inalcanzable | ✓ | ✓ con el sprint ya cerrado |
| `AVA-04` brecha esfuerzo–valor | ✓ | — |
| `AVA-05` capacidad ociosa | ✓ | — |
| `CIE-01` / `CIE-02` cierre | ✓ ambas | ✓ con el sprint en curso |

Se prueban además la **severidad graduada** (76,9 % de cumplimiento es crítico; 81,3 %
es solo atención), el **orden de salida** por severidad decreciente y la **inyección de
un subconjunto de reglas**.

### Serialización · 23 pruebas

La entrada es la frontera del sistema: es donde llegan datos que nadie controla.

| Grupo | Casos representativos |
|---|---|
| `TestCargaCorrecta` | Valores por defecto · deduce la capacidad de las tareas · tolera `MUST` / `Must have` / `must` |
| `TestErroresDeFormato` | Informa el campo ausente · la fecha inválida · **el identificador de la historia problemática** |
| `TestRegistroDiario` | Informa el índice de la fila defectuosa |
| `TestArchivos` | Archivo inexistente · JSON malformado con su línea · raíz que no es objeto |
| `TestIdaYVuelta` | Serializar y recargar conserva el sprint · el ciclo es estable en la segunda pasada |

### Presentación · 20 pruebas

| Grupo | Casos representativos |
|---|---|
| `TestInformeMarkdown` | Declara ausencia de cambios y de alertas · marca los cambios críticos · veredicto de cierre dentro y fuera del sprint · semáforo por jornada |
| `TestInformeConsola` | **Cabe en 80 columnas** · lista los cambios detectados |
| `TestCasosLimiteDeIndicadores` | Un sprint sin horas no divide por cero |

---

## Pruebas de integración · 26 pruebas

### Escenario de referencia · el Sprint 1 real

Diez pruebas contrastan el resultado del algoritmo contra el resultado **documentado**
del Sprint 1 del proyecto de grado del autor:

```python
def test_reproduce_el_resultado_documentado(self, resultado):
    assert resultado.metricas.puntos_entregados == 13
    assert resultado.metricas.horas_ejecutadas == 66.0
    assert resultado.metricas.alcance_final_horas == 74.0
    assert resultado.metricas.horas_pendientes == 8.0

def test_la_curva_de_horas_reproduce_la_serie_documentada(self, resultado):
    assert pendientes == [70, 66, 61, 56, 50, 45, 40, 39,
                          36, 32, 27, 22, 21, 21, 15, 8]
```

Es una prueba de regresión sobre datos reales: si alguien altera la aritmética del
burndown, estas dieciséis cifras dejan de cuadrar.

### Escenarios de control de procesos empíricos

| Escenario | Qué simula | Qué se verifica |
|---|---|---|
| `TestEscenarioSprintSaludable` | Se comprometió lo que cabía y se entregó | Cierra **sin alertas críticas** |
| `TestEscenarioScopeCreep` | Entra trabajo nuevo sin sacar nada | `BKL-02` se dispara y recomienda renegociar |
| `TestEscenarioDescopeEncubierto` | Se retira la historia que no se alcanzó «para que cuadre» | El cumplimiento **sigue midiéndose contra el compromiso original** |
| `TestEscenarioImpedimentoProlongado` | Tres jornadas bloqueadas a mitad de sprint | `AVA-02` y `AVA-03` · `cerrara_a_tiempo is False` |
| `TestEscenarioSubcompromiso` | El alcance se agota antes de tiempo | `AVA-05` recomienda elevar el compromiso |
| `TestEscenarioObjetivoAlterado` | Se cambia el objetivo durante la iteración | `BKL-01` crítica: el sprint deja de ser comparable |

### Ciclo de mejora continua (PHVA)

`TestCicloDeMejoraContinua` encadena **tres sprints** y verifica que la velocidad
observada recalibre el compromiso siguiente, que es el mecanismo sobre el que descansa
el control del proceso empírico:

```python
# S-1: sobrecompromiso → se entrega la mitad (velocidad 8)
# S-2: se compromete la velocidad observada → se cumple (velocidad 8)
# S-3: con dos observaciones estables se eleva el compromiso (velocidad 13)
assert velocidades == [8, 8, 13]
```

`test_el_analisis_es_determinista` comprueba que la misma entrada produzca siempre el
mismo informe — condición indispensable para que sirva como evidencia en la revisión y
la retrospectiva.

### Línea de comandos

Siete pruebas cubren la interfaz completa: los tres formatos de salida (con el JSON
verificado como deserializable), la escritura en archivo con creación de directorios,
el modo estricto, el código de error ante datos inválidos y —la más importante— la
**ejecución en un proceso real**:

```python
def test_ejecucion_como_modulo_en_un_proceso_real(self):
    proceso = subprocess.run([sys.executable, "-m", "scrum_tracker", *self.ARGS],
                             capture_output=True, text=True, timeout=60)
    assert proceso.returncode == CODIGO_OK
```

Es la única prueba que verifica que el paquete funcione fuera del proceso de `pytest`,
donde las rutas de importación y el punto de entrada podrían romperse sin que nada más
lo notara.

---

## Defectos que la suite destapó durante el desarrollo

La suite no se escribió para confirmar que el código funcionaba, sino para averiguar si
lo hacía. Encontró tres defectos:

| Defecto | Síntoma | Corrección |
|---|---|---|
| **Falso positivo de volatilidad** | Un sprint perfecto reportaba 100 % de volatilidad y disparaba `BKL-04` | Se introdujo `Cambio.es_estructural`: el avance normal de estado deja de computar |
| **Informe ilegible** | El informe de consola emitía líneas de 300 caracteres | Ajuste a 80 columnas con `textwrap`, verificado por prueba |
| **Umbral mal probado** | La prueba de severidad graduada usaba un caso de 76,9 % esperando «atención» | Se rediseñó el caso a 81,3 %, que es el que realmente cruza el umbral del 80 % |

## Cobertura

```
Name                             Stmts   Miss  Cover
----------------------------------------------------
scrum_tracker/__init__.py           10      0   100%
scrum_tracker/alertas.py           113      1    99%
scrum_tracker/burndown.py           96      0   100%
scrum_tracker/cambios.py           146      0   100%
scrum_tracker/cli.py                41      0   100%
scrum_tracker/dominio.py           168      4    98%
scrum_tracker/informe.py           111      0   100%
scrum_tracker/metricas.py           52      1    98%
scrum_tracker/serializacion.py      70      3    96%
scrum_tracker/servicio.py           37      0   100%
----------------------------------------------------
TOTAL                              846     11    99%
```

Las once líneas sin cubrir son ramas defensivas —`__str__` de conveniencia y guardas
contra estados imposibles— cuya ejecución no aporta información sobre la corrección del
sistema. El umbral configurado en `pyproject.toml` es del 90 %: por debajo de ese valor,
la canalización de integración continua falla.
