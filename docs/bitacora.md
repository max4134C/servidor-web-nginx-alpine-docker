# Bitácora y continuidad

Responsable: Max Elias Mamani Benito. Fecha: 26 de noviembre de 2026. Zona horaria: Bolivia (UTC-4).

| Etapa | Resultado documentado |
|---|---|
| Infraestructura | Alpine 3.24.3; 4 vCPU; 456 MiB utilizables; disco 8 GB |
| Publicación | Principal en 8080, cloudflared 2026.11.2 y acceso público |
| Respaldo | Nginx en 8081 con la misma imagen; ambos sitios y consumo capturados |
| Incidente | Terminal a las 13:06:26 muestra parada del principal; celular a las 13:08 muestra 502 |
| Recuperación | Nuevo túnel conectado a las 13:09:41; respaldo visible en celular a las 13:10 |
| Comprobación final | A las 13:12:29, principal detenido y respaldo activo |

La medición desde la marca inicial hasta la comprobación fue 204 segundos e incluye coordinación y toma de capturas. La prueba técnica previa de 37 segundos pertenece a otra ejecución y no a esta secuencia.

## Entrega al siguiente operador

- Verificar el estado actual antes de intervenir: `docker ps -a` y `docker stats --no-stream`.
- Contenido del principal: `/var/www/mission3/principal`; respaldo: `/var/www/mission3/secundario`.
- La recuperación documentada usó https://drawn-upc-prints-nam.trycloudflare.com. La URL puede caducar.
- Falta la captura móvil adicional con dirección completa visible.
- La publicación es temporal; acordar supervisión, una URL estable y respaldo fuera de esta VM para continuidad real.
- No modificar Proxmox ni otros servidores como parte de esta entrega.

## Dificultades y decisiones documentadas

| Dificultad | Decisión y resultado |
|---|---|
| Ruta inicial `/os-release` incorrecta | Ejecutar `/etc/os-release`; figura 4 confirma Alpine. |
| Sin acceso a la LAN del laboratorio durante las capturas web | Utilizar URL públicas de Quick Tunnel; figuras 6 y 7. |
| Automatización de PuTTY bloqueada por la herramienta | El estudiante ejecutó los bloques y aportó las capturas reales. |
| Chrome abrevia la URL en el celular | Conservar las capturas originales e identificar la URL en registros y pies; pedir captura adicional. |
| Documentación grupal de otro repositorio no correspondía a esta VM | Crear un repositorio propio con los resultados reales de Max, sin atribuirle ampliaciones de almacenamiento de terceros. |

