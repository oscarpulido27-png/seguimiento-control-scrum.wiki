# Lógica del algoritmo

## Visión general

El algoritmo recibe **dos fotografías** del mismo sprint y **un registro diario**, y
produce un diagnóstico con recomendaciones. Se ejecuta en cinco fases encadenadas.

```
Entrada:  S₀ (planificación)  ·  S₁ (estado actual)  ·  R (registro diario)

Fase 1 →  Δ = comparar(S₀, S₁)              análisis de cambios del backlog
Fase 2 →  B_h = burndown(S₀, R, horas)      consumo de capacidad
          B_p = burndown(S₀, R, puntos)     entrega de valor
Fase 3 →  M   = métricas(S₀, S₁, B_h, Δ)    indicadores agregados
Fase 4 →  A   = evaluar(M, B_h, B_p, Δ)     motor de reglas
Fase 5 →  informe(M, Δ, B_h, B_p, A)        presentación
```

---

## Fase 1 · Análisis de cambios del backlog

Es el núcleo. Responde a una pregunta previa a cualquier medición: **¿se avanzó sobre el
mismo alcance que se comprometió?**

### Taxonomía de cambios

| Tipo | Qué detecta | ¿Crítico? |
|---|---|---|
| `OBJETIVO_MODIFICADO` | El objetivo del sprint cambió | Siempre |
| `HISTORIA_AGREGADA` | Ingresó una historia no comprometida | Siempre |
| `HISTORIA_RETIRADA` | Se sacó una historia del compromiso | Siempre |
| `HISTORIA_REESTIMADA` | Cambiaron los puntos de una historia | Siempre |
| `PRIORIDAD_MODIFICADA` | Cambió la prioridad MoSCoW | Solo si degrada |
| `ESTADO_MODIFICADO` | Cambió el estado de la historia | Solo si es regresión |
| `TAREA_AGREGADA` | Trabajo emergente | Si ≥ 4 h |
| `TAREA_RETIRADA` | Se eliminó una tarea | No |
| `TAREA_REESTIMADA` | Cambiaron las horas de una tarea | Si \|Δ\| ≥ 4 h |

### Cambio estructural frente a avance normal

Esta distinción evita la falsa alarma más frecuente:

> Que una historia pase de «Pendiente» a «Terminada» es **exactamente lo que se espera**
> que ocurra durante el sprint. No es volatilidad del backlog.

```python
@property
def es_estructural(self) -> bool:
    if self.tipo is TipoCambio.ESTADO_MODIFICADO:
        return self.critico        # solo las REGRESIONES cuentan
    return True
```

Sin esta regla, un sprint perfectamente ejecutado —en el que las cuatro historias
cerraron— reportaría un 100 % de volatilidad y dispararía una alerta de backlog
inestable. Un motor que avisa de más se ignora tan rápido como uno que no avisa.

### *Scope creep*: lo que entra, no el neto

$$\text{scope creep} = \frac{\text{puntos agregados}}{\text{puntos comprometidos inicialmente}}$$

El numerador son los puntos que **ingresaron**, no la variación neta. La razón:

| | Puntos que entran | Puntos que salen | Δ neto | Scope creep |
|---|---|---|---|---|
| Sprint estable | 0 | 0 | 0 | 0 % |
| Sprint alterado | 8 | 8 | **0** | **62 %** |

Ambos sprints tienen delta neto cero. El segundo sufrió una alteración completa de su
alcance. Usar el neto la haría invisible.

### Índice de volatilidad

$$\text{volatilidad} = \frac{|\{\text{historias con al menos un cambio estructural}\}|}{|\text{historias comprometidas}|}$$

Cuenta **historias afectadas**, no cambios. Veinte cambios concentrados en una historia
indican una historia mal refinada; un cambio en cada una de veinte historias indica un
backlog que nadie controla. Son problemas distintos y merecen respuestas distintas.

---

## Fase 2 · Las dos curvas del burndown

### Línea ideal

$$TP_{\text{ideal}}(d) = TP_0 \times \left(1 - \frac{d}{D}\right)$$

donde $TP_0$ es el compromiso inicial, $d$ la jornada y $D$ los días hábiles. **No es
una meta de desempeño diario** sino un patrón de comparación: su utilidad está en que
cualquier separación sostenida señala un fenómeno que merece indagación.

### Reglas de descuento

| Curva | Unidad | Qué descuenta | Forma |
|---|---|---|---|
| Horas | h | El esfuerzo ejecutado cada jornada, **termine o no** la historia | Continua |
| Puntos | pts | Solo historias que satisfacen la Definición de Terminado | Escalonada |

La regla de puntos impide el avance parcial de forma deliberada: una historia ejecutada
al 90 % aporta **cero** al eje vertical. Es una salvaguarda contra la sobreestimación
del progreso, no una limitación del modelo.

