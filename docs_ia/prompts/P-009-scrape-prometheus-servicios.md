# P-009 — Scrape de Prometheus para inventario y catálogo

- **Fecha:** 2026-11-21
- **Estado:** IMPLEMENTADO
- **Relacionado:** `DA-003` (APROBADA), `DA-010` y `P-022` de `ticketflow-inventory-service`,
  `P-001` de `ticketflow-load-test`

## Objetivo

Que Prometheus deje de auto-scrapearse y recoja métricas de inventario y catálogo para el
siguiente informe de pruebas de carga.

## Prompt del usuario

> Autorización inicial: "Fase A + B (Recommended)" y "Si es posible incluso las 3" formatos
> visuales, sin ejecutar pruebas de carga. Autorización posterior ("sigue con eso que falta"):
> ejecutar la corrida que completó la comparativa del informe.

## Documentos consultados

- `AGENTS.md` de este repo (gotcha: "Sin `/actuator/prometheus`", solo `/actuator/metrics`).
- `prometheus.yml` y `docker-compose.yml` de este repo.
- `docs_ia/contexto/plan_de_pruebas_carga_local.md` del repo de carga (R5 y §5).

## Archivos analizados

- `prometheus.yml`: único job `prometheus`, sin targets de servicios.
- `docker-compose.yml`: `ticketflow-inventory-service` y `ticketflow-catalog-service` comparten
  red y escuchan en 8082 dentro del contenedor.

## Cambios aplicados

- `prometheus.yml`: jobs `inventory-service` y `catalog-service`, ambos con
  `metrics_path: /actuator/prometheus` y etiqueta `service`.
- `docker-compose.yml`: el comentario que decía que las localidades se resolvían por HTTP se
  cambió por la nota de que llegan por Kafka (DA-009). No se tocó ninguna variable de entorno.
- Documentos: `DA-003`, este `P-009` y los README de decisiones y prompts.

## Comandos ejecutados

```powershell
docker compose up -d --build --force-recreate inventory-service prometheus
```

## Pruebas y resultados

- Prometheus recreado con la configuración nueva.
- `GET http://localhost:9090/api/v1/targets?state=active`:
  - `prometheus` → `up`
  - `catalog-service` → `up`
  - `inventory-service` → `up`
- `/actuator/prometheus` de inventario expone contadores propios y métricas JVM/HTTP.
- Corrida de verificación autorizada después (`sigue con eso que falta`): la instantánea de
  `http_server_requests_seconds_count` mostró **0 GET** a `/localidades` en catálogo durante
  321.362 lecturas de disponibilidad de inventario, y 3 POST de alta de eventos del setup.

## Pendientes

- El propio gateway sigue sin `/actuator/prometheus`; no era necesario para este objetivo.
- Dashboard Grafana y cAdvisor (Fase C) quedan fuera del alcance autorizado.
