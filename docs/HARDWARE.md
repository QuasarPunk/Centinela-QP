# Hardware

## Inventario y estado

| Componente | Función | Estado | Notas |
|---|---|---|---|
| Raspberry Pi 5 (8 GB) | Nodo de procesamiento local | Disponible (uso verificado en pruebas de cámara) | Raspberry Pi OS basado en Debian Trixie ARM64 (reportado por contexto del proyecto) |
| Webcam USB Genius Eye 110 (093a:2468, Pixart) | Sensor visual | Disponible / parcialmente validada | Detección y streaming V4L2 verificados; visualización pendiente (CAM-001) |
| Arduino UNO | Control de actuadores | Planificado / pendiente de verificación de disponibilidad física | Control Pan-Tilt por serial |
| 2 servomotores (pan/tilt) | Movimiento mecánico | Pendiente de verificación | Modelo/tensión/torque por definir según montaje |
| Fuente independiente para servos | Alimentación de actuadores | Pendiente de verificación | No alimentar servos desde lógica sin dimensionamiento |
| Montaje Pan-Tilt (impreso 3D) | Soporte mecánico | Planificado | Diseño e impresión pendientes |
| Cableado USB/datos/alimentación | Interconexión | Pendiente de verificación | Incluir separación de alimentación lógica/actuadores |
| Tarjeta de almacenamiento para Raspberry Pi | Sistema y datos | Pendiente de verificación | Capacidad/estado no documentados |
| Infraestructura de red local (router/switch/LAN) | Conectividad local y SSH | Planificado / pendiente de verificación | No se documentan IPs/configuraciones reales |
| Dorsett CyberDeck | Integración opcional | Opcional | No requerido para MVP |

## Detalle por componente

### Raspberry Pi 5 (8 GB)
- **Rol:** captura, procesamiento local, servicios de red local y orquestación.
- **Estado actual:** usada para diagnóstico remoto de cámara por SSH (comprobado).
- **Pendiente:** definir configuración de software final y hardening (sin exponer datos sensibles).

### Webcam USB Genius Eye 110
- **Rol:** sensor de imagen para prototipo inicial.
- **Datos verificados:** ver [CAMERA.md](CAMERA.md).
- **Limitación conocida:** formato nativo comprimido `P207`; visualización en `qv4l2` (OpenGL) pendiente.

### Arduino UNO
- **Rol previsto:** generar señales de control para servos y aislar la lógica de actuadores del nodo principal.
- **Estado:** no integrado todavía.

### Servomotores Pan-Tilt
- **Rol previsto:** movimiento horizontal (pan) y vertical (tilt).
- **Pendiente:** selección/confirmación de modelo, rango mecánico seguro y consumo.

## Consideraciones eléctricas

- Usar **fuente independiente** para servomotores (no alimentar servos desde el pin 5V del Arduino/Raspberry Pi).
- Compartir **GND común** entre fuente de servos, Arduino y electrónica de control.
- Dimensionar la fuente según corriente pico de ambos servos (valor pendiente de medición/selección).
- Añadir desacoplo (p. ej. condensador electrolítico en rail de servos) según diseño final.
- Revisar caída de tensión y calentamiento en pruebas de carga.

## Consideraciones mecánicas

- Limitar recorrido físico para evitar golpes de fin de carrera.
- Asegurar fijación de cámara para evitar vibración y desenfoque.
- Verificar torque de servos frente al peso del conjunto cámara/soporte.
- Mantener cableado con holgura para movimiento pan/tilt.

## Consideraciones de seguridad (hardware)

- Desenergizar antes de recablear.
- No conectar/cambiar alimentación de servos con el sistema energizado sin verificación previa.
- Etiquetar polaridad y conexiones críticas.
- Realizar primeras pruebas de movimiento sin personas/objetos en trayectoria.

## Pendientes de verificación

- Inventario físico real disponible (cantidades, estado, modelos exactos).
- Modelo y especificaciones eléctricas de servomotores.
- Diseño final de montaje 3D y fijaciones.
- Método de alimentación y protección eléctrica (fusible/interruptor).
