# Laboratorio #2 Redes y Comunicación de datos
## 1. Introducción
El internet se ha vuelto una herramienta fundamental para casi todas las empresas ya que a través de este se realizan muchas de las operaciones más importantes de la empresa, funciones tales como la información de los empleados, información de la empresa y entre otras importantes funciones y a pesar de que esta información se puede guardar en un servidor, las empresas pequeñas no cuentan con ese tipo de presupuesto, así que por esa razón y otras mas existen las redes SOHO (Small Office Home Office).

Una red SOHO se refiere a una conexión de red LAN ethernet por un cable o una combinación de conexiones por cable o inalámbricas estas redes suelen implicar a un número reducido de empleados, normalmente entre 1 y 10. Permite un flujo fluido de información y datos, lo que permite a los empleados colaborar eficazmente y acceder a recursos compartidos.

Comprendido lo anterior en este proyecto se encontrará el cómo se hizo y configuro una red SOHO, y como se conectó está a internet para llegar a un servidores en otro lugar, en otras palabras la configuración de una red WAN en la herramienta Cisco Packet Tracer y como se implemento el cableado estructurado, subneteo y la configuración de los dispositivos de internet.

## 2. Montaje
### 2.1 Elementos de red

![image](https://github.com/user-attachments/assets/d15c4a64-c459-4dcc-a26b-037d1ecd709f)

En este proyecto se utilizaron los siguientes dispossitivos

• Red SOHO
 - Dispositivos de red:
  - 3 Switch – Capa 2
  - Access Point – Capa 2
  - 1 WLC (Wireless LAN Controler) – Capa 3
  - Router – Capa 3
  - Nodos:
  - 4 Desktop
  - 1 Laptop
  - 1 Tablet
  - 1 Smartphone
  - 2 Impresoras
  - 1 Servidor DHCP

![image](https://github.com/user-attachments/assets/3d392ce9-bb38-4f47-b7e0-1d61030da555)

Figura 1. Red SOHO 

• Servers
 - Dispositivos de Red:
  - 1 Switch – Capa 2
  - 1 Router - Capa 3
 - Nodos: 
  - Servidor Web
  - Servidor DNS

![image](https://github.com/user-attachments/assets/980064ea-d8b0-4c4c-824d-f08a4c1e1a4c)

Figura 2. Sevrers

• Internet
 -Dispositivos de Red:
  - 3 Router ISP – Capa 3 

![image](https://github.com/user-attachments/assets/cd1aa1f3-6b38-46c6-9191-25e7d584434c)

Figura 3. Internet


En este proyecto se utilizaron los siguientes dispositivos
• Dispositivos de red:
 - 4 switch - Dispositivo de capa 2
 - 1 Wireless LAN Controler (WLC) – Dispositivo de capa 3
 - 1 Access Point (Dispositivo de Capa 2)
 - 5 Router, 2 Usados como Router y 3 Usados como Internet Service Provider (ISP) para simular la red de internet – Dispositivos de Capa 3
• Nodos:
 - 4 Computadores
 - 1 Tablet
 - 1 Laptop
 - 1 Smartphone
 - 1 Impresora
 - 3 servidores


(Foto de la tipología que nos dio el profesor. Cuales solo dispositivos de capa 2, capa 3, etc. Cuales dispositivos son nodos intermedios y cuales terminales. Dentro de que red estan los dispositivos (unos routers pertenecen a 2: por ejemplo ISP_BOG esta en la red de internet y en la wan).) 

### 2.2 Sala de redes
(Que hay en cada rack. Como estan conectados entre si los patchPannels de interconexion. Imagen de racks y de la sala)

### 2.3 Tipología

En este proyecto se usan tres tipologías de red la primera son redes LAN donde una de ellas es la red SOHO, y la otra es donde están los servidores. Las redes VLAN, las redes VLAN (Virtual Local Area Network) que están dentro de la red SOHO y son 4 de ellas y se les dio nombre de “Guest” con una ID 20 y están conectados los dispositivos PC1-4 y smarthpone, la siguiente VLAN tiene como nombre “Internal” con id 40 y tiene conectados los dispositivos PC2-4 y tablet, la otra red VLAN tiene como nombre “TI Staff” con ID 55 y tiene conectads los dispositivos server, printer y laptop 

![image](https://github.com/user-attachments/assets/d93fd559-7964-4a89-8f94-424b421ea8a8)

Figura 2. VLANs

Y por ultimo la tipologia WAN, que es toda la red incluyendo los ISP que simularon lo que es la red de internet
(Que redes hay(WANs, LANs, SOHO, Interntet, Servidores))

#### 2.3.1 Subneteo
(Procedimiento detallado de como se hizo el subneteo. Imagen de la tabla de subneteo)

#### 2.3.2 Direccionamiento
(Tabla de direccionamiento y su explicacion)

## 3. Configuración y verificación
(TODAS las configuraciones. Con las preguntas que hay en procedimiento. (FALTAN SUBTITULOS TODAVIA))

## 4. Resultados y análisis
(TODO lo que pide en el pdf con las instrucciones del laboratorio)

## 5. Retos presentados y recomendaciones
(Con respecto a aspectos tecnicos y de trabajo en equipo)

## 6. Conclusiones
(Conclusiones del laboratorio)

## Referencias
[1] Howard. “Construyendo una red SOHO robusta: dispositivos esenciales y guía de configuración | Comunidad FS”. Knowledge. Accedido el 25 de septiembre de 2024. [En línea]. Disponible: https://community.fs.com/es/article/what-is-a-small-office-home-office-soho-network-and-how-to-set-up-one.html


