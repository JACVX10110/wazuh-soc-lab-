# Casos de estudio - Wazuh SOC Lab

Este documento registra las pruebas realizadas en el laboratorio para validar las capacidades de monitorización y análisis de seguridad de Wazuh.

## SOC-001: Monitorización de actividad administrativa

**Objetivo:** identificar y analizar la ejecución de comandos mediante sudo.

**Procedimiento:** se ejecutaron comandos administrativos autorizados en el endpoint y se revisaron los eventos recibidos en Wazuh Dashboard.

**Resultados observados:**
- Identificación del usuario que ejecutó el comando.
- Identificación del usuario efectivo.
- Registro del proceso y comando ejecutado.
- Resultado de la operación.

**Análisis SOC:** el evento analizado correspondió a una actividad administrativa legítima. La presencia de una referencia MITRE ATT&CK no implica por sí sola que exista un incidente de seguridad.

**Estado:** completado.

## SOC-002: File Integrity Monitoring (FIM)

**Objetivo:** verificar la detección de cambios en archivos del endpoint.

**Procedimiento:** se configuró un directorio de laboratorio para monitorización en tiempo real y se realizaron operaciones controladas sobre archivos propios.

**Resultados observados:**
- Detección de creación de archivos.
- Detección de modificación de archivos.
- Detección de eliminación de archivos.
- Registro de metadatos y hashes asociados a los cambios.

**Análisis SOC:** FIM permite identificar modificaciones en archivos supervisados y proporciona información útil para investigar cambios no esperados.

**Estado:** completado.

## SOC-003: Recopilación de registros de autenticación

**Objetivo:** centralizar eventos relacionados con la autenticación del endpoint.

**Procedimiento:** se configuró la recopilación de `/var/log/auth.log` y se verificó la recepción de eventos de autenticación y actividad administrativa.

**Resultados observados:**
- Recepción de eventos en Wazuh.
- Normalización mediante la integración system-auth.
- Identificación de usuarios y procesos asociados.

**Análisis SOC:** la centralización de registros facilita la revisión de actividades administrativas y de autenticación desde una única plataforma.

**Estado:** completado.

## SOC-004: Monitorización de creación de procesos en Windows

**Objetivo:** Verificar la recopilación de eventos de creación de procesos mediante Sysmon y Wazuh.

**Endpoint:** WIN-SMTI5PKQ48E  
**Agente Wazuh:** 002  
**Sistema operativo:** Windows Server 2019  
**Fuente de eventos:** Microsoft-Windows-Sysmon/Operational  
**Evento Sysmon:** Event ID 1 - Process Create

### Actividad realizada

Se ejecutó el proceso `notepad.exe` en el endpoint Windows Server 2019 y se verificó que Wazuh recibiera y almacenara el evento generado por Sysmon.

### Información recopilada

- Proceso: `notepad.exe`
- Proceso padre: `powershell.exe`
- Usuario: Administrator
- Ruta del ejecutable: `C:\Windows\System32\notepad.exe`
- Hash SHA-256: registrado en el evento.

### Resultado

Se confirmó la recepción de eventos Sysmon Event ID 1 en Wazuh, incluyendo información del proceso, usuario, proceso padre y hash del ejecutable.

**Estado:** Validado.


## SOC-005: Monitorización de autenticación SSH

**Objetivo:** verificar la recopilación y análisis de eventos de autenticación SSH.

**Procedimiento:** se realizó una conexión SSH autorizada al propio endpoint mediante localhost y se revisó el evento generado en Wazuh Dashboard.

**Resultados observados:**
- Identificación del proceso sshd-session.
- Identificación del usuario autenticado.
- Registro de la dirección de origen 127.0.0.1.
- Resultado de autenticación exitoso.
- Evento clasificado con referencia MITRE ATT&CK T1078 (Valid Accounts).
- Fuente del evento identificada como journald.

**Análisis SOC:** el evento correspondió a una autenticación legítima. La referencia T1078 describe el uso de cuentas válidas como técnica que también puede aparecer en determinados escenarios de amenazas; no significa que esta conexión haya sido maliciosa.

**Estado:** completado.

## Conclusión general

Las pruebas realizadas permitieron validar la recepción y análisis de eventos de actividad administrativa, integridad de archivos y autenticación SSH.

El laboratorio demuestra el funcionamiento de una arquitectura SIEM básica con Wazuh y constituye una base para incorporar nuevos casos de detección, análisis y respuesta defensiva.
