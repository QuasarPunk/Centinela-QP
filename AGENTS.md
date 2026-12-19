# AGENTS.md - Contexto permanente para agentes

## Propósito
Este archivo define reglas de trabajo para agentes/personas que colaboren en Centinela-QP. Debe leerse antes de modificar el repositorio.

## Contexto del proyecto
- Centinela-QP (QuasarPunk) es un prototipo experimental de videovigilancia local con enfoque en visión artificial, robótica y ciberseguridad defensiva.
- Propietario/autor: Alí Rafiq (Mauro Emanuel Carrasco), Viedma, Argentina.
- Prioridad actual: documentación base, diagnóstico de cámara y preparación incremental del repositorio.

## Estado conocido (2026-12-19)
- Webcam Genius Eye 110 (`093a:2468`, Pixart, `gspca_pac207`, `/dev/video0`) detectada y capturando por `v4l2-ctl` a ~17.94 FPS (352x288, formato `P207`).
- Incidencia abierta **CAM-001**: `qv4l2` cuenta frames pero no muestra imagen visible por OpenGL en Raspberry Pi Connect.
- No asumir que la visualización/captura útil en OpenCV o FFmpeg ya está resuelta.

## Convenciones de trabajo
- Desarrollo modular e incremental; cambios pequeños y trazables.
- Priorizar soluciones simples, reproducibles y documentadas.
- Mantener documentación en español profesional y Markdown compatible con GitHub.
- Usar enlaces relativos entre documentos.
- Distinguir siempre: planificado / experimental / implementado / validado por pruebas.
- Registrar avances reales en `docs/DEVLOG.md`, `docs/TESTING.md` y `CHANGELOG.md` cuando corresponda.

## Reglas críticas
- No inventar resultados de pruebas, mediciones, configuraciones ni capturas.
- No afirmar que algo funciona si no fue verificado.
- No publicar secretos, credenciales, claves privadas, datos personales ni material sensible.
- No exponer configuraciones que habiliten acceso público no autorizado.
- No modificar otros proyectos/repositorios sin autorización explícita.
- No ejecutar acciones sobre la Raspberry Pi (ni SSH remoto) desde este entorno.
- No instalar dependencias innecesarias en Windows para esta tarea documental.
- No realizar commits ni push sin aprobación explícita del propietario.

## Alcance técnico permitido por defecto
- Crear/actualizar documentación, estructura de carpetas y archivos de soporte del repo.
- Preparar esqueletos/scripts de diagnóstico solo cuando se solicite y sin ejecutarlos en hardware.
- No implementar todavía servidor web completo, firmware completo ni sistema de seguimiento automático.

## Cuando haya duda
- Inspeccionar el estado real del repo (`git status`, archivos existentes).
- Documentar la incertidumbre en vez de asumir.
- Proponer el siguiente paso mínimo y seguro.
