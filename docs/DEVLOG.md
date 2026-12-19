# Bitácora de desarrollo (DEVLOG)

## Plantilla para nuevas entradas

```md
## YYYY-MM-DD - Título corto
### Objetivos
- ...

### Acciones realizadas
- ...

### Comandos ejecutados
- `...`

### Resultados observados
- ...

### Incidencias / bloqueos
- ...

### Próximos pasos
- ...
```

## 2026-12-19 - Diagnóstico inicial de webcam Genius Eye 110 (Raspberry Pi 5)

### Objetivos
- Confirmar detección USB y driver de la webcam Genius Eye 110 en Raspberry Pi 5.
- Verificar capacidades V4L2 y viabilidad de captura por streaming.
- Registrar evidencia técnica inicial para el repositorio.

### Acciones realizadas
- Inspección remota por SSH de dispositivos USB y módulos de kernel.
- Consulta de dispositivos/formatos/controles V4L2 del nodo `/dev/video0`.
- Prueba de streaming por memoria mapeada (`mmap`) con descarte a `/dev/null`.
- Observación de comportamiento de `qv4l2` en sesión remota (Raspberry Pi Connect).

### Comandos ejecutados
- `lsusb`
- `lsmod | grep -E 'gspca|pac207'`
- `v4l2-ctl --list-devices`
- `v4l2-ctl -d /dev/video0 --all`
- `v4l2-ctl -d /dev/video0 --list-formats-ext`
- `v4l2-ctl -d /dev/video0 --list-ctrls`
- `timeout 30s v4l2-ctl -d /dev/video0 --stream-mmap=3 --stream-count=100 --stream-to=/dev/null`

### Resultados observados
- Dispositivo detectado: `093a:2468` Pixart Imaging, Inc. (SoC PC-Camera / CIF Single Chip).
- Driver en uso: `gspca_pac207` (módulo `gspca_pac207`, versión reportada `6.18.39`).
- Nodo activo: `/dev/video0`; formato nativo `P207` (GSPCA PAC207, compressed).
- Resoluciones admitidas: `176x144` y `352x288`; resolución activa observada: `352x288`.
- Captura de 100 fotogramas completada correctamente con `v4l2-ctl`.
- FPS medidos: `17.99`, `17.86`, `17.95`, `18.00`, `17.91` (promedio aproximado `17.94`).
- Controles disponibles: `brightness` (0-255, def. 46), `exposure` (3-90, def. 5), `gain_automatic` (bool, on), `gain` (0-31, def. 7).
- Exposición y ganancia manual reportadas como inactivas con ganancia automática habilitada.
- Versiones de herramientas: `v4l-utils 1.30.1-1`, `usbutils 1:018-2`, `qv4l2 1.30.1-1`.

### Incidencias / bloqueos
- **CAM-001 (abierta):** `qv4l2` reconoce el dispositivo y contabiliza fotogramas (~17.90 FPS), pero la ventana de captura OpenGL no muestra imagen visible mediante Raspberry Pi Connect.
- El dispositivo se abrió en modo *wrapped* y con formato `RGB3` emulado.
- Hipótesis pendientes (no confirmadas): problema de renderizado OpenGL en escritorio remoto y/o conversión `P207 -> RGB`.

### Próximos pasos
- Deshabilitar OpenGL en `qv4l2`.
- Capturar un fotograma RGB mediante `libv4l2`.
- Convertir el resultado a PNG.
- Validar captura independiente del escritorio gráfico.
- Probar FFmpeg con `libv4l2` si está disponible.
- Verificar captura mediante Python y OpenCV.
- No afirmar resolución funcional hasta validar visualización/captura útil.
