
# Diagrama de arquitectura – Wazuh SOC Lab

## Infraestructura del laboratorio

```mermaid
flowchart TB
    SOC["Servidor SOC<br/>Ubuntu Server 24.04<br/>192.168.159.140<br/>Wazuh 5.0.0 + Docker"]

    NET["Red VMware NAT<br/>192.168.159.0/24"]

    LINUX["Endpoint Linux<br/>Ubuntu Desktop 26.04<br/>192.168.159.143<br/>Agente Wazuh 001"]

    WIN["Endpoint Windows<br/>Windows Server 2019<br/>192.168.159.144<br/>Agente Wazuh 002"]

    SYSMON["Sysmon<br/>Eventos de creación de procesos"]

    SOC <--> NET
    NET <--> LINUX
    NET <--> WIN
    WIN --> SYSMON
    SYSMON --> WIN
```

## Descripción

El servidor SOC centraliza la recepción y análisis de eventos de seguridad de los endpoints Linux y Windows mediante agentes Wazuh.

El endpoint Linux proporciona registros de autenticación, actividad administrativa y eventos FIM.

El endpoint Windows utiliza Sysmon para generar telemetría de actividad de procesos, recopilada por el agente Wazuh mediante el canal de eventos de Windows.
