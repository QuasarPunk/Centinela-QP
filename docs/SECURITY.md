# Seguridad

## Estado
Documento de diseño defensivo inicial. Las medidas se marcan como **previstas** salvo evidencia explícita de implementación/validación.

## Principios

- Seguridad defensiva y legal (solo pruebas autorizadas).
- Mínimo privilegio.
- Defensa en profundidad.
- Privacidad por defecto y minimización de datos.
- Procesamiento local y supervisión humana.
- Trazabilidad de cambios y eventos.

## Modelo de amenazas inicial (alto nivel)

| Activo | Amenaza | Impacto | Mitigación prevista |
|---|---|---|---|
| Raspberry Pi / SO | Acceso no autorizado por credenciales débiles | Control del nodo, fuga de datos | Cuentas nominativas, claves SSH, hardening, actualizaciones |
| Panel web local | Acceso no autenticado o sesión secuestrada | Control indebido/visualización no autorizada | Autenticación, sesiones seguras, exposición solo LAN |
| Canal Pi↔Arduino | Comandos malformados o inyección serial | Movimiento no deseado | Validación de comandos, límites de rango, failsafe |
| Registros/grabaciones | Exposición de datos sensibles | Pérdida de privacidad | Almacenamiento local controlado, permisos, retención mínima |
| Red LAN | Escaneo/abuso de servicios expuestos | Superficie de ataque ampliada | Firewall, servicios mínimos, segmentación |
| Integridad del sistema | Cambios no trazados/configuración insegura | Comportamiento impredecible | Documentación, control de cambios, backups controlados |

## Medidas previstas (no implementadas salvo nota)

### Acceso y autenticación
- Cuentas separadas por rol (administración/operación).
- Contraseñas robustas o claves SSH (preferido para SSH).
- Deshabilitar acceso remoto innecesario.
- Autenticación en panel web antes de acciones de control.

### Red y exposición
- Sin exposición pública a Internet.
- Firewall local con política de denegación por defecto.
- Publicar solo puertos/servicios necesarios dentro de LAN.

### Sistema y aplicación
- Actualizaciones de seguridad controladas.
- Servicios mínimos habilitados.
- Validación de entradas (comandos, parámetros, payloads web).
- Límites de seguridad en actuadores (rangos/timeout/failsafe).

### Datos, registros y privacidad
- No recopilar datos personales innecesarios.
- No usar identificación biométrica.
- Registrar eventos técnicos con minimización de datos.
- Proteger permisos de acceso a logs/capturas.
- Definir retención y borrado seguro cuando se implementen grabaciones.

## Privacidad y consentimiento

- El prototipo debe usarse en contextos autorizados y con consentimiento cuando corresponda.
- Señalizar claramente la presencia del sistema en escenarios de prueba reales.
- Evitar publicación de imágenes/videos de terceros sin autorización.

## Pruebas de seguridad (solo autorizadas)

Permitidas (cuando el propietario lo autorice y en entorno controlado):
- Verificación de configuración (SSH, firewall, servicios expuestos).
- Revisión de permisos de archivos sensibles.
- Pruebas funcionales de autenticación/autorización.
- Pruebas de resiliencia ante entradas inválidas.

No permitidas en este proyecto:
- Ataques contra terceros o redes sin autorización.
- Escaneo/explotación fuera del entorno propio.
- Publicación de detalles explotables o secretos.

## Estado de implementación

- **Implementado/validado:** ninguna medida de hardening de producto documentada como aplicada en este repo.
- **Parcial:** uso de SSH para diagnóstico de cámara (hecho operativo reportado; configuración segura no documentada).
- **Pendiente:** firewall, autenticación de panel, hardening OS, gestión de secretos, políticas de retención.
