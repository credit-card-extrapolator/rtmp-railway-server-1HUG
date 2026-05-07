# Servidor RTMP para Railway

Este proyecto monta un servidor RTMP con NGINX para recibir una señal desde un teléfono con CameraFi Live, USB Camera, Larix u otra app RTMP, y luego verla en vMix/OBS/VLC.

## Archivos incluidos

- `Dockerfile`
- `nginx.conf`
- `railway.json`
- `.dockerignore`

## 1. Subir a GitHub

1. Crea un repositorio nuevo en GitHub.
2. Sube estos archivos al repositorio.
3. En Railway crea un proyecto nuevo.
4. Elige **Deploy from GitHub repo**.
5. Selecciona este repositorio.

## 2. Crear dominio HTTP de prueba

En Railway:

1. Entra al servicio.
2. Ve a **Settings**.
3. En **Networking**, crea un dominio público HTTP.
4. El puerto interno debe ser:

```text
8080
```

Al abrir el dominio web debe salir:

```text
RTMP server activo en Railway
```

Este dominio HTTP NO se usa para transmitir RTMP. Solo sirve para verificar que el contenedor está vivo.

## 3. Activar TCP Proxy para RTMP

En Railway:

1. Entra al servicio.
2. Ve a **Settings**.
3. Busca **Networking**.
4. Activa **TCP Proxy**.
5. Puerto interno:

```text
1935
```

Railway te dará un host y puerto parecido a:

```text
shuttle.proxy.rlwy.net:15140
```

Ese es el dato importante para RTMP.

## 4. Configurar CameraFi Live

En el teléfono, selecciona **Custom RTMP / RTMP personalizado**.

Ejemplo:

```text
RTMP URL: rtmp://shuttle.proxy.rlwy.net:15140/live
Stream Key: camara1
```

No uses el dominio `https://...up.railway.app` para RTMP.

La señal completa queda así:

```text
rtmp://shuttle.proxy.rlwy.net:15140/live/camara1
```

## 5. Recibir en vMix

En vMix:

1. **Add Input**
2. **Stream / SRT**
3. Tipo de corriente:

```text
VLC (RTMP, UDP, RTP, RTSP, TS)
```

4. URL:

```text
rtmp://shuttle.proxy.rlwy.net:15140/live/camara1
```

5. OK.

## 6. Recibir en OBS

En OBS:

1. **Fuentes**
2. **+**
3. **Fuente multimedia / Media Source**
4. Desmarca **Archivo local / Local File**
5. En **Input** coloca:

```text
rtmp://shuttle.proxy.rlwy.net:15140/live/camara1
```

## 7. Ajustes recomendados para datos móviles

Para estabilidad:

```text
720p
30 fps
Bitrate: 2000 a 2500 kbps
Audio: AAC 128 kbps
Keyframe: 2 segundos
```

Para probar 1080p:

```text
1080p
30 fps
Bitrate: 4000 a 6000 kbps
Audio: AAC 128 kbps
Keyframe: 2 segundos
```

Con datos móviles, 720p suele ser más estable.

## Importante

- Railway te da un puerto TCP público propio. No necesariamente será `1935`.
- Usa siempre el host y puerto exactos del TCP Proxy.
- RTMP consume ancho de banda constantemente.
- Para producción larga, revisa costos y límites del plan de Railway.
