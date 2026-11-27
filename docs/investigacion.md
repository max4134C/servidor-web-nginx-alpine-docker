# Investigación y decisiones de implementación

## Arquitectura documentada

La petición pública llega a un Quick Tunnel y cloudflared la reenvía al puerto local de la VM. Docker publica ese puerto hacia el puerto 80 del contenedor Nginx. El contenido HTML se encuentra en una carpeta del servidor montada en `/usr/share/nginx/html` como solo lectura.

| Decisión aplicada | Evidencia o motivo |
|---|---|
| nginx:alpine para ambos sitios | Figura 5 muestra misma imagen en los dos contenedores. |
| Puertos 8080 y 8081 | Permiten ejecutar ambos sitios simultáneamente, figura 5. |
| Contenido con identificación principal/secundario | Figuras 6 y 7 diferencian los sitios. |
| cloudflared directamente en Alpine | Figura 9 muestra versión y registro del proceso. No se usa un contenedor de cloudflared en esta práctica. |
| Recuperación manual mediante URL nueva | Figuras 10 a 13 muestran interrupción y recuperación. |

## Límites observados

El secundario comparte el servidor con el principal. La simulación acredita recuperación frente a la parada de un contenedor, no frente a pérdida de la VM. El consumo mostrado es una medición puntual, no un ensayo de carga. La disponibilidad después de un reinicio de VM no fue documentada.

## Contenido del sitio

La página mínima identificada con Max se creó para la práctica. No hay evidencia de `git clone` de una plantilla prediseñada. Si ese requisito aplica, deberá completarse con una plantilla y sus pruebas propias, conservando la atribución y licencia correspondientes.

## Referencia de organización

Se consultó el repositorio https://github.com/cbbeluisfernandocallejasja-svg/servidor-web-nginx-alpine-docker el 26 de noviembre de 2026 como guía de secciones. No se reutilizaron sus capturas, datos de integrantes ni CSV de ActivityWatch.
