# Configuración del laboratorio SOC

## 1. Configuración del servidor Wazuh

El servidor utiliza Wazuh 5.0.0 desplegado mediante Docker Compose en modalidad Single-Node.

Los componentes desplegados son:

- Wazuh Manager.
- Wazuh Indexer.
- Wazuh Dashboard.

Se verificó que los contenedores estuvieran activos y saludables.

## 2. Configuración del agente

El endpoint Ubuntu Desktop utiliza Wazuh Agent 5.0.0.

| Parámetro | Valor |
|---|---|
| Nombre | ubuntu-desktop-lab |
| ID | 001 |
| Grupo | default |
| Estado | Active |
| Sistema operativo | Ubuntu Desktop 26.04.1 LTS |

Se comprobó el funcionamiento del servicio y de los procesos principales del agente.

## 3. Recopilación de registros

Se configuró la recopilación de registros de autenticación del endpoint mediante el archivo:

`/var/log/auth.log`

La configuración utiliza el formato syslog.

También se verificó la recepción de eventos procedentes de journald.

## 4. File Integrity Monitoring (FIM)

Se habilitó la monitorización en tiempo real de un directorio dedicado a las pruebas:

`/home/jacvx10110/fim-lab`

Se configuró la supervisión de cambios en los archivos y se validaron tres tipos de eventos:

- Created: creación de archivos.
- Modified: modificación de archivos.
- Deleted: eliminación de archivos.

Los eventos permitieron observar cambios en metadatos y hashes de los archivos.

## 5. Monitorización de autenticación SSH

Se verificó el funcionamiento del servicio SSH en el endpoint.

Se realizó una conexión autorizada al propio equipo y se comprobó que Wazuh registrara el evento de autenticación exitosa.

La evidencia analizada identificó journald como fuente del evento.

## 6. Sincronización horaria

Se verificó la sincronización horaria del servidor y del endpoint mediante servicios de sincronización NTP.

Esta comprobación permitió corregir una diferencia horaria detectada inicialmente y recuperar la sincronización del agente.

## 7. Seguridad de la configuración

Las credenciales y claves privadas se mantienen fuera del repositorio público.

Los archivos de configuración y evidencias compartidos deben revisarse para evitar la exposición de información sensible.