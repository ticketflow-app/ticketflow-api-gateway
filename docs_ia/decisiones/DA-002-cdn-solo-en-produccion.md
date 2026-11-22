# DA-002 — No incorporar CDN en el entorno local

## Estado

**PROPUESTA** (2026-11-21). Recomendación: no adoptar. Pendiente de confirmación humana.

## Contexto

Las imágenes de eventos se suben a S3 (LocalStack en desarrollo) y se sirven mediante URL.
La arquitectura de la plataforma ya prevé Cloudflare como CDN/DNS en producción.

## Problema

¿Tiene sentido montar un CDN también en local para acelerar la carga de imágenes?

## Alternativas consideradas

1. **Proxy inverso con caché (Caddy / Nginx / Varnish) delante de LocalStack.**
   Funciona para probar cabeceras e invalidación, pero añade un contenedor, un salto de red y
   una caché que mantener. No reduce la latencia: productor y consumidor están en la misma Host.
2. **Túnel de Cloudflare (cloudflared) hacia LocalStack.**
   Permite probar el CDN real, pero mete ida y vuelta a Internet, cuenta/dominio y hace el
   desarrollo **más lento**, no más rápido.
3. **Sin CDN en local; URLs directas a LocalStack (`:4566`).**
   Cero infraestructura nueva. Cloudflare se usa solo en producción, que es donde aporta valor.

## Recomendación

**Alternativa 3.** No hay ganancia de rendimiento en un escenario single-host. Si en algún
momento se quiere validar el comportamiento de caché (headers, invalidación), hacerlo como
experimento aislado y temporal, no como parte del stack por defecto.

## Ventajas

- Stack local más simple y rápido de arrancar.
- Evita una fuente adicional de inconsistencia (objetos cacheados tras borrar/recrear LocalStack).

## Desventajas

- No se puede validar localmente el comportamiento exacto de Cloudflare; se acepta y se prueba
  en un entorno desplegado.

## Impacto

Ninguno sobre código o configuración: esta decisión documenta **no hacer cambios**. La
implementación de cualquier alternativa requiere autorización humana explícita.
