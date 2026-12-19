# Pruebas

## Convenciones

- Estados posibles: `PASS`, `FAIL`, `BLOCKED`, `PENDING`, `N/A`.
- "Resultado real" solo registra evidencia observada.
- No marcar como ejecutadas las pruebas no realizadas.

## Matriz de pruebas

| ID | Área | Caso | Procedimiento | Resultado esperado | Resultado real | Estado | Fecha | Evidencia / notas |
|---|---|---|---|---|---|---|---|---|
| CAM-001-DET | Cámara | Detección USB del dispositivo | Ejecutar `lsusb` y confirmar ID/nombre | Dispositivo `093a:2468` visible | Detectado: Pixart Imaging, Inc. `093a:2468` SoC PC-Camera | PASS | 2026-12-19 | Prueba por SSH en Raspberry Pi 5 |
| CAM-002-DRV | Cámara | Carga de driver/kernel | Ejecutar `lsmod | grep -E 'gspca|pac207'` | Módulo `gspca_pac207` cargado | Módulo/driver `gspca_pac207` presente (v6.18.39 reportada) | PASS | 2026-12-19 | `v4l2-ctl` también reporta driver pac207 |
| CAM-003-V4L | Cámara | Enumeración de nodo y capacidades V4L2 | Ejecutar `v4l2-ctl --list-devices`, `--all`, `--list-formats-ext`, `--list-ctrls` sobre `/dev/video0` | Nodo visible y formatos/controles legibles | `/dev/video0` (CIF Single Chip), formato `P207`, 176x144 y 352x288, controles brightness/exposure/gain_automatic/gain | PASS | 2026-12-19 | Resolución activa observada: 352x288 |
| CAM-004-STRM | Cámara | Captura de frames por streaming CLI | Ejecutar `timeout 30s v4l2-ctl -d /dev/video0 --stream-mmap=3 --stream-count=100 --stream-to=/dev/null` | 100 frames capturados sin error | 100 frames completados; FPS 17.99/17.86/17.95/18.00/17.91 (~17.94 prom.) | PASS | 2026-12-19 | Validación de captura, no de visualización |
| CAM-005-QV4L2 | Cámara | Visualización en `qv4l2` (OpenGL / remoto) | Abrir `qv4l2` sobre `/dev/video0` en sesión Raspberry Pi Connect y observar preview | Imagen visible y FPS estables | `qv4l2` reconoce dispositivo y cuenta ~17.90 FPS, pero no muestra imagen visible (modo wrapped, `RGB3` emulado) | FAIL | 2026-12-19 | Incidencia abierta CAM-001 |
| CAM-006-NOGL | Cámara | Visualización en `qv4l2` sin OpenGL | Deshabilitar OpenGL en `qv4l2` y repetir preview | Determinar si la imagen se visualiza sin OpenGL | No ejecutada | PENDING | - | Próxima prueba planificada |
| CAM-007-RGB | Cámara | Captura de fotograma RGB con libv4l2 | Capturar un frame RGB usando `libv4l2` | Se genera frame RGB válido | No ejecutada | PENDING | - | Dependiente de herramientas/entorno en Raspberry Pi |
| CAM-008-PNG | Cámara | Conversión de frame a PNG | Convertir frame capturado a PNG | PNG válido y visualizable | No ejecutada | PENDING | - | Confirmará utilidad de captura fuera de preview OpenGL |
| CAM-009-NOGUI | Cámara | Captura independiente de GUI | Ejecutar captura por CLI/headless (sin escritorio gráfico) | Captura válida sin depender de GUI | No ejecutada | PENDING | - | - |
| CAM-010-FFMPEG | Cámara | Captura con FFmpeg + libv4l2 | Probar `ffmpeg` con input V4L2/libv4l2 si está disponible | Frame/video utilizable generado | No ejecutada | PENDING | - | Verificar disponibilidad de ffmpeg |
| CAM-011-PYOCV | Cámara | Captura con Python + OpenCV | Probar lectura de frames en Python/OpenCV (método a definir tras CAM-006/007) | Frame leído y procesable en OpenCV | No ejecutada | PENDING | - | No asumir compatibilidad hasta prueba real |
| NET-001-SSH | Red/Acceso | Verificación de acceso SSH (configuración) | Auditar configuración SSH y acceso local | Configuración segura documentada | No ejecutada | PENDING | - | Solo diagnóstico remoto puntual reportado, sin hardening documentado |
| SYS-001-DOC | Documentación | Consistencia documental base | Revisar enlaces relativos y estado real en docs | Documentación consistente y sin afirmaciones no verificadas | Ejecutada en esta tarea de documentación | PASS | 2026-12-19 | Verificación manual/local de enlaces |

## Notas

- Las pruebas CAM-001-DET a CAM-005-QV4L2 se basan en el reporte técnico proporcionado del 2026-12-19.
- La prueba CAM-005-QV4L2 se marca como `FAIL` porque el objetivo (imagen visible) no se cumplió, aunque sí hubo conteo de FPS.
- Ninguna prueba de Python/OpenCV/FFmpeg/PNG se considera ejecutada.
