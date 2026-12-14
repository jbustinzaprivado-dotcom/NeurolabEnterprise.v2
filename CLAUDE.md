# NeuroLab Enterprise: guía para Claude Code

Plataforma web para diseñar, entrenar, evaluar, versionar y aprobar redes neuronales con TensorFlow/Keras. Proyecto académico (PIAD-427, Semana 12). Responder en español, con explicaciones sencillas.

**Estado actual y pendientes: `docs/ESTADO.md`.** Leerlo al empezar; es corto. El resto, solo cuando haga falta.

## Reglas

- **Manda el Documento Maestro de Desarrollo** (PDF fuera del repositorio, citado como §N), también sobre lo que pida el usuario. Si algo lo contradice, decirlo citando la sección antes de hacerlo. Solo donde el documento no especifica se recomienda y el usuario decide.
- **No presentar atajos como equivalentes al documento** (por ejemplo, SQLite en lugar de PostgreSQL).
- Las decisiones propias se anotan en `docs/architecture/arquitectura.md` §8, con su motivo.
- **Commit y push solo cuando el usuario lo pida.** Mensajes `tipo(área): descripción` en español, **sin Co-Authored-By**. Nunca subir `.env` ni contraseñas reales.
- **No mezclar** con `NeuroLab-EnterPrise` (otro avance) ni con `NeuroLab-Esencial` (versión reducida): son repositorios aparte.
- Los permisos los decide siempre la API (`services/api/app/modules/permissions.py`); la interfaz solo oculta.
- Quien entrena una versión no puede aprobarla.
- Lo que no se probó se dice; no se marca como hecho.

## Sesiones y gasto de tokens

- **Una sesión por tarea.** Al terminar, actualizar `docs/ESTADO.md` y cerrar. También cerrar si el contexto pasa de ~100 mil tokens, sin cortar una tarea a medias.
- **Buscar con Grep y leer solo esa sección**, no documentos enteros:

| Para saber | Dónde |
|---|---|
| Qué exige el documento y si se cumple | `services/api/README.md`, "Cumplimiento del Documento Maestro" |
| Arquitectura, roles, flujos y seguridad | `docs/architecture/arquitectura.md` |
| Tablas y retención | `docs/architecture/modelo-de-datos.md` |
| Cómo se usa un módulo (M01 a M10) | `docs/manual-de-usuario.md` |
| Instalar, configurar, respaldar, probar | `docs/operations/guia-operativa.md` |
| Publicar en Render | `docs/operations/despliegue-render.md` |

- No abrir `docs/api/openapi.json` (127 KB; buscar por ruta) ni `package-lock.json`.
- Leer por partes: `features/reports/model.ts`, `EvaluationPage.tsx`, `app/demo/catalog.py`, `jobs/runner.py` y las hojas de `apps/web/src/styles/`.
- Durante el trabajo, correr solo las pruebas del módulo tocado; todas (2 a 3 minutos), una vez al final.

## Estructura

- `apps/web/`: React + TypeScript + Vite. Un módulo por carpeta en `src/features/`; `e2e/` con Playwright.
- `services/api/`: FastAPI. `app/modules`, `app/repositories/models.py` (tablas), `app/demo` (datos demo), `tests`.
- `workers/training/`: **el worker real** (TensorFlow/Keras). `services/workers/` solo tiene archivos vacíos: no trabajar ahí.
- `infra/`: `migrations` (Alembic), `postgres`, `keycloak`, `docker`, `render`, `demo`.
- Si cambia la API: ejecutar `services/api/scripts/exportar_contratos.py` y revisar los cambios de `docs/api`.

## Comandos (PowerShell)

| Para | Carpeta | Comando |
|---|---|---|
| Abrir todo (http://localhost:5173) | raíz | `.\run.bat` |
| Pruebas de la API y el worker | `services\api` | `..\..\venv\Scripts\python -m pytest -q` |
| Una parte | `services\api` | `..\..\venv\Scripts\python -m pytest tests\unit -q` |
| Migraciones al día | `services\api` | `..\..\venv\Scripts\python -m alembic check` |
| Compilar la web | `apps\web` | `npm run build` |
| Flujo completo en el navegador | `apps\web` | `npm run e2e` |

- Sin `.env`, las pruebas usan SQLite temporal. Con `.env`, **borran y recrean** la base `neurolab_test`.
- `infra\postgres\crear_base.ps1` lo ejecuta el usuario: pide la contraseña de `postgres` y cambia las de los usuarios `neurolab` y `keycloak`.
