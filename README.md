# Wazuh SOC Lab

Laboratorio práctico de ciberseguridad orientado a Blue Team y operaciones SOC, implementado con Wazuh para la monitorización de endpoints Linux, recopilación de eventos y análisis de actividad del sistema.

## Objetivo

Implementar un entorno de monitorización centralizada que permita:

- Recopilar y analizar eventos de seguridad.
- Supervisar actividades administrativas mediante sudo.
- Detectar modificaciones de archivos mediante File Integrity Monitoring (FIM).
- Monitorizar autenticaciones SSH.
- Centralizar eventos en una plataforma SIEM.
- Relacionar eventos con MITRE ATT&CK.

## Arquitectura

| Componente | Tecnología |
|---|---|
| Servidor SOC | Ubuntu Server 24.04 LTS |
| SIEM | Wazuh 5.0.0 |
| Despliegue | Docker Compose |
| Endpoint | Ubuntu Desktop 26.04 LTS |
| Hipervisor | VMware Workstation |
| Red | NAT de VMware |

## Casos de uso implementados

| ID | Caso de uso | Estado |
|---|---|---|
| SOC-001 | Monitorización de actividad administrativa mediante sudo | Completado |
| SOC-002 | File Integrity Monitoring (FIM) | Completado |
| SOC-003 | Recopilación y análisis de registros de autenticación | Completado |
| SOC-005 | Monitorización de autenticaciones SSH exitosas | Completado |

### SOC-001: Actividad administrativa

Se verificó la recopilación de eventos asociados a la ejecución de comandos mediante sudo. Se analizaron el usuario, el usuario efectivo, el comando y el resultado.

### SOC-002: File Integrity Monitoring

Se configuró la monitorización en tiempo real de un directorio de laboratorio. Se validaron eventos de creación, modificación y eliminación de archivos.

### SOC-003: Registros de autenticación

Se configuró la recopilación de registros de autenticación del endpoint Linux y se verificó la recepción de eventos relacionados con actividades administrativas.

### SOC-005: Autenticación SSH

Se realizó una conexión SSH autorizada al propio endpoint. Wazuh registró una autenticación exitosa. El evento analizado fue recibido mediante journald.

## Tecnologías utilizadas

- Wazuh
- Docker y Docker Compose
- Ubuntu Server y Ubuntu Desktop
- Linux
- VMware Workstation
- MITRE ATT&CK

## Estructura del repositorio

```text
wazuh-soc-lab/
├── README.md
├── docs/
│   ├── arquitectura.md
│   ├── instalacion.md
│   ├── configuracion.md
│   └── casos-de-estudio.md
└── evidence/
    ├── 01-dashboard/
    ├── 02-sudo-monitoring/
    ├── 03-file-integrity/
    └── 04-ssh-authentication/
```

## Estado del proyecto

**Primera versión funcional.**

El laboratorio cuenta con un servidor Wazuh operativo y un endpoint Linux enrolado y activo. Se han validado los casos de uso descritos en este repositorio.

Se incorporarán nuevas pruebas, documentación y evidencias conforme evolucione el laboratorio.

## Autor

Ingeniero en Ciberseguridad

Proyecto personal de aprendizaje y práctica en Blue Team, monitorización de seguridad y operaciones SOC.