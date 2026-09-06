# Instalación y despliegue

## Requisitos

| Requisito | Versión | Nota |
|---|---|---|
| Python | ≥ 3.10 | Usa `match`-free pero sí sintaxis de tipos `X \| Y` |
| Dependencias de ejecución | **ninguna** | Solo biblioteca estándar |
| Dependencias de desarrollo | `pytest`, `pytest-cov`, `ruff` | Solo para la suite de pruebas |

## Instalación

### Opción 1 · Desde el repositorio (recomendada)

```bash
git clone https://github.com/<usuario>/scrum-tracker.git
cd scrum-tracker

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -e ".[dev]"
```

La instalación editable (`-e`) registra el comando `scrum-tracker` en el entorno y
permite editar el código sin reinstalar.

### Opción 2 · Sin instalar nada

El paquete es ejecutable tal cual, porque no tiene dependencias:

```bash
git clone https://github.com/<usuario>/scrum-tracker.git
cd scrum-tracker
python -m scrum_tracker -i examples/sprint1_planificacion.json \
                        -a examples/sprint1_cierre.json
```

### Opción 3 · Google Colab

```python
!git clone https://github.com/<usuario>/scrum-tracker.git
%cd scrum-tracker
!python -m pytest -q
!python -m scrum_tracker -i examples/sprint1_planificacion.json \
                        -a examples/sprint1_cierre.json
```

## Verificación de la instalación

```bash
pytest -q                                   # 203 pruebas deben pasar
pytest --cov=scrum_tracker --cov-report=term-missing
ruff check scrum_tracker tests              # sin hallazgos
```

Salida esperada:

```
203 passed in 0.34s
TOTAL   846   11   99%
```

Si `pytest` no encuentra el paquete, se está ejecutando desde otro directorio: la
configuración `pythonpath = ["."]` de `pyproject.toml` asume la raíz del repositorio.

## Despliegue

### Como herramienta de línea de comandos

```bash
pip install .
scrum-tracker -i planificacion.json -a cierre.json --formato markdown -o informe.md
```

### Como biblioteca en otro proyecto

```python
from scrum_tracker import analizar_desde_archivos

resultado = analizar_desde_archivos("planificacion.json", "cierre.json")
if resultado.hay_alertas_criticas:
    notificar_al_scrum_master(resultado.como_markdown())
```

### En integración continua

El repositorio incluye `.github/workflows/ci.yml`, que en cada *push* y cada *pull
request*:

1. ejecuta el análisis estático con `ruff`;
2. ejecuta las 203 pruebas sobre Python 3.10, 3.11 y 3.12;
3. genera el informe del sprint de referencia;
4. publica ese informe como artefacto descargable.

El **modo estricto** permite convertir una alerta crítica en un fallo del flujo:

```yaml
- name: Control del sprint
  run: |
    python -m scrum_tracker -i backlog/planificacion.json \
                            -a backlog/actual.json --estricto
```

Códigos de salida:

| Código | Significado |
|---|---|
| `0` | Análisis completado sin alertas críticas |
| `1` | Análisis completado **con** alertas críticas (solo con `--estricto`) |
| `2` | Error de formato o de dominio en los datos de entrada |

### Ejecución programada

Un análisis diario al cierre de la jornada, con el informe publicado en la wiki:

```yaml
on:
  schedule:
    - cron: "0 23 * * 1-5"     # 23:00 UTC, de lunes a viernes
```

### Contenedor

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir .
ENTRYPOINT ["scrum-tracker"]
```

```bash
docker build -t scrum-tracker .
docker run --rm -v "$PWD/datos:/datos" scrum-tracker \
  -i /datos/planificacion.json -a /datos/cierre.json
```

## Estructura del repositorio

```
scrum-tracker/
├── scrum_tracker/            Paquete
│   ├── __init__.py           API pública
│   ├── __main__.py           python -m scrum_tracker
│   ├── dominio.py            Entidades y reglas de negocio
│   ├── cambios.py            Análisis de cambios del backlog
│   ├── burndown.py           Series de trabajo pendiente
│   ├── metricas.py           Indicadores
│   ├── alertas.py            Motor de reglas
│   ├── serializacion.py      JSON ⇄ dominio
│   ├── informe.py            Presentación
│   ├── servicio.py           Orquestación
│   └── cli.py                Línea de comandos
├── tests/                    203 pruebas
├── examples/                 Datos del sprint de referencia
├── docs/                     Esta wiki
├── .github/workflows/ci.yml  Integración continua
└── pyproject.toml            Empaquetado y configuración
```

## Publicación de la wiki en GitHub

La wiki de GitHub es un repositorio Git independiente:

```bash
git clone https://github.com/<usuario>/scrum-tracker.wiki.git
cp docs/*.md scrum-tracker.wiki/
cd scrum-tracker.wiki
git add . && git commit -m "Documentación técnica v1.0.0" && git push
```

El nombre del archivo define la URL: `Logica-del-algoritmo.md` se publica como
`.../wiki/Logica-del-algoritmo`. `Home.md` es la portada y `_Sidebar.md` la barra
lateral de navegación.
