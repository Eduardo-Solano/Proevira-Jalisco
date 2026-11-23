# VIRALES Jalisco (Proevira-Jalisco)

**Sistema de Vigilancia Epidemiológica, Predicción Municipal Explicable y Orientación Ciudadana** para **Dengue, Influenza y COVID-19** en la **Región Centro de Jalisco** (12 municipios).

VIRALES Jalisco integra un pipeline automatizado de tratamiento de datos clínicos, modelos predictivos explicables con **SHAP**, un **Backend central en FastAPI**, un **Panel Web epidemiológico en Streamlit** para personal médico/administrativo y una **App Móvil *offline-first* en Flutter** para orientación ciudadana.

---

## Características Principales

### 1. Tratamiento de Datos Epidemiológicos (ETL)
- Procesamiento de archivos CSV oficiales de **Dengue, Influenza y COVID-19** tanto por lotes (`scripts/limpieza.py`) como desde el panel web (`POST /api/v1/datasets/import`).
- Validación de estructura y codificación (`UTF-8` / `Latin-1`) con deduplicación de archivos mediante hash **SHA-256** (`HTTP 409` en duplicados).
- Filtrado estricto a **casos confirmados** (`1, 2, 3`), **12 municipios de la Región Centro** y deduplicación por `ID_REGISTRO`.
- Construcción de la serie temporal limpia `data/clean/casos_municipio_semana.csv` alineada a lunes ISO, preservando el rango histórico real de cada enfermedad junto con defunciones y 4 grupos de edad (`0-14`, `15-44`, `45-64`, `65+`).
- Actualización atómica en disco (`os.replace`) y recarga en caliente del motor de inferencia (`inference_engine.reload()`) sin reiniciar el servidor.

### 2. Modelo Predictivo Explicable (IA)
- **Tres modelos `RandomForestRegressor` independientes** (uno por patología: Dengue, Influenza y COVID-19) empaquetados en `model/artifacts/modelo_rf.pkl`.
- **30 variables por municipio** construidas sin fuga de datos hasta la semana `t`: 8 rezagos semanales y sus transformaciones `log1p`, medias móviles y tendencias (4 y 8 semanas), tasas por grupo etario, defunciones acumuladas y estacionalidad (`seno`/`coseno`).
- **Validación cronológica:** partición temporal 80/20 sin fuga de objetivo `t+1`, selección de hiperparámetros con `TimeSeriesSplit` (5 folds), backtesting en `model/backtest.py` y comparación cuantitativa frente a persistencia y `SARIMA(1,0,1)`.
- **Clasificación local de riesgo:** 4 niveles (`bajo`, `medio`, `alto`, `crítico`) calibrados con cuantiles históricos propios (`p50`, `p75`, `p90`) de cada municipio y patología.
- **Explicabilidad clínica:** cálculo local de importancia de variables mediante **`shap.TreeExplainer`** para respaldar las decisiones del personal médico.

### 3. Backend Central (`FastAPI`)
- Única fuente de verdad para clientes Web y Móvil a través de una API REST (`/api/v1/*`, con documentación interactiva Swagger en `/docs` y ReDoc en `/redoc`).
- Canal **WebSocket** (`/ws/alerts`) para difusión instantánea de alertas sanitarias validadas.
- Persistencia relacional mediante **SQLAlchemy** compatible con **SQLite** (entorno local) y **PostgreSQL** (producción).
- Cálculo de unidades médicas cercanas del catálogo **CLUES** usando distancia geoespacial **Haversine** (`backend/core/geo.py`).

### 4. Panel Web Epidemiológico (`Streamlit`)
- Diseñado para perfiles **`medico`** y **`funcionario`**.
- Vistas integradas (`web/views/`): **Panorama (`resumen.py`)**, **Mapa de riesgo (`mapa.py`)**, **Predicciones y SHAP (`predicciones.py`)**, **Alertas con enfoque *Human-in-the-Loop* (`alertas.py`)**, **Reportes (`reportes.py`)**, **Carga de datasets (`datos.py`)** y **Administración de usuarios (`admin.py`)**.
- Revisión y aprobación humana de borradores predictivos antes de emitir alertas hacia la app móvil.

### 5. App Móvil Multiplataforma *Offline-First* (`Flutter`)
- Orientada a **`paciente`** (ciudadanía) y **`medico`** en Android e iOS.
- Persistencia local en **SQLite (`sqflite`)** para consultar alertas, catálogo CLUES y registrar seguimiento de síntomas aun sin conexión.
- Sincronización automática e idempotente mediante identificador único local (`id_local` UUID) para evitar duplicados ante reintentos de red.
- Geolocalización de unidades médicas cercanas mediante `geolocator` y `flutter_map` (OpenStreetMap).

