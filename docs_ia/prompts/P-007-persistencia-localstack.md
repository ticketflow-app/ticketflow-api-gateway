# P-007

## Identificador del prompt

P-007

## Fecha

2026-11-21

## Objetivo

Añadir persistencia al bucket S3 de LocalStack para que las imágenes subidas no se pierdan al recrear el stack, como parte del arreglo del flujo de imágenes.

## Prompt completo utilizado

```text
"Ahora quiero que arregles el s3 para que permita guardar imagenes y no solo el enlace, esto se supone que dará velocidad, no?"
```

## Archivos de contexto consultados

- `AGENTS.md` de la raíz y de api-gateway (gobernanza §1–10).
- `docker-compose.yml` (servicios `localstack` y `localstack-init`).
- Documentación oficial de LocalStack: `PERSISTENCE=1` guarda snapshots en el volumen
  `/var/lib/localstack` y ofrece `POST /_localstack/state/<service>/save|load`.

## Archivos del proyecto analizados

- `docker-compose.yml` l. 97-127: `localstack/localstack:3`, `SERVICES=s3`, bucket creado por
  `localstack-init` con CORS para `PUT/GET/HEAD` desde `*`.
- Imagen `localstack/localstack:3` (3.8.1): declara `VOLUME /var/lib/localstack`, por lo que el
  volumen ya existe aunque Compose no lo monte explícitamente.

## Resumen de la respuesta generada

- Se probó `PERSISTENCE: "1"` + `volumes: - localstack_data:/var/lib/localstack` y se recreó el
  contenedor: `/var/lib/localstack/state` quedó vacío y el objeto desapareció.
- Se repitió con `docker compose stop/start` (apagado graceful) y con un objeto subido con
  `awslocal s3 cp`: tampoco se restauró. Conclusión: el snapshot de estado no está disponible en la
  edición Community de esta imagen (o requiere licencia Pro), no es un problema del volumen.
- Se revirtió el cambio: el `docker-compose.yml` queda como estaba antes de esta prueba. El arreglo
  funcional de la subida no depende de la persistencia entre recreaciones.

## Propuestas realizadas por la IA

- Opción A: LocalStack Pro con `PERSISTENCE=1` y licencia (`LOCALSTACK_AUTH_TOKEN`). Persistencia
  nativa, pero introduce coste y secreto nuevo.
- Opción B: sustituir la imagen por `gresau/localstack-persist:3` (misma API, guarda el estado en un
  volumen). Cambio de imagen depende de aprobación (§6 de gobernanza).
- Opción C: sincronizar el bucket a un bind mount del host con `aws s3 sync` en el init y al apagar.
  Sin dependencias nuevas, pero más frágil y no cubre apagados abruptos.

## Decisiones pendientes

- Elegir A, B o C (o aceptar que LocalStack es efímero y que la persistencia real se resuelve con
  S3 de AWS en despliegue). Requiere autorización explícita antes de tocar el compose otra vez.

## Autorización humana

- Autorización explícita en el prompt para arreglar la subida de imágenes. Sin autorización para commit/push.

## Cambios aplicados

- Ninguno de forma permanente. Se añadieron `PERSISTENCE=1` y el volumen `localstack_data` solo
  durante la prueba y se revirtieron; `docker compose config` vuelve a no mostrarlos.
- Los objetos subidos durante la verificación se regeneraron con la configuración final (el bucket
  contiene la imagen del evento `Concierto de Prueba LocalStack`).

## Comandos ejecutados

- `docker compose up -d --force-recreate localstack localstack-init`
- `docker compose stop localstack` / `docker compose start localstack`
- `docker exec ticketflow-localstack sh -c 'env | grep -i persist'`
- `docker exec ticketflow-localstack sh -c 'find /var/lib/localstack/state -maxdepth 3 -type f'`
- `docker exec ticketflow-localstack awslocal s3api list-objects-v2 --bucket boletos-imagenes`
- `docker compose config` para confirmar que el compose quedó sin cambios.

## Pruebas realizadas y resultado

- Con `PERSISTENCE=1`: `env` confirmó la variable, pero `state` quedó vacío y `list-objects-v2`
  devolvió solo `RequestCharged: null` tras recrear el contenedor → persistencia no efectiva.
- Sin persistencia (estado final): URL prefirmada + `PUT` → `200`, objeto `Size: 70` visible en S3.
- La imagen Docker de LocalStack declara `VOLUME`, por lo que el volumen `..._localstack_data`
  sigue existiendo como artefacto de Docker, pero no está en el compose.

## Pendientes

- Autorizar una de las opciones A/B/C si se quiere supervivencia entre `docker compose down/up`.

## Estado

PROPUESTA
