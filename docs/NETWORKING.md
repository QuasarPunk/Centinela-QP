# Redes

## Estado
Diseño **previsto**. No hay configuraciones reales de red documentadas ni validadas en este repositorio.

## Objetivo de red

Permitir operación y administración de Centinela-QP dentro de una **red local (LAN)**, minimizando exposición y manteniendo control de acceso.

## Topología prevista (lógica)

- Raspberry Pi 5 conectada a la LAN.
- Arduino UNO conectado a la Raspberry Pi por USB (serial, no red).
- Clientes autorizados (PC/CyberDeck) acceden al panel/SSH dentro de la LAN.
- Sin exposición pública a Internet en el prototipo inicial.

## Comunicación entre dispositivos (prevista)

| Origen | Destino | Medio/Protocolo | Propósito | Estado |
|---|---|---|---|---|
| Webcam | Raspberry Pi | USB / V4L2 | Captura de video | Parcialmente validado (captura CLI) |
| Raspberry Pi | Arduino UNO | USB Serial (PySerial) | Comandos de movimiento | Planificado |
| Cliente autorizado | Raspberry Pi | SSH (LAN) | Administración remota | Planificado (uso puntual en pruebas, sin config documentada) |
| Cliente autorizado | Raspberry Pi | HTTP/HTTPS local (LAN) | Panel de monitoreo | Planificado |
| Raspberry Pi | Dorsett CyberDeck | LAN (opcional) | Integración opcional | Planificado |

## Administración mediante SSH (propuesta)

- Habilitar SSH solo cuando sea necesario para administración.
- Usar cuentas nominativas y principio de mínimo privilegio.
- Preferir autenticación por claves; deshabilitar contraseñas débiles (cuando se implemente).
- Restringir acceso por red local y/o firewall.
- Registrar intentos de acceso y revisiones de configuración.

> Nota: no se publican usuarios, claves, puertos personalizados ni direcciones IP reales.

## Segmentación y exposición (prevista)

- Operación en segmento LAN confiable.
- Sin reenvío de puertos desde Internet.
- Servicios publicados solo en interfaces/redes necesarias.
- Panel web y SSH limitados a clientes autorizados.

## Datos de red no inventariados (pendientes)

- Direcciones IP reales.
- Máscaras, gateway y DNS.
- SSID/credenciales Wi-Fi.
- Reglas efectivas de firewall.
- Topología física exacta del entorno.

Estos datos se documentarán solo cuando existan y sin exponer información sensible.
