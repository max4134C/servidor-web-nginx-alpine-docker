# Publicación y recuperación mediante Quick Tunnel

Responsable: Max Elias Mamani Benito. Fecha documentada: 26 de noviembre de 2026 (UTC-4).

## Implementación real

cloudflared 2026.11.2 se ejecuta directamente en Alpine, fuera de Docker. Nginx funciona dentro de Docker.

Túnel del principal documentado:

```sh
cloudflared tunnel --no-autoupdate --url http://127.0.0.1:8080
```

URL de esa ejecución: https://physician-clocks-update-mayor.trycloudflare.com

La figura 9 conserva el PID 29108 y el registro `Registered tunnel connection`. La figura 8 muestra el sitio en el celular con LTE.

## Incidente y recuperación documentados

1. Se guardó la marca de inicio y se detuvo `nginx-principal` (figura 10).
2. Se recargó la URL desde el celular y se observó error 502 (figura 11).
3. Se comprobó que `nginx-respaldo` seguía activo en el puerto 8081.
4. Se cerró el proceso del túnel principal por SSH tras comprobar su línea de ejecución.
5. Se creó un Quick Tunnel dirigido a `http://127.0.0.1:8081`.
6. La nueva conexión se registró a las 13:09:41 y se verificó HTTP 200.
7. El celular mostró el contenido secundario (figura 12); la figura 13 documenta el nuevo túnel y el principal detenido.

URL recuperada: https://drawn-upc-prints-nam.trycloudflare.com

El registro de recuperación está en [Evidencias/registro_recuperacion.json](../Evidencias/registro_recuperacion.json). El procedimiento medido tomó 204 segundos, incluida espera para capturas. No es alta disponibilidad automática.

## Consulta del registro existente

```sh
cat /run/cloudflared-recuperacion-evidencias.pid
grep -E 'trycloudflare.com|Registered tunnel' /var/log/cloudflared-recuperacion-evidencias.log
docker ps -a
```

Son las rutas de la práctica documentada; si el servidor cambia o se reinicia, comprobar primero el estado actual. No se acredita un servicio de inicio automático para cloudflared. Las URL pueden caducar y no constituyen una dirección permanente.

[Índice de evidencias](../EVIDENCIAS.md).
