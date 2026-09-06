# Valor empresarial

## De qué decisión estamos hablando

El seguimiento y el control son operaciones distintas. El **seguimiento** es medición:
observar lo que ocurre. El **control** es decisión: ajustar lo que se desvía. La mayoría
de los tableros ágiles resuelve bien la primera y deja la segunda al criterio de quien
mira la pantalla — un criterio que varía entre personas, entre días y entre estados de
ánimo.

Esta herramienta cierra esa brecha: fija las reglas de interpretación **antes** de la
ejecución, de modo que el mismo patrón produzca siempre el mismo diagnóstico y la misma
recomendación.

## El problema económico

Considérese una situación real y frecuente. Al día 15 de un sprint de tres semanas, el
tablero muestra:

> **89,2 % del esfuerzo ejecutado.**

La lectura natural es «casi lo logramos». Con esa lectura, el equipo planifica el sprint
siguiente asumiendo una velocidad equivalente. Y ahí empieza el problema, porque el otro
número dice otra cosa:

> **61,9 % del valor entregado.**

Las horas se consumieron, pero se dispersaron en una historia que nunca alcanzó la
Definición de Terminado. La velocidad real del equipo no es la que sugieren las horas.
Planificar el siguiente sprint con la cifra equivocada produce un segundo sprint
incumplido, y así sucesivamente: el error se acumula.

La **brecha esfuerzo–valor** que este algoritmo calcula —27,3 puntos porcentuales en
este caso— es el indicador que hace visible ese desajuste. Ningún tablero convencional
lo muestra.

## Las cuatro decisiones que la herramienta habilita

### 1. Renegociar el alcance a tiempo, no al final

La regla `AVA-03` compara el ritmo requerido contra el observado y se dispara **durante**
el sprint, no en la retrospectiva:

> «Quedan 30 horas y 3 jornadas: exige 10 h/día frente a las 4 h/día observadas hasta
> hoy. Renegociar el alcance AHORA, priorizando el cierre completo de las historias de
> mayor prioridad. Terminar tres historias es preferible a dejar cinco al noventa por
> ciento.»

El valor económico es directo: cinco historias al 90 % entregan **cero**. Tres historias
al 100 % entregan tres. La decisión de recortar tomada en el día 10 vale mucho más que
la misma decisión tomada en el día 15.

### 2. Detectar el ingreso de alcance antes de que se normalice

El *scope creep* rara vez llega como una decisión explícita. Llega como «esto es
pequeño, entra sin problema», repetido cuatro veces. Al final del sprint nadie recuerda
que el compromiso original era otro, y el equipo carga con la culpa de un incumplimiento
que no le corresponde.

La regla `BKL-02` cuantifica el ingreso y lo atribuye. La conversación deja de ser «¿por
qué no cumplieron?» y pasa a ser «entraron 8 puntos que no estaban comprometidos; ¿de
dónde salieron y quién los autorizó?». Es una conversación distinta y mucho más útil.

### 3. Impedir que el descope encubierto falsee el tablero

Es la trampa más común del seguimiento ágil: se retira del sprint la historia que no se
alcanzó y el tablero exhibe un 100 % de cumplimiento. Todo el mundo contento, y la
capacidad real del equipo sigue sin conocerse.

El algoritmo mide el cumplimiento **siempre contra el compromiso original**, de modo que
retirar una historia no mejora el indicador — lo empeora, y además dispara `BKL-03`.
La consecuencia práctica es que la velocidad histórica del equipo se vuelve confiable, y
con ella la planificación de todo lo que venga después.

### 4. Distinguir un impedimento de una jornada improductiva

Una curva plana admite dos lecturas opuestas: el equipo no trabajó, o el equipo estuvo
bloqueado. Diagnosticar mal esa diferencia tiene consecuencias muy distintas —una lleva
a presionar a las personas, la otra a resolver una dependencia—.

La columna `ajuste_alcance_horas` y el campo `impedimento` separan ambos casos, y las
reglas `AVA-02` y `BKL-05` los reportan por separado con recomendaciones opuestas.

## Alineación con el marco de trabajo

| Principio de Scrum | Cómo lo soporta la herramienta |
|---|---|
| **Control del proceso empírico** | Transparencia (las dos curvas y todos los cambios), inspección (el informe diario), adaptación (las recomendaciones accionables) |
| **Ciclo PHVA de Deming** | La velocidad observada de un sprint recalibra el compromiso del siguiente. Verificado en `TestCicloDeMejoraContinua` |
| **Sprint Review** | El informe en Markdown es evidencia objetiva de qué se completó y qué no, con la trazabilidad del compromiso original |
| **Sprint Retrospective** | El análisis de cambios responde con datos a «¿qué no salió bien?»: si el problema fue el refinamiento, la volatilidad lo muestra |
| **Impediment Log** | Los impedimentos del registro diario se cruzan con las jornadas planas de la curva |

## Aplicación al análisis de datos

Los proyectos de análisis de datos tienen dos características que agravan el problema
que esta herramienta resuelve.

**El alcance es intrínsecamente incierto.** Nadie sabe cuántas iteraciones necesitará un
modelo hasta alcanzar la métrica objetivo. El trabajo emergente no es una anomalía sino
la norma, de modo que medirlo de forma sistemática —en lugar de absorberlo en silencio—
es la única manera de estimar con realismo.

**El avance es difícil de observar.** Un modelo entrenado no es un entregable visible
como una pantalla o un informe. Sin una Definición de Terminado estricta y sin una curva
que solo descienda cuando esa definición se cumple, el progreso se declara de forma
subjetiva. La curva de puntos escalonada es incómoda a propósito: obliga a terminar.

## Retorno

| Costo | Beneficio |
|---|---|
| Actualizar dos archivos JSON al cierre de cada jornada (≈ 5 minutos) | Detección de desviaciones con días de antelación, no al cierre |
| Congelar la fotografía de planificación (una sola vez por sprint) | Trazabilidad del compromiso frente a lo entregado |
| Integrar el análisis en la canalización de CI (una configuración) | Alerta automática sin que nadie tenga que acordarse de mirar |

El costo de operación es de minutos por día. El costo de descubrir en el día 15 lo que
podía saberse en el día 8 se mide en sprints completos.

## Límites

Conviene ser explícito sobre lo que la herramienta **no** hace:

- **No sustituye las ceremonias.** El informe alimenta la revisión y la retrospectiva;
  no las reemplaza. Las decisiones las toman las personas.
- **No mide calidad ni satisfacción del cliente.** Mide compromiso, alcance y avance.
  Un sprint puede cumplir el 100 % y entregar algo que el cliente rechaza.
- **No predice más allá de una extrapolación lineal.** Para dos o tres semanas es
  suficiente; para horizontes mayores, fingiría una precisión que los datos no soportan.
- **Depende de la disciplina del registro.** Datos diarios mal diligenciados producen
  informes puntualmente correctos y sustantivamente falsos. Ninguna herramienta arregla
  eso.