### Ajustes de alcance

El trabajo emergente entra como `ajuste_alcance_horas` y **eleva** la curva:

$$TP(d) = TP(d-1) - \text{ejecutado}(d) + \text{ajuste}(d)$$

Por eso una curva que sube no significa que nadie trabajó. Sin la anotación del ajuste,
ese tramo es indistinguible de una jornada perdida — y esa confusión es la que lleva a
diagnosticar mal al equipo.

### Proyección de cierre

$$d_{\text{cierre}} = d_{\text{actual}} + \frac{TP_{\text{actual}}}{v_{\text{media}}}
\qquad v_{\text{media}} = \frac{\text{completado}}{\text{jornadas observadas}}$$

Es una extrapolación lineal. Para un sprint de dos o tres semanas es suficiente y no
finge una precisión que los datos no soportan. Cuando no hay avance del cual extrapolar,
la función devuelve `None` en lugar de un número inventado.

El **ritmo requerido** devuelve `inf` cuando queda trabajo y no quedan jornadas: es la
forma honesta de decir que el compromiso es inalcanzable, en vez de un cero que se leería
como «todo en orden».

---

## Fase 3 · Indicadores

### Los denominadores importan

| Indicador | Fórmula | Denominador |
|---|---|---|
| Cumplimiento | puntos entregados ÷ puntos comprometidos | **Compromiso ORIGINAL** |
| Ejecución | horas ejecutadas ÷ alcance final | **Alcance FINAL** |

La asimetría es intencional:

- El **cumplimiento** se mide contra el compromiso original. Si se midiera contra el
  alcance final, bastaría con retirar del sprint lo que no se alcanzó para exhibir un
  100 %. Es la trampa más común del seguimiento ágil.
- La **ejecución** se mide contra el alcance final porque las horas emergentes son
  trabajo real que alguien hizo y debe contar.

### Brecha esfuerzo–valor

$$\text{brecha} = \frac{\text{horas ejecutadas}}{\text{alcance final}} - \frac{\text{puntos entregados}}{\text{puntos comprometidos}}$$

Mide la distancia entre **trabajar** y **terminar**. En el caso de referencia:

$$0{,}892 - 0{,}619 = +0{,}273$$

Veintisiete puntos porcentuales de esfuerzo que no se convirtieron en valor aceptado.
Es el indicador que ningún tablero convencional muestra y el que explica por qué un
sprint «casi cumplido» no lo estuvo.

---

## Fase 4 · Motor de reglas

Doce reglas declaradas **antes** de la ejecución del sprint. Que estén fijadas de
antemano es lo que impide que la interpretación dependa del ánimo de quien lee el
tablero.

### Reglas sobre el backlog

| Código | Se dispara cuando | Severidad |
|---|---|---|
| `BKL-01` | Se modificó el objetivo del sprint | Crítica |
| `BKL-02` | *Scope creep* > 15 % | Atención / Crítica (> 30 %) |
| `BKL-03` | Se retiraron puntos del compromiso | Crítica |
| `BKL-04` | Volatilidad estructural > 30 % | Atención |
| `BKL-05` | Hay tareas emergentes | Informativa |
| `BKL-06` | Una historia terminada dejó de estarlo | Crítica |

### Reglas sobre el avance

| Código | Se dispara cuando | Severidad |
|---|---|---|
| `AVA-01` | La curva real supera a la ideal en > 10 % del compromiso | Atención / Crítica (> 20 %) |
| `AVA-02` | Hay ≥ 2 jornadas sin avance | Atención |
| `AVA-03` | El ritmo requerido supera en 50 % al observado | Crítica |
| `AVA-04` | Brecha esfuerzo–valor > 20 pp | Crítica |
| `AVA-05` | El alcance se agotó antes del cierre | Informativa |

### Reglas de cierre

| Código | Se dispara cuando | Severidad |
|---|---|---|
| `CIE-01` | Cumplimiento = 100 % al cierre | Informativa |
| `CIE-02` | Cumplimiento < 100 % al cierre | Atención / Crítica (< 80 %) |

Cada alerta lleva tres campos obligatorios: **título** (qué pasa), **evidencia** (los
números que lo sustentan) y **recomendación** (qué hacer). Una alerta sin recomendación
es ruido.

---

## Complejidad

Sea $H$ el número de historias y $T$ el de tareas por historia:

| Fase | Complejidad |
|---|---|
| Análisis de cambios | $O(H \cdot T)$ — índices por diccionario, sin búsquedas anidadas |
| Construcción de series | $O(D)$ sobre los días del sprint |
| Métricas y reglas | $O(H + C)$, con $C$ el número de cambios |

Para los tamaños reales de un sprint (decenas de historias, centenas de tareas) el
análisis completo se ejecuta en milisegundos.
