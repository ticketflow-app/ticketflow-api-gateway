# P-008 — Análisis: ¿CDN en el entorno local?

- **Fecha:** 2026-11-21
- **Estado:** PROPUESTA
- **Decisión asociada:** `DA-002-cdn-solo-en-produccion.md` (PROPUESTA)

## Objetivo

Decidir si tiene sentido incorporar un CDN en el stack local para servir las imágenes de
eventos almacenadas en S3/LocalStack.

## Prompt del usuario (resumen literal)

> "Es posible tener un cdn en local? o crees que es mejor no? eso solo como una decisión."

## Contexto consultado

- `docker-compose.yml` (LocalStack en `:4566`, frontend en `:3000`, Grafana en `:3001`).
- `ticketflow-catalog-service/docs_ia/contexto/contrato_api.md` (URL prefirmada de subida).
- `ticketflow-frontend/docs_ia/prompts/P-006-subida-imagenes-s3.md`.
- Arquitectura de la plataforma: Cloudflare previsto solo para CDN/DNS en producción.

## Resumen de la respuesta

Sí es posible (proxy inverso con caché delante de LocalStack, o un túnel de Cloudflare), pero
**no se recomienda**: en local todo está en la misma máquina, por lo que no hay distancia de red
que ahorrar; se añade un salto, una caché que invalidar y, con el túnel, un viaje a Internet que
empeora la latencia. La decisión recomendada es **no incorporar CDN en local** y usar las URLs
directas de LocalStack; Cloudflare queda reservado para producción.

## Propuestas / pendientes

- `DA-002`: propuesta "no adoptar CDN local", sin cambios de infraestructura.
- No se agregaron contenedores ni dependencias. Cualquier cambio requeriría autorización.
