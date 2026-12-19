# Cámara (Genius Eye 110)

## Resumen

La webcam USB **Genius Eye 110** fue detectada y probada por CLI en Raspberry Pi 5. La captura de frames por V4L2 se completó correctamente, pero la visualización en `qv4l2` (OpenGL) no mostró imagen visible en Raspberry Pi Connect (**CAM-001**).

## Datos verificados (2026-12-19)

| Campo | Valor verificado |
|---|---|
| USB ID | `093a:2468` |
| Fabricante | Pixart Imaging, Inc. |
| Nombre del dispositivo | SoC PC-Camera |
| Identificación V4L2 | CIF Single Chip |
| Controlador | `pac207` |
| Módulo del kernel | `gspca_pac207` |
| Versión del driver reportada | `6.18.39` |
| Nodo de video | `/dev/video0` |
| Formato nativo | `P207` (GSPCA PAC207, compressed) |
| Resoluciones admitidas | `176x144`, `352x288` |
| Resolución activa en inspección | `352x288` |
| FPS medidos (muestras) | `17.99`, `17.86`, `17.95`, `18.00`, `17.91` |
| FPS promedio aproximado | `17.94` |
| v4l-utils | `1.30.1-1` |
| usbutils | `1:018-2` |
| qv4l2 | `1.30.1-1` |

## Controles de imagen disponibles

| Control | Rango | Valor por defecto observado | Observación |
|---|---:|---:|---|
| `brightness` | 0-255 | 46 | Disponible |
| `exposure` | 3-90 | 5 | Manual reportada como inactiva con ganancia automática habilitada |
| `gain_automatic` | bool | habilitado | Habilitado por defecto |
| `gain` | 0-31 | 7 | Manual reportada como inactiva con ganancia automática habilitada |

## Pruebas ejecutadas (comprobadas)

Comandos ejecutados exitosamente:

```bash
lsusb
lsmod | grep -E 'gspca|pac207'
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --all
v4l2-ctl -d /dev/video0 --list-formats-ext
v4l2-ctl -d /dev/video0 --list-ctrls
```

Prueba de streaming (exitosa, 100 frames):

```bash
timeout 30s v4l2-ctl -d /dev/video0 \
  --stream-mmap=3 \
  --stream-count=100 \
  --stream-to=/dev/null
```

## Incidencia abierta CAM-001

- **Síntoma:** `qv4l2` reconoce el dispositivo y contabiliza fotogramas (~17.90 FPS), pero la ventana de captura OpenGL no muestra imagen visible mediante Raspberry Pi Connect.
- **Contexto observado:** el dispositivo se abrió en modo *wrapped* y con formato `RGB3` emulado.
- **Impacto:** no se puede confirmar aún visualización/captura útil para el flujo gráfico/remoto desde esa prueba.
- **Estado:** Abierta (pendiente de verificación).

### Hipótesis pendientes de verificar
- Problema de renderizado OpenGL en escritorio remoto (Raspberry Pi Connect).
- Problema de conversión desde formato nativo `P207` a RGB en la ruta de visualización.

## Procedimiento de diagnóstico reproducible (base)

1. Confirmar enumeración USB y driver:
   - `lsusb`
   - `lsmod | grep -E 'gspca|pac207'`
2. Confirmar nodo V4L2 y capacidades:
   - `v4l2-ctl --list-devices`
   - `v4l2-ctl -d /dev/video0 --all`
   - `v4l2-ctl -d /dev/video0 --list-formats-ext`
   - `v4l2-ctl -d /dev/video0 --list-ctrls`
3. Validar streaming sin GUI:
   - `timeout 30s v4l2-ctl -d /dev/video0 --stream-mmap=3 --stream-count=100 --stream-to=/dev/null`
4. Registrar FPS, errores y entorno (local/remoto, GUI, versión de herramientas).

## Próximas pruebas (planificadas, NO ejecutadas)

- Deshabilitar OpenGL en `qv4l2`.
- Capturar un fotograma RGB mediante `libv4l2`.
- Convertir el resultado a PNG.
- Validar captura independiente del escritorio gráfico.
- Probar `ffmpeg` con `libv4l2` si está disponible.
- Verificar captura mediante Python y OpenCV.

## Limitaciones conocidas

- Formato nativo comprimido `P207` (dependiente de conversión para flujos RGB).
- Resoluciones reportadas por el dispositivo: `176x144` y `352x288` (no asumir 640x480 nativo).
- Evidencia actual insuficiente para declarar visualización funcional en entorno remoto OpenGL.
