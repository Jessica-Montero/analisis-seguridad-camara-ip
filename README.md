# Evaluación de seguridad de una cámara IP

## Descripción del proyecto

Este proyecto consiste en una evaluación de seguridad de una cámara IP doméstica dentro de un entorno de laboratorio controlado.

El objetivo fue identificar servicios de red expuestos, observar parte de la comunicación del dispositivo y reconocer posibles riesgos de seguridad asociados con dispositivos IoT.

## Objetivos

- Identificar los servicios y puertos de red disponibles.
- Observar el tráfico de red generado por el dispositivo.
- Reconocer posibles riesgos de seguridad.
- Proponer medidas para mejorar la protección del dispositivo.

## Herramientas utilizadas

- **Kali Linux:** sistema operativo utilizado para las pruebas.
- **Nmap:** identificación de puertos y servicios de red.
- **Wireshark:** captura y análisis del tráfico de red.
- **VirtualBox:** entorno de virtualización utilizado para ejecutar Kali Linux.

## Dispositivo evaluado

- Tipo: cámara IP doméstica.
- Modelo identificado: AXT3710D.
- Aplicación de gestión: V380 Pro.

## Principales actividades realizadas

1. Reconocimiento de la red del laboratorio.
2. Escaneo de puertos y detección de servicios mediante Nmap.
3. Captura y revisión de tráfico de red con Wireshark.
4. Identificación de posibles riesgos.
5. Elaboración de recomendaciones de seguridad.

## Resultados principales

- Se identificó el puerto TCP 8800 abierto.
- Los puertos 554 y 8554 se encontraron cerrados durante el análisis.
- Se observaron paquetes ICMP, solicitudes HTTP y mensajes asociados al inicio de conexiones TLS.
- Se identificó que ONVIF estaba desactivado en la configuración de la aplicación.

Los resultados corresponden únicamente a las pruebas realizadas en el entorno de laboratorio. No se realizaron intentos de explotación de vulnerabilidades.

## Recomendaciones de seguridad

- Utilizar contraseñas únicas y seguras.
- Mantener actualizado el firmware.
- Desactivar servicios que no sean necesarios.
- Separar los dispositivos IoT de la red principal mediante una red independiente o VLAN.
- Revisar la seguridad de las comunicaciones del dispositivo.

## Consideraciones

Las pruebas se realizaron en un entorno de laboratorio controlado. Las direcciones de red que aparecen en la documentación pública fueron sustituidas por direcciones reservadas para ejemplos y documentación.

## Aprendizajes

Este laboratorio permitió aplicar herramientas de reconocimiento y análisis de tráfico de red, así como comprender algunos de los riesgos que pueden presentar los dispositivos IoT cuando no cuentan con una configuración de seguridad adecuada.
