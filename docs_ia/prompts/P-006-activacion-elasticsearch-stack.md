# P-006

## Identificador del prompt

P-006

## Fecha

2026-11-21

## Objetivo

Activar Elasticsearch en el stack local (compose del gateway) y valorar el impacto en rendimiento, manteniendo la trazabilidad de la interacción.

## Prompt completo utilizado

```text
"Primero que todo, empieza generar documentación de prompt y asi a partir de ahora en todo lo que hagamos. Segundo, activa elasticsearch, consideras que aumentará el rendimiento?"
```

## Archivos de contexto consultados

- `AGENTS.md` (raíz y del gateway) — gobernanza §1, §2, §6, §8, §10.
- `docs_ia/contexto/arquitectura/arquitectura.md` — resiliencia y circuit breaker.
- `ticketflow-catalog-service/docs_ia/decisiones/DA-001-estructura-nomenclatura-y-extensiones.md` — ES opcional, aprobado como extensión del catálogo.
- `ticketflow-catalog-service/docs_ia/prompts/P-003-auditoria-elasticsearch.md` y `P-004-activacion-elasticsearch.md`.

## Archivos del proyecto analizados

- `docker-compose.yml` (l. 165-201: entorno y `depends_on` de `catalog-service`; l. 178: `ELASTICSEARCH_ENABLED: "false"`; l. 203+: `prometheus`).
- `ticketflow-catalog-service/docker-compose.yml` (l. 54-63: imagen `elasticsearch:9.1.0`, `discovery.type=single-node`, `xpack.security.enabled=false`).
- `ticketflow-catalog-service/src/main/resources/application.yml` (l. 110-112).
- `ticketflow-catalog-service/src/main/java/.../infrastructure/config/SearchConfig.java`.

## Resumen de la respuesta generada

- Elasticsearch ya está implementado solo en `catalog-service` y hoy está desactivado.
- Valoración de rendimiento: **no mejora el rendimiento global**; mejora la búsqueda textual con `q` a escala. Sin `q`, las listas siguen usando PostgreSQL + Redis; las reservas no se ven afectadas. Añade ~512 MiB–1 GB de RAM y CPU de indexación, con riesgo de reducir el margen del catálogo bajo carga.
- Cambios necesarios en este repo: añadir el servicio `elasticsearch` al compose y activar las variables del catálogo. Sin nuevas dependencias Maven.

## Propuestas realizadas por la IA

- Servicio `elasticsearch`: imagen `docker.elastic.co/elasticsearch/elasticsearch:9.1.0`, `container_name: ticketflow-elasticsearch`, `discovery.type=single-node`, `xpack.security.enabled=false`, `ES_JAVA_OPTS=-Xms512m -Xmx512m`, puerto `9200:9200`, healthcheck sobre `/_cluster/health`.
- En `catalog-service`: `ELASTICSEARCH_ENABLED=true`, `ELASTICSEARCH_URIS=http://elasticsearch:9200`, `REINDEX_ON_STARTUP=true` y dependencia `elasticsearch: service_healthy`.
- No añadir volumen persistente en esta activación (se propondrá por separado).
- Durante la verificación apareció un bloqueo en `catalog-service`: dos beans candidatos a `EventSearchPort` al activar ES. Se corrigió en ese repo con `ElasticsearchIndexAdapter` y `@Primary` (documentado en `catalog-service/P-004`); era necesario para que el stack arrancara.

## Decisiones pendientes

- Ninguna: autorización explícita del usuario en el prompt actual.

## Autorización humana

- "activa elasticsearch" + "empieza generar documentación de prompt y así a partir de ahora en todo lo que hagamos".

## Cambios aplicados

- `docker-compose.yml`: nuevo servicio `elasticsearch` (imagen `docker.elastic.co/elasticsearch/elasticsearch:9.1.0`, `container_name: ticketflow-elasticsearch`, single-node, `xpack.security.enabled=false`, `ES_JAVA_OPTS=-Xms512m -Xmx512m`, puerto `9200:9200`, healthcheck `/_cluster/health`).
- `docker-compose.yml` → `catalog-service`: `ELASTICSEARCH_ENABLED=true`, `ELASTICSEARCH_URIS=http://elasticsearch:9200`, `REINDEX_ON_STARTUP=true` y `depends_on.elasticsearch: service_healthy`.
- Sin cambios en `pom.xml`, rutas ni filtros del gateway.

## Comandos ejecutados

- `Start-Process 'C:\Program Files\Docker\Docker\Docker Desktop.exe'` (daemon detenido al inicio).
- `docker compose config --quiet`, `docker compose up -d`, `docker compose up -d --build catalog-service`.
- `docker exec ticketflow-elasticsearch curl -fsS .../_cluster/health`, `/_cat/indices?v`, `/eventos/_count?pretty`.
- `Invoke-WebRequest http://localhost:8080/api/eventos?q=rock&size=3`.

## Pruebas realizadas y resultado

- `docker compose config` válido; stack levantado con `elasticsearch` healthy.
- Cluster ES `green`, 1 nodo; índice `eventos` con 6 documentos.
- `catalog-service` arranca y registra `Search index rebuilt with 6 published events`.
- Búsqueda `GET /api/eventos?q=rock` vía gateway → `200`, 1 resultado coherente con la consulta directa a ES.
- Sin prueba de carga en esta sesión.

## Pendientes

- Volumen persistente para ES y medición de rendimiento con dataset representativo (fuera de esta activación).
- Reindexar el grafo de `api-gateway` tras el cambio del compose.

## Estado

IMPLEMENTADO
