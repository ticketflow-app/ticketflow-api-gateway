# DA-003 — Scrape de Prometheus para inventario y catálogo

## Estado

**APROBADA** (autorización humana del 2026-11-21: "Fase A + B"). Implementada el 2026-11-21
en el working tree, sin commit ni push; registrada en `P-009`.

## Contexto

`prometheus.yml` solo define el job `prometheus` (`localhost:9090`), por lo que Prometheus se
auto-scrapea. El plan de pruebas de carga del repo `ticketflow-load-test` marca en su R5 que la
observabilidad está incompleta: solo `catalog-service` expone `/actuator/prometheus` y nadie lo
scrapea. La AGENTS de este repo también registra la ausencia de `/actuator/prometheus` en el
gateway.

## Problema

- No hay series HTTP/JVM de los servicios en Prometheus.
- El informe de carga no puede contrastar las llamadas de inventario a catálogo antes y después
  de DA-009, ni atribuir picos de latencia a GC o a Kafka.

## Alternativas consideradas

1. **Mantener solo `docker stats` y k6.** Suficiente para CPU/RAM por contenedor, acierto y
   invariante; insuficiente para diagnóstico interno.
2. **Añadir jobs estáticos de scrape para servicios ya contenedorizados (seleccionada).** No
   añade dependencias al gateway; reutiliza los endpoints que ya exponen catálogo e inventario.
3. **Service discovery de Prometheus vía Eureka.** Más dinámico, pero añade configuración y un
   mecanismo nuevo sin beneficio en el stack local de 14 contenedores.

## Recomendación

Aplicar la alternativa 2 con `metrics_path: /actuator/prometheus` y targets
`ticketflow-inventory-service:8082` y `ticketflow-catalog-service:8082`. La dependencia que hace
posible el endpoint de inventario se documenta en `DA-010` de `ticketflow-inventory-service`.

## Ventajas

- Cierra la brecha R5 del plan de carga sin cambiar código del gateway.
- Permite ver `http.server.requests` de catálogo caer a cero en las rutas de localidades.
- Permite correlacionar picos de latencia con `jvm_gc_pause` del inventario.

## Desventajas / riesgos

- Targets estáticos: si cambian los nombres de contenedor hay que actualizar `prometheus.yml`.
- No aporta CPU/RAM por proceso (para eso haría falta cAdvisor, Fase C no autorizada).

## Impacto

- `prometheus.yml`: dos nuevos `scrape_configs`.
- `docker-compose.yml`: solo se corrigió un comentario obsoleto sobre la URL de catálogo.
- Sin cambios en rutas, filtros, rate limit ni JWT del gateway.
