# Hoja de ruta

Fecha de referencia: 2026-12-19. Los estados se actualizan según evidencia registrada en [TESTING.md](TESTING.md) y [DEVLOG.md](DEVLOG.md).

## Resumen de fases

| Fase | Nombre | Estado | Objetivo principal |
|---|---|---|---|
| 1 | Diagnóstico y validación de la cámara | En progreso | Confirmar captura utilizable y reproducible |
| 2 | Captura y detección visual (OpenCV) | Planificado | Pipeline básico de captura/procesamiento local |
| 3 | Construcción y control manual Pan-Tilt | Planificado | Ensamblaje y control seguro de actuadores |
| 4 | Integración Raspberry Pi y Arduino | Planificado | Comunicación serial confiable y comandos básicos |
| 5 | Monitoreo web en LAN | Planificado | Panel local con acceso controlado |
| 6 | Gestión de eventos y estados | Planificado | Registro y consulta de eventos/estados |
| 7 | Ciberseguridad defensiva y resiliencia | Planificado | Hardening y pruebas defensivas autorizadas |
| 8 | Fabricación final, validación y publicación | Planificado | Cierre técnico y publicación documental |

## Detalle por fase

### Fase 1 — Diagnóstico y validación de la cámara
- **Estado:** En progreso
- **Entregables:** diagnóstico USB/V4L2 documentado, captura de frames validada, incidencia CAM-001 registrada, procedimiento de pruebas reproducible.
- **Criterios de aceptación:**
  - Dispositivo identificado y driver confirmado. (**Cumplido**)
  - Captura de frames por CLI completada. (**Cumplido**)
  - Imagen visible/capturable de forma utilizable (independiente de OpenGL remoto). (**Pendiente**)
  - Ruta de captura validada para Python/OpenCV o alternativa documentada. (**Pendiente**)

### Fase 2 — Captura y detección visual mediante OpenCV
- **Estado:** Planificado
- **Entregables:** script de captura local, configuración de parámetros, detección básica (p. ej. movimiento) con registro de resultados.
- **Criterios de aceptación:**
  - Captura estable en Raspberry Pi con método validado en Fase 1.
  - Detección básica demostrada en pruebas controladas.
  - Métricas (FPS/latencia aproximada) registradas en `TESTING.md`.

### Fase 3 — Construcción y control manual Pan-Tilt
- **Estado:** Planificado
- **Entregables:** montaje mecánico, cableado con fuente independiente para servos, control manual básico.
- **Criterios de aceptación:**
  - Servos se mueven dentro de rangos seguros.
  - Alimentación de servos separada de la lógica.
  - Pruebas de movimiento repetibles y documentadas.

### Fase 4 — Integración Raspberry Pi y Arduino
- **Estado:** Planificado
- **Entregables:** protocolo serial simple, firmware base Arduino, cliente Python en Raspberry Pi.
- **Criterios de aceptación:**
  - Comandos manuales enviados/recibidos de forma confiable.
  - Manejo básico de errores/timeouts documentado.
  - Pruebas de integración registradas.

### Fase 5 — Monitoreo web dentro de la LAN
- **Estado:** Planificado
- **Entregables:** panel web local (solo LAN), vista de estado/cámara (según viabilidad), controles básicos protegidos.
- **Criterios de aceptación:**
  - Servicio accesible únicamente en red local autorizada.
  - Autenticación habilitada para acciones de control.
  - Sin exposición pública a Internet.

### Fase 6 — Gestión de eventos y estados
- **Estado:** Planificado
- **Entregables:** modelo de eventos/estados, persistencia local, consulta básica.
- **Criterios de aceptación:**
  - Eventos relevantes registrados con marca de tiempo.
  - Estados consultables y consistentes con pruebas.
  - Protección básica de integridad/privacidad de registros.

### Fase 7 — Ciberseguridad defensiva y pruebas de resiliencia
- **Estado:** Planificado
- **Entregables:** hardening documentado, controles de acceso, checklist de verificación, pruebas defensivas autorizadas.
- **Criterios de aceptación:**
  - Principio de mínimo privilegio aplicado donde corresponda.
  - Servicios expuestos minimizados y firewall configurado (cuando se implemente).
  - Pruebas defensivas ejecutadas solo con autorización y documentadas.

### Fase 8 — Fabricación final, validación y publicación
- **Estado:** Planificado
- **Entregables:** montaje final, validación integral, documentación y material de publicación.
- **Criterios de aceptación:**
  - Pruebas de aceptación del prototipo documentadas.
  - Limitaciones y riesgos residuales declarados.
  - Publicación del repositorio/documentación sin datos sensibles.
