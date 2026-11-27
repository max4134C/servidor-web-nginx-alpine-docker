# Servidor web Nginx con Alpine Linux y Docker

**Max Elias Mamani Benito · Sistemas Operativos H4 · 26 de noviembre de 2026**

Implementación documentada de un sitio estático con Nginx, publicación temporal en Internet y recuperación manual mediante un contenedor secundario. Organización inspirada en el [repositorio de referencia](https://github.com/cbbeluisfernandocallejasja-svg/servidor-web-nginx-alpine-docker); los resultados y las 13 capturas corresponden a la práctica de Max.

## 1. Responsable y alcance

| Responsable confirmado | Participación |
|---|---|
| Max Elias Mamani Benito | Práctica individual, ejecución de bloques para evidencias y capturas de terminal, navegador y celular, con asistencia de IA |

No se han confirmado otros integrantes ni roles de cuadrilla. La página publicada es una página mínima creada para la práctica y ya disponible antes de las pruebas de recuperación; no se acredita la clonación de una plantilla externa ni la validación del docente.

## 2. Objetivo

Publicar el sitio mediante `nginx:alpine`, verificar acceso externo, preparar un respaldo en otro puerto y documentar la recuperación tras detener el principal.

## 3. Investigación

[Decisiones y arquitectura](docs/investigacion.md). El servicio usa dos contenedores, archivos HTML montados en solo lectura y cloudflared ejecutado directamente en Alpine.

## 4. Infraestructura comprobada

| Recurso | Resultado |
|---|---|
| Sistema | Alpine Linux 3.24.3 |
| Hostname | max-elias-mamani-benito |
| CPU | 4 vCPU |
| RAM | 456 MiB utilizables, aproximadamente 500 MB nominales |
| Disco virtual | 8 GB |
| Principal | nginx-principal, host 8080 hacia contenedor 80 |
| Secundario | nginx-respaldo, host 8081 hacia contenedor 80 |
| Imagen | nginx:alpine en ambos |
| Túnel | cloudflared 2026.11.2 directamente en Alpine |

## 5. Configuración y publicación

- [Configuración y comandos de reproducción](configuracion/README.md)
- [Compose equivalente propuesto](configuracion/docker-compose.yml): archivo de reproducción, no ejecutado durante la práctica.
- [Publicación y recuperación con Cloudflare](docs/cloudflare.md)
- [HTML del principal](sitio/principal/index.html) y [respaldo](sitio/respaldo/index.html)

## 6. Pruebas y evidencias

[Índice de las 13 capturas originales](EVIDENCIAS.md).

- Infraestructura: figuras 1 a 4.
- Ambos Nginx y consumo: figura 5.
- Sitios públicos: figuras 6 y 7.
- Principal en celular con LTE y túnel: figuras 8 y 9.
- Principal detenido y error 502 móvil: figuras 10 y 11.
- Respaldo recuperado y nuevo túnel: figuras 12 y 13.

## 7. Bitácora y problemas

[Bitácora y continuidad](docs/bitacora.md). La recuperación documentada tomó aproximadamente **204 segundos**, incluida coordinación y captura de evidencias. La prueba técnica previa de 37 segundos pertenece a otra ejecución.

## 8. IA y ActivityWatch

- [Asistencia de IA y decisiones contrastadas](docs/uso-ia.md).
- [Estado de ActivityWatch](activitywatch/README.md): no hay exportación disponible para esta entrega; no se utiliza el reporte de terceros.

## 9. Resultados y pendientes

Ambos sitios se publicaron y se comprobaron. Al detener el principal, el celular mostró error 502. Se cerró su túnel, se publicó el respaldo con una URL nueva y el celular mostró el servicio recuperado. A las 13:12:29 del 26 de noviembre, el principal permanecía detenido y el respaldo activo. Ese es un estado histórico documentado, no una garantía de disponibilidad actual.

Pendientes: captura móvil adicional con URL completa (Chrome la abrevia), evidencia de plantilla externa si el docente la exige, confirmación de integrantes/roles y validación docente. No hay exportación de ActivityWatch ni comprobación posterior a reiniciar la VM. Las URL Quick Tunnel son temporales y los dos contenedores comparten la misma VM.

## Entrega

- [Informe PDF con capturas](Informe/Informe_H4.pdf)
- [Correo ejecutivo en PDF](Informe/Correo_Gerencia_H4.pdf)
- [RAR de la práctica](H4_MAMANI_BENITO_MAXELIAS.rar)

No se incluyen contraseñas, tokens ni capturas de los autores del repositorio de referencia. El contenido técnico se documentó con asistencia de IA.
