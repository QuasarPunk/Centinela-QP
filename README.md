# Centinela-QP

Prototipo experimental de videovigilancia inteligente, robótica, visión artificial, redes y ciberseguridad defensiva desarrollado por **Alí Rafiq (Mauro Emanuel Carrasco)** bajo la identidad tecnológica **QuasarPunk** (Viedma, Argentina).

> Proyecto en fase temprana de diagnóstico y documentación. No existe todavía un sistema completo implementado ni validado de extremo a extremo.

## Objetivos

- Construir un prototipo tecnológico funcional de vigilancia local con procesamiento en el borde.
- Desarrollar competencias profesionales en IT, electrónica, programación y seguridad informática.
- Documentar el proceso para GitHub, portfolio profesional y producción audiovisual educativa.

## Arquitectura resumida (prevista)

- **Raspberry Pi 5 (8 GB)** como nodo de procesamiento local (Raspberry Pi OS basado en Debian Trixie ARM64).
- **Webcam USB Genius Eye 110** como sensor visual inicial (captura validada; visualización pendiente de confirmación).
- **Python + OpenCV** para captura y análisis de video (planificado).
- **Arduino UNO** como controlador de actuadores.
- **Comunicación serial USB (PySerial)** entre Raspberry Pi y Arduino.
- **Dos servomotores** en montaje Pan-Tilt con fuente de alimentación independiente.
- **Panel web local** para monitoreo y control dentro de la LAN.
- **Registro de eventos/estados**, autenticación y control de acceso.
- **Administración remota por SSH**.
- Integración opcional futura con **Dorsett CyberDeck**.

El diseño prioriza procesamiento local, modularidad, privacidad, supervisión humana, reutilización de hardware y seguridad defensiva.

## Tecnologías

- Hardware: Raspberry Pi 5, Arduino UNO, webcam USB (UVC/GSPCA), servomotores.
- Software: Python, OpenCV, PySerial, Linux/Raspberry Pi OS, Arduino.
- Web/redes (previsto): panel web en LAN, SSH, firewall local.
- Documentación: Markdown compatible con GitHub.

## Estado real de desarrollo (referencia: 2026-12-19)

**Comprobado:**
- Pruebas físicas de la webcam Genius Eye 110 por SSH en Raspberry Pi 5.
- Dispositivo detectado: USB `093a:2468` (Pixart Imaging, Inc., SoC PC-Camera, CIF Single Chip).
- Controlador: `gspca_pac207` (v6.18.39), nodo `/dev/video0`, formato nativo `P207` (comprimido).
- Resoluciones admitidas: `176x144` y `352x288` (activa en inspección: `352x288`).
- Captura por `v4l2-ctl` (`--stream-mmap`, 100 fotogramas) completada correctamente: ~17.94 FPS promedio.
- Controles disponibles: `brightness`, `exposure`, `gain_automatic`, `gain`.
- Herramientas verificadas: `v4l-utils 1.30.1-1`, `usbutils 1:018-2`, `qv4l2 1.30.1-1`.

**Incidencia abierta (CAM-001):**
- `qv4l2` reconoce el dispositivo y cuenta fotogramas (~17.90 FPS), pero la ventana de captura OpenGL no muestra imagen visible mediante Raspberry Pi Connect.
- Hipótesis pendientes: renderizado OpenGL en escritorio remoto y/o conversión `P207 -> RGB`.
- **No se afirma** que la imagen sea visible aún, ni que existan resoluciones nativas superiores a las reportadas por el dispositivo.

## Hoja de ruta resumida

1. Diagnóstico y validación de la cámara.
2. Captura y detección visual mediante OpenCV.
3. Construcción y control manual Pan-Tilt.
4. Integración Raspberry Pi y Arduino.
5. Monitoreo web dentro de la LAN.
6. Gestión de eventos y estados.
7. Ciberseguridad defensiva y pruebas de resiliencia.
8. Fabricación final, validación y publicación.

Detalle en [docs/ROADMAP.md](docs/ROADMAP.md).

## Documentación

- [Visión y alcance](docs/PROJECT.md)
- [Arquitectura](docs/ARCHITECTURE.md)
- [Hoja de ruta](docs/ROADMAP.md)
- [Hardware](docs/HARDWARE.md)
- [Cámara](docs/CAMERA.md)
- [Redes](docs/NETWORKING.md)
- [Seguridad](docs/SECURITY.md)
- [Bitácora de desarrollo](docs/DEVLOG.md)
- [Pruebas](docs/TESTING.md)
- [Registro de cambios](CHANGELOG.md)
- [Guía para agentes](AGENTS.md)

## Limitaciones actuales

- Prototipo en etapa inicial; no hay integración completa de hardware/software.
- Sin identificación biométrica de personas.
- Sin exposición pública a Internet en el diseño inicial.
- Visualización de imagen de la cámara pendiente de validación (CAM-001).
- No hay panel web, firmware de control ni seguimiento automático implementados todavía.
- Las configuraciones de red/seguridad documentadas son de diseño previsto, no despliegues reales verificados.

## Nota

Centinela-QP es un proyecto técnico y educativo. No implica asociación comercial con Prosegur ni con terceros.
