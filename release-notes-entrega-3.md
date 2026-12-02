# Entrega 3 — GD Market

**Tag:** `entrega-3` · **Fecha:** 02/12/2026

## Funcionalidades nuevas

- **033 · Tests de arquitectura:** reglas que verifican las capas (controller → service → repository), sin ciclos entre paquetes, convenciones de nombres y sin `System.out`/`printStackTrace`.
- **034 · Auditoría con AOP:** un aspecto (AspectJ) registra las operaciones relevantes en `logs/audit.log`, con correlation id por request.
- **035 · Actuator y Prometheus:** Micrometer con registry de Prometheus en `/actuator/prometheus` (solo ADMIN o API key). Latencia y errores HTTP.
- **036 · Métricas de negocio:** `BusinessMetrics` registra las métricas `gdmarket_*`: órdenes creadas y rechazadas, trades, tokens y volumen, duración del recálculo de cotizaciones y llamadas a fuentes externas. Las órdenes y los trades se cuentan cuando la transacción hace commit.
- **037 · Ranking para alta frecuencia:** caché en Redis por estrategia, liga, posición y página, que se vacía al recalcular o al cambiar la estrategia activa.

## Observabilidad

- `observability/docker-compose.yml` levanta Prometheus (puerto 9090) y Grafana (puerto 3000).
- Prometheus lee `/actuator/prometheus` cada 15 segundos con el header `X-API-KEY`, que sale de un Docker secret.
- Grafana arranca con el datasource y el dashboard "GD Market" ya configurados.

## Cómo levantarlo

1. Levantar el back y el front como en el README.
2. `docker compose up -d` dentro de `observability/`.
3. Operar un par de órdenes y mirar el dashboard en `localhost:3000`.

## Problemas conocidos y pendientes

- El dashboard muestra "No data" hasta que ocurre la primera operación.
- Las métricas no tienen pantalla en el front: se consultan en Grafana.
