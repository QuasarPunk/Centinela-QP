# Documento fundacional del proyecto

## Identidad

- **Proyecto:** Centinela-QP
- **Identidad tecnológica:** QuasarPunk
- **Autor:** Alí Rafiq (Mauro Emanuel Carrasco)
- **Ubicación:** Viedma, Argentina
- **Fecha de referencia:** 2026-12-19

## Propósito

Centinela-QP es un proyecto experimental de videovigilancia inteligente orientado a construir un prototipo funcional y documentado que integre visión artificial, robótica básica, redes locales y ciberseguridad defensiva.

## Propósitos concretos

1. **Prototipo tecnológico funcional:** demostrar captura, procesamiento local y respuesta controlada ante eventos.
2. **Formación técnica:** desarrollar competencias prácticas en IT, electrónica, programación y seguridad informática.
3. **Documentación y portfolio:** registrar el proceso para GitHub, portfolio profesional y producción audiovisual educativa.

## Alcance

### Incluido (alcance previsto)
- Nodo de procesamiento local en Raspberry Pi 5 (8 GB, Raspberry Pi OS basado en Debian Trixie ARM64).
- Captura de video con webcam USB Genius Eye 110.
- Procesamiento local con Python/OpenCV (planificado).
- Control de actuadores Pan-Tilt mediante Arduino UNO y servomotores.
- Comunicación Raspberry Pi ↔ Arduino por USB serial (PySerial).
- Panel web de monitoreo dentro de la red local (LAN).
- Registro de eventos y estados del sistema.
- Autenticación, control de acceso y prácticas de seguridad defensiva.
- Administración remota mediante SSH.
- Integración opcional con Dorsett CyberDeck.

### Fuera de alcance (prototipo inicial)
- Identificación biométrica de personas.
- Exposición pública del sistema a Internet.
- Vigilancia autónoma sin supervisión humana.
- Uso ofensivo o pruebas de seguridad no autorizadas.
- Despliegue productivo/comercial.

## Funcionalidades previstas (por etapas)

- Diagnóstico y captura confiable de cámara.
- Detección visual básica y generación de eventos.
- Movimiento manual/automatizado básico Pan-Tilt (bajo supervisión).
- Monitoreo local por panel web.
- Registro auditable de eventos y estados.
- Endurecimiento defensivo y pruebas de resiliencia autorizadas.

> Todas las funcionalidades anteriores están **planificadas** salvo el diagnóstico inicial de cámara, que cuenta con resultados parciales comprobados (ver [CAMERA.md](CAMERA.md) y [TESTING.md](TESTING.md)).

## Competencias profesionales demostrables

- Administración de sistemas Linux y diagnóstico de hardware.
- Programación en Python y manejo de visión artificial básica.
- Integración hardware-software (Raspberry Pi, Arduino, sensores/actuadores).
- Redes locales y administración remota segura (SSH).
- Ciberseguridad defensiva: hardening, control de acceso, registro y pruebas autorizadas.
- Documentación técnica y gestión incremental de proyecto.

## Criterios de éxito

- El repositorio documenta con precisión el estado real (sin afirmaciones no verificadas).
- La cámara queda validada para captura utilizable en el flujo de trabajo definido.
- Existe un prototipo Pan-Tilt controlado de forma segura y reproducible.
- El panel local permite monitoreo básico con acceso controlado.
- Los eventos quedan registrados con trazabilidad mínima.
- Las medidas de seguridad defensiva están documentadas y las implementadas, verificadas.
- El proyecto puede presentarse como evidencia técnica en un portfolio profesional.

## Restricciones y principios

- Procesamiento local y privacidad por defecto.
- Modularidad y cambios incrementales.
- Supervisión humana.
- Reutilización de hardware disponible.
- Seguridad defensiva y cumplimiento ético/legal.
- Sin asociación comercial con Prosegur.
