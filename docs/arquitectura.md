# Arquitectura del laboratorio SOC

## 1. Descripción general

El laboratorio implementa una arquitectura centralizada de monitorización de seguridad basada en Wazuh. Está compuesto por un servidor SOC y un endpoint Linux, desplegados como máquinas virtuales en VMware Workstation.

El objetivo es recopilar eventos del endpoint, centralizarlos y analizarlos desde el dashboard de Wazuh.

## 2. Componentes de infraestructura

### Servidor SOC

| Parámetro | Configuración |
|---|---|
| Sistema operativo | Ubuntu Server 24.04.5 LTS |
| Plataforma | Wazuh 5.0.0 |
| Despliegue | Docker Compose |
| CPU | 4 vCPU |
| Memoria RAM | 8 GB |
| Almacenamiento | 100 GB |

### Endpoint monitorizado

| Parámetro | Configuración |
|---|---|
| Sistema operativo | Ubuntu Desktop 26.04.1 LTS |
| Agente | Wazuh Agent 5.0.0 |
| Nombre del agente | ubuntu-desktop-lab |
| ID del agente | 001 |
| Grupo | default |

## 3. Componentes de Wazuh

La plataforma está desplegada mediante tres componentes principales:

- **Wazuh Manager:** recibe y procesa los eventos enviados por los agentes.
- **Wazuh Indexer:** almacena e indexa los datos para su consulta.
- **Wazuh Dashboard:** proporciona la interfaz para visualizar y analizar los eventos.

## 4. Comunicación

El endpoint utiliza Wazuh Agent para comunicarse con el servidor SOC a través de la red virtual NAT de VMware.

La comunicación permite el envío centralizado de eventos y la supervisión del estado del agente.

## 5. Flujo de información

1. El endpoint genera eventos del sistema y de seguridad.
2. Wazuh Agent recopila los registros y cambios supervisados.
3. Wazuh Manager recibe y procesa la información.
4. Wazuh Indexer almacena los eventos.
5. Wazuh Dashboard permite consultar, filtrar y analizar los resultados.

## 6. Capacidades implementadas

- Monitorización de actividad administrativa mediante sudo.
- Recopilación de registros de autenticación.
- File Integrity Monitoring en un directorio de laboratorio.
- Supervisión de autenticaciones SSH exitosas.
- Análisis de eventos y referencias MITRE ATT&CK.

## 7. Consideraciones

El entorno se encuentra aislado en una red virtual NAT de VMware. Las direcciones IP y los nombres de host pueden cambiar según la configuración de red del entorno.

La arquitectura corresponde a un laboratorio de aprendizaje y pruebas, no a un despliegue SOC de producción.