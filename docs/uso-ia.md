# Uso de IA y herramientas

## Declaración de asistencia

La IA ayudó a configurar y verificar los contenedores y los túneles, diagnosticar problemas de acceso, interpretar resultados y preparar los documentos. Max Elias Mamani Benito ejecutó los bloques solicitados para las capturas de PuTTY y aportó las capturas de navegador y celular. No se declara trabajo sin asistencia.

La evidencia principal son las capturas originales. Los registros técnicos complementan la explicación y no se presentan como capturas.

## ActivityWatch

No se dispone de una exportación de ActivityWatch para esta entrega. No se infieren tiempo total de trabajo, pausas ni nivel de autonomía a partir de datos inexistentes.

## Seguridad de la entrega

No se incorporan contraseñas, tokens de acceso ni archivos privados de credenciales. Las capturas corresponden a la VM y al sitio del estudiante.

## Recomendaciones de IA contrastadas

Registro retrospectivo de recomendaciones y acciones acreditadas en esta conversación; no sustituye el prompt exacto del docente ni una conversación de cuadrilla.

| Recomendación | Decisión | Motivo y contraste |
|---|---|---|
| Usar principal y respaldo Nginx con nombres y puertos distintos | Aceptada | Figura 5 muestra nginx:alpine en 8080 y 8081; figuras 6 y 7 muestran contenido diferente. |
| Utilizar Quick Tunnel para acceso público | Aceptada | Figura 9 registra la conexión; figura 8 muestra el sitio en celular con LTE. |
| Abrir los sitios por la IP privada del laboratorio | Adaptada | El estudiante informó que no tenía acceso a la LAN. Se publicaron URL públicas, capturadas en figuras 6 y 7. |
| Verificar la caída desde datos móviles antes de recuperar | Aceptada | Figura 11 muestra error 502 con LTE. |
| Crear un túnel nuevo al respaldo | Aceptada | Figuras 12 y 13 muestran recuperación y nueva URL; registro HTTP 200. |

## Prompt y conversación de cuadrilla

Se utilizó esta conversación de asistencia individual. No se ha aportado el prompt exacto del docente ni un enlace de conversación compartida de la cuadrilla; no se afirma haber cumplido ese requisito grupal. Incorporar la referencia correcta cuando esté disponible, sin publicar credenciales ni conversaciones privadas sin revisar.

## Periodo de ActivityWatch

No se conoce si ActivityWatch estuvo disponible en la estación durante el trabajo. Si existió un registro, exportar únicamente el periodo pertinente, revisar los datos privados e indicar inicio, fin, zona horaria, estación y limitaciones. Instalarlo después no reconstruye retroactivamente una jornada no registrada.
