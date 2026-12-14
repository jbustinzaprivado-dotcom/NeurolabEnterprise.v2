# Estado de NeuroLab Enterprise

Qué hay y qué falta, en una página. Se **reescribe** al cerrar cada tarea: aquí no se acumula historia.

**Actualizado:** 2026-12-14. Ese día se instaló desde cero, con SQLite: 114 pruebas pasan, 1 se omite y 1 falla (ver abajo). La web compila. No se probaron PostgreSQL, Keycloak ni el flujo en el navegador.

## Hoy

- Los 10 módulos (M01 a M10) funcionan. Entrenan las redes Feedforward, recurrentes (LSTM/GRU) y convolucionales.
- Último cambio: 2026-11-12, peso de clases y umbral de alerta en clasificación.
- Última migración: `0003`. La CI de ese commit terminó en verde.

## Pendiente

- **Fijar las versiones de `services/api/requirements.txt`.** Casi ninguna está fijada. Con FastAPI 0.168.1 falla `test_published_contract_matches_the_code[openapi.json]`: la única diferencia es un `format: binary` nuevo en la subida de datasets. No afecta al funcionamiento, pero la próxima CI puede fallar.
- Publicar en Render, que además da HTTPS (§11): faltan las cuentas. Guía en [despliegue-render.md](operations/despliegue-render.md).
- Probar Docker de punta a punta.
- Configurar alertas en Prometheus.
- La GAN se diseña y valida, pero no entrena (§18).
- Textos desactualizados: la guía operativa dice 102 pruebas, y `services/api/README.md` dice que solo entrena Feedforward.

## Para volver a usarlo en un equipo nuevo

1. Keycloak 26.8.1 descomprimido donde lo busca `infra/keycloak/iniciar.ps1`, y Java 21 o superior.
2. `infra\postgres\crear_base.ps1` (crea las bases que falten y un `.env` nuevo).
3. `.\run.bat`.
