# Configuración y reproducción

## Configuración observada

| Contenedor | Imagen | Puerto | Carpeta de origen en la VM |
|---|---|---|---|
| nginx-principal | nginx:alpine | 8080:80 | /var/www/mission3/principal |
| nginx-respaldo | nginx:alpine | 8081:80 | /var/www/mission3/secundario |

Las carpetas se montaron en `/usr/share/nginx/html:ro`. Los HTML reales descargados de la VM están en `../sitio/`.

## Comandos equivalentes para otro entorno

Estos comandos son una guía de reproducción con la configuración documentada, no una transcripción de las capturas de instalación. No se ejecutan automáticamente. Requieren Docker activo, carpetas preparadas, nombres libres y puertos disponibles. No ejecutarlos sobre contenedores existentes con los mismos nombres.

```sh
docker run -d --name nginx-principal -p 8080:80 -v /var/www/mission3/principal:/usr/share/nginx/html:ro nginx:alpine
docker run -d --name nginx-respaldo -p 8081:80 -v /var/www/mission3/secundario:/usr/share/nginx/html:ro nginx:alpine
docker ps
docker stats --no-stream
```

El archivo `docker-compose.yml` propone la misma distribución de puertos con rutas relativas a los HTML de este repositorio. No se ejecutó Compose en la VM durante la práctica; no se presenta como configuración desplegada.

Desde esta carpeta, y solo en otro entorno preparado:

```sh
docker compose config
docker compose up -d
```

La publicación pública se documenta en [Cloudflare](../docs/cloudflare.md).
