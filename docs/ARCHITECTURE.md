# Arquitectura

## Estado de este documento
Describe la **arquitectura prevista** del prototipo y separa explícitamente lo **implementado/validado** a la fecha de referencia (2026-12-19).

## Arquitectura lógica (prevista)

```mermaid
flowchart LR
    subgraph LAN[Red local (LAN)]
        U[Usuario autorizado]
        PI[Raspberry Pi 5\nNodo de procesamiento]
        CAM[Webcam USB\nGenius Eye 110]
        ARD[Arduino UNO\nControl de actuadores]
        SRV[Servomotores Pan-Tilt]
        LOG[(Registro local\neventos/estados)]
        WEB[Panel web local]
    end

    U <-->|HTTPS/HTTP local + autenticación| WEB
    WEB <--> PI
    CAM -->|Video USB / V4L2| PI
    PI -->|Comandos serial USB\n(PySerial)| ARD
    ARD -->|PWM| SRV
    PI --> LOG
    PI -.->|SSH administración| U
    PI -. Integración opcional .-> CD[Dorsett CyberDeck]
```

## Arquitectura física (prevista)

- **Nodo central:** Raspberry Pi 5 (8 GB) con Raspberry Pi OS (Debian Trixie ARM64).
- **Sensor visual:** webcam USB Genius Eye 110 conectada por USB.
- **Control de actuadores:** Arduino UNO conectado por USB a la Raspberry Pi.
- **Actuadores:** 2 servomotores (pan/tilt) con fuente de alimentación independiente.
- **Estructura:** montaje Pan-Tilt impreso en 3D (planificado).
- **Red:** operación dentro de LAN; administración por SSH.

## División de responsabilidades

| Componente | Responsabilidad prevista | Estado actual |
|---|---|---|
| Raspberry Pi 5 | Orquestación, captura/procesamiento, red, registro, panel local | Parcial (diagnóstico de cámara por SSH verificado) |
| Webcam Genius Eye 110 | Captura de imagen/video | Parcial (streaming V4L2 verificado; visualización útil pendiente) |
| Python + OpenCV | Captura, procesamiento y detección | Planificado |
| Arduino UNO | Control determinista de servos | Planificado |
| PySerial | Enlace de comandos/estado Pi↔Arduino | Planificado |
| Panel web LAN | Monitoreo y control autenticado | Planificado |
| Registro local | Eventos, estados y trazabilidad | Planificado |
| SSH | Administración remota | Planificado (uso en pruebas de cámara ya realizado) |
| Dorsett CyberDeck | Integración opcional | Planificado (opcional) |

## Flujo de información (previsto)

1. La webcam entrega frames al nodo Raspberry Pi por USB/V4L2.
2. El software en Raspberry Pi procesa frames localmente (OpenCV) y genera estados/eventos.
3. Si se habilita seguimiento/control, la Raspberry Pi envía comandos al Arduino por serial USB.
4. El Arduino traduce comandos a señales PWM para los servomotores Pan-Tilt.
5. El panel web local muestra estado y eventos al usuario autorizado dentro de la LAN.
6. Los eventos se registran localmente para auditoría técnica.
7. La administración del nodo se realiza por SSH dentro de la red local.

## Límites y decisiones de diseño

- **Procesamiento local primero:** no se depende de nube para funciones núcleo.
- **Privacidad por defecto:** sin identificación biométrica; sin exposición pública a Internet.
- **Supervisión humana:** el prototipo no opera como sistema autónomo crítico.
- **Modularidad:** captura, control, web y registro se desarrollan por etapas.
- **Seguridad defensiva:** mínimo privilegio, control de acceso y registro (a implementar/validar por fase).

## Implementado vs. previsto (resumen)

- **Implementado/validado:** detección de cámara y captura de frames por `v4l2-ctl` en Raspberry Pi 5 (ver [CAMERA.md](CAMERA.md)).
- **Incidencia abierta:** visualización de imagen en `qv4l2` por OpenGL (CAM-001).
- **No implementado:** pipeline OpenCV, control Pan-Tilt, integración serial, panel web, registro de eventos, hardening aplicado.
