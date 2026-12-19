# Changelog

Todos los cambios relevantes de este repositorio se documentarán en este archivo.

El formato se inspira en Keep a Changelog y el proyecto usa versionado semántico cuando corresponda.

## [Unreleased]

### Added
- Estructura documental inicial del proyecto (README, AGENTS, documentación técnica en `docs/`).
- Estructura base de directorios para desarrollo incremental (`raspberry/`, `arduino/`, `dashboard/`, `models-3d/`, `tests/`, `media/`).
- Registro inicial del diagnóstico de hardware de la cámara Genius Eye 110 realizado el 2026-12-19 (detección USB/V4L2 y prueba de streaming con `v4l2-ctl`).
- Registro de la incidencia abierta CAM-001 (conteo de frames en `qv4l2` sin imagen visible por OpenGL en Raspberry Pi Connect).
- `.gitignore` orientado a Python, secretos, logs, artefactos temporales y material multimedia sensible.

### Notes
- No se incluyen implementaciones de software/firmware funcionales en este cambio.
- No se registran pruebas de visualización/captura de imagen como resueltas.