### 6. Seguridad y Control de Acceso
- Autenticación con tokens **JWT (`HS256`)** y contraseñas cifradas con **`bcrypt`** (con soporte opcional para Firebase Admin SDK).
- Control de acceso basado en roles (**RBAC**): `paciente`, `medico` y `funcionario`.
- Registro médico sujeto a verificación manual por un administrador (`verificado: false` → `true`).
- Recuperación de contraseña para cuentas web con código temporal de 6 dígitos firmado con **HMAC**, límite de intentos y envío SMTP (ver `docs/recuperar_contrasena.md`).

---

## Arquitectura del Sistema

```text
[1. FUENTES DE DATOS (CSV Oficiales)]
    SINAVE / DGE  |  Datos Abiertos Salud  |  CLUES (DGIS)
                              │ (ETL: scripts/limpieza.py o POST /datasets/import)
                              ▼
[2. DATOS LIMPIOS Y MODELO PREDICTIVO (Python)]
    casos_municipio_semana.csv + clues.csv + municipios.geojson
    RandomForestRegressor (3 patologías) + SHAP (TreeExplainer) -> modelo_rf.pkl
                              │
                              ▼
[3. PERSISTENCIA (SQLAlchemy)]
    SQLite (local) / PostgreSQL (producción)
    Tablas: municipios | predicciones | alertas | borradores | clues | usuarios | sintomas | importaciones
                              │
                              ▼
[4. BACKEND CENTRAL — FASTAPI (ÚNICA FUENTE DE VERDAD)]
    API REST /api/v1/*  |  JWT + RBAC  |  InferenceEngine + SHAP
    WebSocket /ws/alerts  |  Deduplicación SHA-256 / UUID  |  Haversine CLUES
                    ┌─────────┴─────────┐
                    │ HTTP/JSON + WS    │ HTTP/JSON + WS
                    ▼                   ▼
[5A. PANEL WEB (Streamlit)]      [5B. APP MÓVIL (Flutter)]
    Mapas, SHAP, alertas,           Alertas en vivo, síntomas offline
    datasets y administración       (sqflite) y mapa de clínicas CLUES
    Roles: funcionario / médico     Roles: paciente / médico
```

---

## Stack Tecnológico

| Capa | Tecnologías principales |
| :--- | :--- |
| **Datos e IA** | Python, `pandas`, `numpy`, `scikit-learn` (`RandomForestRegressor`), `shap`, `statsmodels` (`SARIMAX`), `joblib` |
| **Backend** | `FastAPI`, `Uvicorn`, `SQLAlchemy`, `Pydantic`, `PyJWT`, `passlib`/`bcrypt`, WebSockets |
| **Base de Datos** | `PostgreSQL` (producción) / `SQLite` (desarrollo local) |
| **Panel Web** | `Streamlit`, `Folium`, `Plotly`, `requests`, `websocket-client` |
| **App Móvil** | `Flutter` (Dart), `sqflite`, `geolocator`, `flutter_map`, `web_socket_channel`, `http` |
| **Pruebas y Despliegue** | `pytest`, `Docker Compose` |

---

## Estructura del Repositorio

```text
Proevira-Jalisco/
├── README.md
├── .env.example                     # Plantilla de variables de entorno
├── docker-compose.yml               # Orquestación local de backend y panel web
├── data/
│   ├── raw/                         # CSVs clínicos crudos (excluidos de Git)
│   └── clean/
│       ├── casos_municipio_semana.csv
│       ├── clues.csv
│       └── municipios.geojson
├── scripts/
│   └── limpieza.py                  # Limpieza y agregación semanal ISO
├── model/
│   ├── train.py                     # Entrenamiento reproducible, tuning y evaluación
│   ├── backtest.py                  # Backtest de origen móvil por enfermedad
│   ├── notebook_entrenamiento.ipynb # Análisis exploratorio y modelado
│   ├── artifacts/                   # modelo_rf.pkl, feature_names.json, metricas.json
│   └── docs/                        # Documentación y gráfica shap_summary.png
├── backend/
│   ├── main.py                      # Aplicación FastAPI, CORS, routers y startup
│   ├── config.py                    # Configuración vía variables de entorno
│   ├── requirements.txt
│   ├── db/                          # database.py, models.py, seed.py
│   ├── api/                         # auth, predictions, alerts, clues, symptoms, dashboard, datasets, system
│   ├── core/                        # inference.py, security.py, password_recovery.py, geo.py
│   ├── schemas/                     # Contratos Pydantic de entrada y salida
│   └── ws/                          # manager.py (broadcast WebSocket)
├── web/
│   ├── app.py                       # Entrada del panel Streamlit y navegación
│   ├── api_client.py                # Cliente HTTP/JWT hacia el backend
│   ├── auth_ui.py                   # Login, registro médico y recuperación de acceso
│   ├── browser_session.py           # Gestión de sesiones web persistentes
│   ├── views/                       # resumen, mapa, predicciones, alertas, reportes, datos, admin
│   └── requirements.txt
├── mobile/
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart
│       ├── config.dart
│       ├── api/                     # Cliente REST y WebSocket
│       ├── auth/                    # Autenticación móvil
│       ├── local_db/                # SQLite offline y cola de sincronización
│       ├── models/                  # Modelos de dominio
│       └── screens/                 # Pantallas de paciente, médico, mapa CLUES, síntomas y alertas
├── tests/                           # Suite automatizada con pytest (API E2E, RBAC, web y recuperación)
└── docs/
    └── recuperar_contrasena.md      # Documentación del flujo SMTP/HMAC de recuperación
```

