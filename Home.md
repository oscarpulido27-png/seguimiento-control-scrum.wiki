# scrum-tracker · Seguimiento y control de proyectos Scrum

> Algoritmo que **analiza los cambios del backlog** y **mide el avance de un sprint**,
> traduciendo ambas cosas en decisiones concretas mediante un motor de reglas.

**Módulo:** Gestión de Proyectos · Maestría en Análisis de Datos y Sistemas Inteligentes
**Institución:** Universidad Santo Tomás, Seccional Bucaramanga
**Autor:** Oscar Pulido Castellanos · **Versión:** 1.0.0

---

## El problema que resuelve

Un gráfico de trabajo pendiente que desciende parece una buena noticia. No siempre lo es.

Si a mitad del sprint se retiró una historia del compromiso, la curva baja sin que nadie
haya trabajado más. Si entró trabajo nuevo, la curva se aplana sin que nadie haya dejado
de trabajar. **En ambos casos el gráfico dice lo contrario de lo que ocurrió**, y quien
lo mira toma la decisión equivocada.

La única forma de distinguir esos casos es comparar dos fotografías del backlog. Eso es
lo que hace este algoritmo, y por eso el análisis de cambios se ejecuta **antes** que
cualquier medición de avance: condiciona la interpretación de todo lo demás.

## Qué produce

| Salida | Contenido |
|---|---|
| **Análisis de cambios** | Altas, bajas, reestimaciones, cambios de prioridad y de estado, tareas emergentes, alteraciones del objetivo — cada uno clasificado por su impacto sobre el alcance |
| **Indicadores** | *Scope creep*, índice de volatilidad, cumplimiento del compromiso, ejecución sobre alcance, **brecha esfuerzo–valor**, velocidad |
| **Dos curvas de burndown** | Horas (consumo de capacidad) y puntos de historia (entrega de valor) |
| **Alertas accionables** | 12 reglas declaradas antes de la ejecución, cada una con evidencia y decisión recomendada |
| **Informes** | Consola (80 columnas), Markdown (wiki o *pull request*) y JSON (integración) |

## Resultado sobre el caso de referencia

El sistema se validó contra el Sprint 1 real del proyecto de grado del autor:

```
Puntos 13/21   ·   Cumplimiento 61,9 %   ·   Ejecución 89,2 %
Brecha esfuerzo–valor +27,3 %
```

Esa brecha de 27 puntos porcentuales es el hallazgo: el gráfico de horas sugería un
sprint casi cumplido; el de puntos mostró que solo se entregó el 62 % del valor. Un
único indicador habría llevado a proyectar para el sprint siguiente una velocidad que
el equipo nunca demostró tener.

## Índice de la wiki

| Página | Contenido |
|---|---|
| [Arquitectura](Arquitectura) | Capas, dependencias y decisiones de diseño |
| [Lógica del algoritmo](Logica-del-algoritmo) | El algoritmo paso a paso, con sus fórmulas |
| [Instalación y despliegue](Instalacion-y-despliegue) | Requisitos, instalación, Docker e integración continua |
| [Guía de uso](Guia-de-uso) | Línea de comandos y uso como biblioteca |
| [Formato de datos](Formato-de-datos) | Esquema JSON de entrada, campo por campo |
| [Casos de prueba](Casos-de-prueba) | Las 203 pruebas automatizadas, desglosadas |
| [Valor empresarial](Valor-empresarial) | Cómo esta herramienta apoya la toma de decisiones |
| [Referencia de API](Referencia-de-API) | Clases y funciones públicas |

## Estado del proyecto

| Indicador | Valor |
|---|---|
| Pruebas automatizadas | **203** (177 unitarias · 26 de integración) |
| Cobertura de código | **99 %** |
| Dependencias externas | **ninguna** (solo biblioteca estándar) |
| Versiones de Python | 3.10 · 3.11 · 3.12 |
| Análisis estático | `ruff` sin hallazgos |
