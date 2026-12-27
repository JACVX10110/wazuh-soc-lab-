# Instalación del laboratorio SOC

## 1. Requisitos previos

Para implementar el laboratorio se utilizaron:

- VMware Workstation.
- Máquina virtual Ubuntu Server 24.04.5 LTS.
- Máquina virtual Ubuntu Desktop 26.04.1 LTS.
- Conectividad entre ambas máquinas mediante NAT.
- Acceso a Internet para descargar los componentes.

## 2. Preparación del servidor SOC

Se instaló Ubuntu Server 24.04.5 LTS en una máquina virtual con los siguientes recursos:

| Recurso | Asignación |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 GB |
| Disco | 100 GB |

Se verificó la conectividad de red y se actualizó el sistema operativo.

## 3. Instalación de Docker

Se preparó el entorno Docker para desplegar Wazuh mediante contenedores.

Se verificó la instalación de Docker y Docker Compose antes de continuar con el despliegue.

## 4. Despliegue de Wazuh

Se utilizó el repositorio oficial de Wazuh Docker para preparar el entorno de despliegue.

Se trabajó con la configuración Single-Node, que incluye:

- Wazuh Manager.
- Wazuh Indexer.
- Wazuh Dashboard.

Se generaron los certificados necesarios y se prepararon las credenciales de acceso.

## 5. Validación del despliegue

Se verificó la configuración de Docker Compose y el estado de los contenedores.

Los tres componentes principales quedaron operativos y con estado saludable (*healthy*).

Se comprobó el acceso al Dashboard desde el navegador mediante HTTPS.

## 6. Incorporación del endpoint

Se instaló Wazuh Agent 5.0.0 en la máquina virtual Ubuntu Desktop.

Posteriormente, se realizó el enrolamiento del agente en el servidor SOC.

Se verificó que el agente apareciera en el Dashboard con estado **Active**.

## 7. Resultado

Al finalizar la instalación se obtuvo una plataforma Wazuh funcional, con un servidor centralizado y un endpoint Linux conectado para la recopilación y análisis de eventos.

## 8. Consideraciones

Este procedimiento documenta el entorno de laboratorio implementado. Algunos comandos, parámetros de red y credenciales se omiten intencionalmente para evitar exponer información sensible.