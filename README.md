# Pontia MLOps — Predicción de Ingresos (Adult Census Income)

[![Build Model](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/build.yml/badge.svg)](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/build.yml)
[![Integration](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/integration.yml/badge.svg)](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/integration.yml)
[![Deploy](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/deploy.yml/badge.svg)](https://github.com/Joakamakaka1/pontia-mlops-gcortina/actions/workflows/deploy.yml)

## 👥 Integrantes

| Nombre | Rol |
|--------|-----|
| Guillermo Cortina | Desarrollo y MLOps |

## 📌 Enlaces rápidos

- **API en producción (Render):** [https://pontia-mlops-tutorial.onrender.com/docs](https://TU-SERVICIO.onrender.com/docs)
- **Problemas conocidos y soluciones:** [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)

---

## 📋 Descripción del Proyecto

Este repositorio implementa un flujo completo de **MLOps** sobre el dataset [Adult Census Income](https://archive.ics.uci.edu/ml/datasets/adult) de UCI. El objetivo del modelo es predecir si una persona gana más o menos de 50K USD anuales a partir de variables sociodemográficas.

El proyecto cubre las tres etapas fundamentales del ciclo de vida MLOps:

1. **Integración Continua (CI):** Tests unitarios automáticos con cobertura en cada Pull Request.
2. **Build Continuo:** Entrenamiento del modelo, validación de rendimiento y registro de artefactos como GitHub Release.
3. **Despliegue Continuo (CD):** API FastAPI servida en Render que descarga dinámicamente los artefactos del último Release.

---

## 📁 Estructura del Repositorio

```
pontia-mlops-gcortina/
├── .github/
│   └── workflows/
│       ├── integration.yml    # Pipeline CI: tests unitarios + cobertura en PRs
│       ├── build.yml          # Pipeline Build: entrena modelo, ejecuta model_tests, publica Release
│       └── deploy.yml         # Pipeline Deploy: dispara despliegue en Render via webhook
├── src/                       # Código fuente del entrenamiento
│   ├── __init__.py
│   ├── main.py                # Orquestador: descarga datos, entrena, evalúa y guarda artefactos
│   ├── data_loader.py         # Carga y preprocesamiento del dataset Adult Income
│   ├── model.py               # Definición y entrenamiento del RandomForestClassifier
│   └── evaluate.py            # Evaluación del modelo (accuracy, classification report)
├── unit_tests/                # Tests unitarios (ejecutados en la pipeline de integración)
│   ├── test_data_loader.py    # Tests sobre carga y preprocesamiento de datos
│   ├── test_model.py          # Tests sobre el entrenamiento del modelo
│   └── test_evaluate.py       # Tests sobre la función de evaluación
├── model_tests/               # Tests de validación del modelo entrenado
│   └── test_model.py          # Verifica carga del .pkl, forma de predicciones y accuracy mínima
├── deployment/                # Carpeta raíz del servicio de producción en Render
│   ├── requirements.txt       # Dependencias exclusivas de la API (fastapi, uvicorn, etc.)
│   └── app/
│       ├── __init__.py
│       └── main.py            # API FastAPI: /health, /predict, /metrics
├── models/                    # Carpeta para artefactos entrenados (ignorada por .gitignore)
├── data/                      # Carpeta para datasets descargados (ignorada por .gitignore)
├── .python-version            # Fija la versión de Python a 3.10 (pyenv / Render)
├── render.yaml                # Blueprint IaC para el servicio en Render
├── requirements.txt           # Dependencias de entrenamiento y testing
├── pytest.ini                 # Configuración de pytest
├── .gitignore                 # Archivos excluidos del control de versiones
├── TROUBLESHOOTING.md         # Documentación de problemas encontrados y soluciones
└── README.md                  # Este archivo
```

---

## ⚙️ Pipelines de CI/CD (GitHub Actions)

### 1. `integration.yml` — Integración Continua

- **Se ejecuta en:** Pull Requests y `workflow_dispatch` (manual).
- **Qué hace:**
  1. Checkout del código.
  2. Configura Python 3.10 e instala dependencias desde `requirements.txt`.
  3. Ejecuta `pytest` sobre `unit_tests/` con cobertura de código (`--cov`).
  4. Publica los resultados como comentario en la PR (solo si el trigger es un PR).
  5. Si los tests fallan, la pipeline falla — lo que bloquea el merge gracias al Ruleset configurado en GitHub.

### 2. `build.yml` — Entrenamiento y Registro del Modelo

- **Se ejecuta en:** Push a `main` y `workflow_dispatch`.
- **Qué hace:**
  1. Descarga el dataset Adult Income desde UCI.
  2. Entrena el modelo ejecutando `python src/main.py`.
  3. Ejecuta los `model_tests` para validar que el artefacto generado cumple los criterios.
  4. Publica los artefactos (`model.pkl`, `scaler.pkl`, `encoders.pkl`) como un GitHub Release versionado.

### 3. `deploy.yml` — Despliegue en Render

- **Se ejecuta en:** `workflow_dispatch` (solo manual).
- **Qué hace:**
  1. Lanza un webhook POST a Render usando el secreto `RENDER_DEPLOY_HOOK`.
  2. Render recibe la señal, reconstruye el servicio desde `deployment/` y levanta la API.

---

## 🔐 Secretos y Variables de Entorno

| Ubicación | Variable | Propósito |
|-----------|----------|-----------|
| GitHub Secrets | `RENDER_DEPLOY_HOOK` | URL del webhook de Render para disparar despliegues |
| GitHub Secrets | `GITHUB_TOKEN` | Token automático de GitHub Actions para publicar Releases |
| Render Env Vars | `GITHUB_REPO` | Repositorio origen (formato `usuario/repo`) para descargar artefactos |
| Render Env Vars | `GITHUB_TOKEN` | Personal Access Token para autenticar llamadas a la API de GitHub y evitar rate-limiting |

---

## 💻 Ejecución Local

### Entrenamiento del modelo

```bash
# Clonar el repositorio
git clone https://github.com/Joakamakaka1/pontia-mlops-gcortina.git
cd pontia-mlops-gcortina

# Crear entorno virtual
python -m venv .venv
source .venv/bin/activate   # En Windows: .venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Descargar datos (si no existen)
mkdir -p data/raw
curl -o data/raw/adult.data https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.data
curl -o data/raw/adult.test https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.test

# Entrenar el modelo
python src/main.py

# Ejecutar tests unitarios
PYTHONPATH=src pytest unit_tests/ --cov=model --cov=evaluate --cov=data_loader
```

### Levantar la API en local

```bash
cd deployment
pip install -r requirements.txt

# Configurar variables de entorno
export GITHUB_REPO="Joakamakaka1/pontia-mlops-gcortina"
export GITHUB_TOKEN="ghp_tu_token_aqui"

# Arrancar el servidor
uvicorn app.main:app --reload --port 8000
```

---

## 🧪 Ejemplos de Inferencia

Una vez la API esté corriendo (local o en Render), puedes probar con estos payloads:

**Predicción de ingreso <=50K (esperado: `[0]`)**
```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 25,
    "workclass": "Private",
    "fnlwgt": 226802,
    "education": "11th",
    "education-num": 7,
    "marital-status": "Never-married",
    "occupation": "Machine-op-inspct",
    "relationship": "Own-child",
    "race": "Black",
    "sex": "Male",
    "capital-gain": 0,
    "capital-loss": 0,
    "hours-per-week": 40,
    "native-country": "United-States"
  }'
```

**Predicción de ingreso >50K (esperado: `[1]`)**
```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 45,
    "workclass": "Private",
    "fnlwgt": 159449,
    "education": "Masters",
    "education-num": 14,
    "marital-status": "Married-civ-spouse",
    "occupation": "Prof-specialty",
    "relationship": "Husband",
    "race": "White",
    "sex": "Male",
    "capital-gain": 14084,
    "capital-loss": 0,
    "hours-per-week": 50,
    "native-country": "United-States"
  }'
```

> 💡 Para probar contra Render, sustituye `http://127.0.0.1:8000` por la URL de tu servicio desplegado.

---

## ⏪ Proceso de Rollback

Si se detecta un defecto en producción tras un despliegue, existen dos mecanismos de restauración:

### Opción A — Rollback vía Git (recomendado)

```bash
# 1. Identificar el commit problemático
git log --oneline -5

# 2. Revertir el commit (crea un nuevo commit de reversión)
git revert <commit-hash>

# 3. Hacer push a main
git push origin main

# 4. Esto dispara automáticamente la pipeline de build, que genera
#    un nuevo Release con el modelo anterior. Después, se ejecuta
#    manualmente la pipeline de deploy para actualizar Render.
```

Este enfoque mantiene el historial de Git limpio y trazable, ya que la reversión queda documentada como un commit adicional.

### Opción B — Rollback manual desde Render

1. Acceder al dashboard de Render → seleccionar el servicio.
2. Ir a la pestaña **"Deploys"**.
3. Localizar el último despliegue exitoso (previo al fallo).
4. Hacer clic en **"Rollback to this deploy"**.

Render restaurará la imagen anterior de forma inmediata sin necesidad de tocar el código.

---

## 📜 Rulesets de GitHub configurados

Para proteger la rama `main`, se han configurado las siguientes reglas:

- ✅ Restricción de eliminaciones (`restrict deletions`)
- ✅ Bloqueo de force push (`block force pushes`)
- ✅ Checks de estado obligatorios (`require status checks to pass`)
- ✅ Rama actualizada antes de merge (`require branches to be up to date`)
- ✅ Job de integración como check requerido