---

## Módulos de la API (`/api/v1`)

La especificación completa e interactiva de todos los endpoints está disponible en `/docs` (Swagger UI) y `/redoc` al ejecutar el backend.

| Módulo | Prefijo | Funcionalidades principales |
| :--- | :--- | :--- |
| **Autenticación y Usuarios** | `/auth` | Login JWT, registro de pacientes y médicos, verificación de médicos, administración de usuarios (`/users`) y recuperación de contraseña (`/forgot-password`, `/verify-recovery-code`, `/reset-password`). |
| **Predicciones e IA** | `/predictions` | Predicción puntual con caché (`/predictions`), lote de 12 municipios (`/bulk`), historial y proyección (`/history`, `/history/region`) y explicabilidad local SHAP (`/explain`). |
| **Alertas y Tiempo Real** | `/alerts`, `/ws/alerts` | Consulta, emisión, edición y baja de alertas sanitarias; generación y revisión de borradores predictivos (*Human-in-the-Loop*); canal WebSocket en vivo `/ws/alerts`. |
| **Unidades Médicas CLUES** | `/clues` | Búsqueda de unidades cercanas por coordenadas con Haversine (`/nearest`), detalle por clave (`/clues/{clues_id}`) y catálogo municipal. |
| **Síntomas (Offline)** | `/symptoms` | Registro idempotente por `id_local` UUID, historial personal (`/mine`) y resumen agregado anónimo (`/summary`). |
| **Dashboard** | `/dashboard` | Resumen epidemiológico (`/summary`), indicadores clave (`/kpis`), datos de mapa de calor (`/heatmap`) e incidencia móvil (`/mobile-incidence`). |
| **Datasets** | `/datasets` | Consulta de historial de cargas e importación de nuevos CSV con validación, hash SHA-256 y recarga en caliente (`/import`). |
| **Sistema** | `/health`, `/version`, `/model/metrics` | Estado del servicio y del modelo cargado, versión/rango temporal activo y métricas de evaluación exportadas. |

---

## Marco Normativo Mexicano

- **LFPDPPP (Protección de Datos Personales):** Los reportes ciudadanos expuestos en el panel epidemiológico se manejan de forma agregada y anonimizada, aplicando el principio de minimización y sin almacenar CURP ni datos identificativos innecesarios.
- **NOM-004-SSA3-2012 (Expediente Clínico):** La aplicación móvil opera estrictamente como **asistente de orientación ciudadana** y no sustituye un expediente clínico ni un diagnóstico médico profesional.
- **NOM-017-SSA2-2012 y Ley General de Salud:** Alineación metodológica con los lineamientos de vigilancia epidemiológica (SINAVE) y clasificación semanal de enfermedades transmisibles.

---

## Ejecución y Configuración

### Variables de entorno
Copia `.env.example` a `.env` y ajusta los valores necesarios (`DATABASE_URL`, `JWT_SECRET_KEY`, `CORS_ORIGINS`, `API_BASE_URL`, `WS_BASE_URL` y credenciales `SMTP_*` para recuperación de contraseña).

### Ejecución local
```bash
# 1. (Opcional) Regenerar dataset limpio y artefactos del modelo
python scripts/limpieza.py && python model/train.py

# 2. Poblar base de datos inicial y levantar el Backend FastAPI
python backend/db/seed.py && uvicorn backend.main:app --reload --port 8000

# 3. Levantar el Panel Web Streamlit (en otra terminal)
streamlit run web/app.py
```

### Ejecución con Docker Compose
```bash
docker compose up --build
```
- Backend FastAPI: `http://127.0.0.1:8000` (Swagger en `http://127.0.0.1:8000/docs`)
- Panel Web Streamlit: `http://127.0.0.1:8501`

### Sesiones del Panel Web
- Al recargar el navegador, el panel recupera la sesión activa y mantiene la vista seleccionada.
- La sesión expira por inactividad según `WEB_SESSION_IDLE_MINUTES` (30 minutos por defecto) o al vencer el token JWT del backend.
- Los datos de sesión se almacenan localmente en `web/.sessions.sqlite3` (configurable mediante `WEB_SESSION_STORE`, excluido de Git).

### Pruebas automatizadas
```bash
pytest
```
