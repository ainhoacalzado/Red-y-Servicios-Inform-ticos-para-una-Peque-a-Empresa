# Red y servicios informáticos para una pequeña empresa

## 1. Nombre del proyecto

**Red y servicios informáticos para una pequeña empresa**

Proyecto intermodular del ciclo formativo de grado superior de Administración de Sistemas Informáticos en Red (ASIR).

## 2. Descripción

Este proyecto consiste en diseñar y configurar una infraestructura informática para una pequeña empresa de aproximadamente 10 trabajadores. La solución se desarrollará mediante máquinas virtuales, simulando una red empresarial en la que los usuarios puedan acceder a los recursos y servicios de forma organizada y segura.

Se configurará un servidor basado en Ubuntu Server y equipos cliente que utilizarán servicios de red, almacenamiento compartido, gestión de usuarios, bases de datos y monitorización.

## 3. Justificación

Muchas pequeñas empresas necesitan una infraestructura informática que permita compartir archivos, administrar usuarios, mantener los servicios disponibles y controlar el acceso a sus recursos.

Con este proyecto quiero aplicar los conocimientos adquiridos durante el ciclo ASIR y crear una infraestructura virtual que permita comprender cómo se organizan y administran los servicios informáticos de una pequeña empresa.

## 4. Objetivos

- Diseñar una red informática adaptada a una pequeña empresa.
- Crear y configurar máquinas virtuales.
- Configurar los servicios DNS y DHCP.
- Administrar usuarios, grupos y permisos.
- Configurar carpetas compartidas mediante Samba.
- Aplicar medidas básicas de seguridad mediante un firewall.
- Instalar y configurar MariaDB.
- Instalar y configurar Zabbix para monitorizar los equipos y servicios.
- Configurar copias de seguridad y comprobar su restauración.
- Documentar las configuraciones y pruebas realizadas.

## 5. Tecnologías

- **VirtualBox:** virtualización de los equipos y servidores.
- **Ubuntu Server:** sistema operativo del servidor.
- **Ubuntu Desktop:** sistema operativo del equipo cliente.
- **Samba:** compartición de archivos en red.
- **DNS y DHCP:** resolución de nombres y asignación de direcciones IP.
- **UFW:** configuración del cortafuegos.
- **MariaDB:** sistema gestor de bases de datos.
- **Zabbix:** monitorización de equipos y servicios.
- **Bash:** creación de scripts de administración.
- **rsync y cron:** realización y programación de copias de seguridad.
- **Git y GitHub:** control de versiones y almacenamiento del proyecto.
- **Jira:** planificación y seguimiento de tareas.

## 6. Funcionalidades o características principales

- Organización de una red para una pequeña empresa.
- Asignación de direcciones IP y resolución de nombres.
- Gestión de usuarios, grupos y permisos.
- Acceso a carpetas compartidas.
- Protección de los servicios mediante reglas de firewall.
- Almacenamiento y gestión de información mediante MariaDB.
- Supervisión del estado de los equipos y servicios mediante Zabbix.
- Realización y restauración de copias de seguridad.

## 7. Planificación

El proyecto se organizará en seis fases:

1. Planificación inicial.
2. Análisis y diseño.
3. Implementación de la infraestructura.
4. Pruebas y validación.
5. Documentación y despliegue.
6. Cierre del proyecto.

Las tareas se gestionarán mediante un tablero Kanban de Jira, donde se indicará su estado, estimación y dependencias.

## 8. Estado actual del proyecto

**Estado:** planificación y diseño inicial.

En esta fase estoy organizando las tareas, definiendo la arquitectura de la infraestructura y preparando las herramientas que utilizaré para desarrollar y documentar el proyecto.

Este apartado se actualizará conforme avance la implementación.

## 9. Diseño técnico

La infraestructura se desarrollará en un entorno virtualizado con VirtualBox. Se utilizará un servidor Ubuntu Server para alojar los servicios principales y un equipo cliente Ubuntu Desktop para realizar las pruebas de acceso y funcionamiento.

La arquitectura incluirá servicios de red, Samba, MariaDB y Zabbix. Los diagramas y la documentación técnica estarán disponibles en la carpeta `docs/diagramas/` de este repositorio.

## 10. Enlaces

- **Repositorio GitHub:** https://github.com/ainhoacalzado/Red-y-Servicios-Inform-ticos-para-una-Peque-a-Empresa
- **Tablero Jira:** https://ainhoacalzado.atlassian.net/jira/software/projects/KAN/boards/1?filter=&groupBy=none&atlOrigin=eyJpIjoiNjc4Y2E0YWRkNzhkNDYwN2JiZDY2ZjU0YmNlMzg3MmYiLCJwIjoiaiJ9
- **Página web del proyecto:** https://ainhoacalzado.github.io/Red-y-Servicios-Inform-ticos-para-una-Peque-a-Empresa/
