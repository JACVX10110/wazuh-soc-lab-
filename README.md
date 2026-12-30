# Wazuh SOC Lab

Laboratorio práctico de ciberseguridad orientado a Blue Team y operaciones SOC, implementado con Wazuh para la monitorización centralizada de endpoints Linux y Windows, recopilación de eventos y análisis de actividad del sistema.

## Objetivo

Implementar un entorno de monitorización centralizada que permita:

- Recopilar y analizar eventos de seguridad.
- Supervisar actividades administrativas en Linux.
- Detectar modificaciones de archivos mediante File Integrity Monitoring (FIM).
- Monitorizar autenticaciones SSH.
- Recopilar eventos de seguridad de Windows.
- Monitorizar creación de procesos mediante Sysmon.
- Centralizar eventos en una plataforma SIEM.
- Relacionar eventos con MITRE ATT&CK.

## Arquitectura

| Componente | Tecnología |
|---|---|
| Servidor SOC | Ubuntu Server 24.04 LTS |
| SIEM | Wazuh 5.0.0 |
| Despliegue | Docker Compose |
| Endpoint Linux | Ubuntu Desktop 26.04 LTS |
| Endpoint Windows | Windows Server 2019 |
| Telemetría Windows | Sysmon |
| Hipervisor | VMware Workstation |
| Red | NAT de VMware |

## Casos de uso implementados

| ID | Caso de uso | Estado |
|---|---|---|
| SOC-001 | Monitorización de actividad administrativa mediante sudo | Completado |
| SOC-002 | File Integrity Monitoring (FIM) | Completado |
| SOC-003 | Recopilación y análisis de registros de autenticación | Completado |
| SOC-004 | Monitorización de creación de procesos Windows mediante Sysmon | Completado |
| SOC-005 | Monitorización de autenticaciones SSH exitosas | Completado |

## Tecnologías utilizadas

- Wazuh 5.0.0
- Sysmon
- Docker y Docker Compose
- Ubuntu Server y Ubuntu Desktop
- Windows Server 2019
- Linux
- VMware Workstation
- MITRE ATT&CK

## Documentación

- [Arquitectura](docs/arquitectura.md)
- [Instalación](docs/instalacion.md)
- [Configuración](docs/configuracion.md)
- [Casos de estudio](docs/casos-de-estudio.md)

## Evidencias

Las evidencias de las pruebas realizadas se encuentran organizadas en el directorio `evidence/`.

- `01-dashboard/`: panel de Wazuh.
- `02-sudo-monitoring/`: actividad administrativa.
- `03-file-integrity/`: integridad de archivos.
- `04-ssh-authentication/`: autenticaciones SSH.
- `05-windows-process-monitoring/`: monitorización de procesos Windows mediante Sysmon.

## Estado del proyecto

**Primera versión funcional con monitorización Linux y Windows.**

El laboratorio cuenta con un servidor Wazuh operativo y endpoints Linux y Windows enrolados. Se han validado los casos de uso documentados mediante pruebas controladas en el entorno virtual.

El proyecto continuará evolucionando mediante la incorporación de nuevas fuentes de eventos, reglas de detección, análisis y documentación.

## Autor

Ingeniero en Ciberseguridad.

Proyecto personal de aprendizaje y práctica en Blue Team, monitorización de seguridad y operaciones SOC.
