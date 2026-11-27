# Entrega H4 - Max Elias Mamani Benito

Práctica: 26 de noviembre de 2026, Bolivia (UTC-4).

- [Informe PDF](Informe/Informe_H4.pdf)
- [Correo ejecutivo PDF](Informe/Correo_Gerencia_H4.pdf)
- [Paquete RAR](H4_MAMANI_BENITO_MAXELIAS.rar)

## Misiones y evidencias

| Misión | Resultado | Figuras |
|---|---|---|
| 1. Infraestructura | Alpine 3.24.3, 4 vCPU, 456 MiB utilizables, disco 8 GB y contenedores | 1 a 4 |
| 2. Publicación | Principal público, túnel conectado y acceso desde celular con LTE | 6, 8 y 9 |
| 3. Respaldo | Misma imagen, puertos y nombres distintos, páginas diferenciadas y recursos | 5 a 7 |
| 4. Recuperación | Principal detenido, 502 móvil, túnel nuevo y respaldo recuperado | 10 a 13 |
| 5. Comunicación | Correo ejecutivo adjunto | PDF separado |

En las capturas móviles la dirección aparece abreviada. Falta una imagen adicional con la URL completa visible para satisfacer literalmente ese detalle de la rúbrica.

## Capturas originales

1. [Hostname y CPU; error de ruta de os-release corregido en 04](Evidencias/01_hostname_cpu.png).
2. [Continuación de lscpu](Evidencias/02_cpu_continuacion.png).
3. [RAM, disco y contenedores](Evidencias/03_memoria_disco_contenedores.png).
4. [Alpine Linux 3.24.3](Evidencias/04_sistema_operativo.png).
5. [Ambos contenedores activos y consumo](Evidencias/05_ambos_contenedores_recursos.png).
6. [Sitio principal público](Evidencias/06_web_principal.png).
7. [Sitio de respaldo público](Evidencias/07_web_respaldo.png).
8. [Principal desde celular con LTE](Evidencias/08_celular_principal_lte.png).
9. [Versión y conexión del Quick Tunnel principal](Evidencias/09_tunel_principal.png).
10. [Parada deliberada del principal](Evidencias/10_incidente_principal_detenido.png).
11. [Error 502 desde celular](Evidencias/11_celular_error_502.png).
12. [Respaldo recuperado desde celular](Evidencias/12_celular_respaldo_recuperado.png).
13. [Estado y nuevo túnel de recuperación](Evidencias/13_recuperacion_tunel_estado.png).

## Secuencia del incidente

- Ambos sitios usan nginx:alpine. Contenido en /var/www/mission3/principal y /var/www/mission3/secundario; puertos 8080 y 8081.
- Principal publicado en https://physician-clocks-update-mayor.trycloudflare.com.
- Parada del principal: la terminal muestra 13:06:26; celular con error 502 a las 13:08.
- Se cerró el túnel principal y se abrió uno nuevo hacia http://127.0.0.1:8081.
- Conexión del nuevo túnel a las 13:09:41: https://drawn-upc-prints-nam.trycloudflare.com.
- El celular muestra el respaldo recuperado a las 13:10; a las 13:12:29, principal detenido y respaldo activo.
- La medición desde la marca inicial hasta la comprobación fue aproximadamente 204 segundos, incluida espera para capturas. La prueba técnica previa de 37 segundos pertenece a otra ejecución.

[Registro técnico](Evidencias/registro_recuperacion.json).

## Límites y continuidad

Los dos contenedores comparten una VM; una caída de esa VM afecta a ambos. Los Quick Tunnels generan direcciones temporales y requieren un proceso activo. Se recomienda supervisión, copias del contenido y configuración, URL estable y recuperación en otro servidor.

Las capturas fueron aportadas por el estudiante. La IA ayudó en configuración, diagnóstico, verificación y documentación. No hay una exportación de ActivityWatch para esta entrega. La ampliación grupal de disco de INC-03 es un antecedente diferente; no se presenta como actividad realizada en esta VM.
