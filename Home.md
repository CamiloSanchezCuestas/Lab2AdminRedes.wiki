# Laboratorio de Administración de Redes #1

***

## 1. Introducción

Para la primera práctica de laboratorio del curso de Administración de Redes, al grupo de trabajo se le dio la tarea de realizar el montaje de una topología de red empresarial dada por el docente en Cisco Packet Tracer, para entre tantos objetivos de la práctica, hacer un repaso de los conceptos relacionados con redes LAN e IPv4. Para ello, al grupo de trabajo se le pidió ya dentro de la topología dada, desarrollar un esquema de direccionamiento IPv4de acuerdo a las necesidades de la red, hacer las configuraciones de los dispositivos, servicios y demás dentro de la topología, entre otros requerimientos que se irán abordando a lo largo del informe de laboratorio. Cabe mencionar que a lo largo de la creación de la topología y la configuración de dispositivos y servicios, el grupo de trabajo se rigió de acuerdo a los pasos a seguir en el procedimiento dado por el profesor, así como el material de estudio para poder manejar un trabajo organizado y fácil de exponer tanto en el presente informe de laboratorio como en el video expuesto al docente, en donde se responde los ítems y preguntas existentes en el documento entregado por el docente.

***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Después de revisar los ítems y requerimientos del laboratorio, el grupo de trabajo hizo uso de la topología de red empresarial para detectar los distintos dispositivos con los que el grupo de trabajo iba a trabajar, separándolos a partir de si eran dispositivos intermedios o terminales. En el caso de los dispositivos terminales se podían evidenciar 8 PC's enumerados consecutivamente, 2 impresoras, 4 ip phones, aparte de los servidores. En el caso de los dispositivos intermedios, se podían evidenciar 6 routers, 1 multilayer switch y 6 switches. A continuación se puede apreciar una imágen con la topología de red, en donde los dispositivos intermedios están señalizados con un color rojo y los dispositivos terminales con un color azul.

![Image1](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/94ddcdb7aa03958b6a7a0963f685f346b2151d45/1_se%C3%B1alizado.jpg)
> Imagen 1 - Topología de red con dispositivos clasificados.


### 2.2 Sala de Redes

4 de los routers estan asignados como Internet Service Providers, uno para Internet, uno para Bogotá, uno para Madrid y el FL que conecta Bogotá y Madrid. A esto se le añade la intranet de Bogota que se conecta al ISP de Bogotá, esta intranet esta conformada por una zona demilitarizada (DMZ) que contiene un servidor WEB y otro DNS, y 3 switches que conectan 4 computadores, 2 ip phones, 2 impresoras y un servidor DHCP al resto de la topología. Similarmente, la intranet de Madrid cuenta con la misma estructura, excepto por el servidor DHCP y la zona DMZ.

Para establecer una estructura de conexión en nuestra simulación en Cisco, hemos dispuesto los dispositivos siguiendo sus conexiones preexistentes. En el Rack 1, hemos asignado los siguientes dispositivos:

Rack 1:
- DNS Server
- Web Server
- Patch Panel B
- Patch Panel Interconexión 1

En el Rack 2, hemos acomodado:

Rack 2:
- DHCP Server
- R1_BOG
- SW1 Intranet
- SW2 Intranet
- SW3 Intranet
- Patch Panel Interconexión 2

En el Rack 3, se localizan:

Rack 3:
- SW_DMZ
- ISP BOG
- ISP FL
- ISP ESP
- ISP NET
- Patch Panel Interconexión 3

Finalmente, en el Rack 4 hemos asignado:

Rack 4:
- Multilayer Switch 0
- SW4 Intranet
- SW5 Intranet
- R2 ESP
- Patch Panel Interconexión 4

Hemos llevado a cabo estas conexiones utilizando los Patch Panel Interconexión, que se conectan mediante conexiones directas "punchdown". Por otro lado, los dispositivos como impresoras, computadoras y teléfonos están conectados a través de "copper wall mount". Cada uno de estos dispositivos está conectado al Jack 2 y su conexión "punchdown" se vincula en el primer rack, en el Patch Panel B.

Este enfoque de organización y conexión asegura una estructura lógica y ordenada para nuestra simulación en Cisco, facilitando la administración y la representación de la red.

![Tabla 1](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/a928f9a54c09ecc0d3cdc222092ec503c2e7a5e4/IMG1salaredes.jpg)
> Imagen 2 - Cableado estructurado desde vista lógica.

![Tabla 2](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/a928f9a54c09ecc0d3cdc222092ec503c2e7a5e4/IMG2salaredes.jpg)
> Imagen 3 - Racks con cableado estructurado desde vista física.

### 2.3 Topología

Para el caso de esta práctica de laboratorio, la topología de red empresarial fue previsualizada, o mejor dicho ya venía prediseñada gracias al docente, es decir, dentro del documento dado al grupo de trabajo, en el apartado de "Procedimiento", en la figura 1 del documento (ver al final del párrafo) se podía visualizar la topología con la que se trabajó este laboratorio, en donde están presentes: una Zona Desmilitarizada donde se encuentran un servidor WEB y un servidor DNS con su respectivo switch. Así, también contamos con una sede, o mejor dicho red LAN llamada INTRANET en Bogotá con sus respectivos dispositivos, así como una red LAN llamada INTRANET en Madrid y la WAN Internet donde se encuentran los routers interconectados entre si (mejor identificador como ISP).

![Image2](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/170ed084f74802b4097dc8350ac9a0eae2121ae3/2.png)
> Imagen 4 - Topología de red señalizada por redes LAN y WAN.


#### 2.3.1 Subneteo

Subneteo para más de 1000 hosts en las redes de Intranet BOG y MAD, y para 10 hosts en la red DMZ:

Para lograr una segmentación eficiente y aprovechar al máximo las direcciones IP disponibles, realizaremos un subneteo en las redes de Intranet BOG y MAD, mientras que en la red DMZ ajustaremos la máscara de subred para adaptarnos a la cantidad de hosts requerida.

Intranet BOG: 172.18.0.0/16: 

Para más de 1000 hosts, necesitamos subredes más pequeñas que un /16. Vamos a usar una máscara de /22 (255.255.252.0), lo que nos brinda 1024 direcciones IP por subred. Las cinco VLANs quedarán segmentadas de la siguiente manera:
•	Guest (VLAN 10): 172.18.0.0/22
•	Internal (VLAN 4): 172.18.4.0/22
•	ServerPrint (VLAN 8): 172.18.8.0/22
•	VOIP (VLAN 16): 172.18.16.0/22
•	Native (VLAN 20): 172.18.20.0/22

Intranet MAD: 10.2.0.0/8:

Al igual que en BOG, utilizaremos subredes /22 para alojar más de 1000 hosts. Las cinco VLANs quedarán segmentadas así:
•	Guest (VLAN 10): 10.2.0.0/22
•	Internal (VLAN 4): 10.2.4.0/22
•	ServerPrint (VLAN 8): 10.2.8.0/22
•	VOIP (VLAN 16): 10.2.16.0/22
•	Native (VLAN 20): 10.2.20.0/22

DMZ: 161.130.3.0/24:
Dado que solo necesitamos 10 direcciones IP, podemos ajustar la máscara de subred a /28 (255.255.255.240). Esto nos proporciona 16 direcciones IP, de las cuales 14 son utilizables para hosts.

Tabla de Subneteo: 

![Imagen 3](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/4bf0d827ddb61bb63d962fbdc61d38f27d1c6941/SubneteoTab.jpg)
> Imagen 5 - Tabla subneteo de direcciones IPv4 - .


#### Direccionamiento

En la arquitectura de red detallada en la tabla de direccionamiento, se establece un esquema de asignación de direcciones IP para distintos dispositivos y redes, tanto en la Intranet de Bogotá (BOG) como en la Intranet de Madrid (MAD), así como en la zona de la Demilitarized Zone (DMZ) y enlaces de Internet. A continuación, se proporciona una descripción detallada de este direccionamiento:

Intranet BOG:

Guest VLAN (VLAN 10): Los dispositivos PC1 a PC3 están asignados a esta VLAN. Cada uno recibe direcciones IP de la subred 172.18.0.0/22, lo que permite hasta 1022 hosts. Por ejemplo, PC1 tiene la dirección IP 172.18.0.4 y el rango de hosts disponibles es de 172.18.0.4 a 172.18.3.254.

Internal VLAN (VLAN 4): Los dispositivos PC2 a PC4 se encuentran en esta VLAN, con direcciones IP de la subred 172.18.4.0/22. Por ejemplo, PC2 tiene la dirección IP 172.18.4.4 y el rango de hosts disponibles es de 172.18.4.4 a 172.18.7.254.

ServerPrint VLAN (VLAN 8): Las impresoras y el servidor DHCP están asignados a esta VLAN. Por ejemplo, Printer0 tiene la dirección IP 172.18.8.4 y el rango de hosts disponibles es de 172.18.8.4 a 172.18.11.254.

VOIP VLAN (VLAN 16): Los teléfonos IP se encuentran en esta VLAN, con direcciones IP de la subred 172.18.16.0/22. Por ejemplo, IP phone0 tiene la dirección IP 172.18.16.1 y el rango de hosts disponibles es de 172.18.16.1 a 172.18.19.254.

Switches y Enrutador (VLANs 10, 4, 8, 16, 20): Los switches SW1, SW2, SW3_intranet y el enrutador R1_BOG están conectados a múltiples VLANs. Sus direcciones IP y máscaras de subred se configuran para permitir la comunicación en las respectivas VLANs.

Intranet MAD:

Guest VLAN (VLAN 10): Los dispositivos PC5 a PC8 están asignados a esta VLAN. Cada uno recibe direcciones IP de la subred 10.2.0.0/22. Por ejemplo, PC5 tiene la dirección IP 10.2.0.4 y el rango de hosts disponibles es de 10.2.0.4 a 10.2.3.254.

Internal VLAN (VLAN 4): Los dispositivos PC6 y PC7 se encuentran en esta VLAN, con direcciones IP de la subred 10.2.4.0/22. Por ejemplo, PC6 tiene la dirección IP 10.2.4.4 y el rango de hosts disponibles es de 10.2.4.4 a 10.2.7.254.

ServerPrint VLAN (VLAN 8): Las impresoras están asignadas a esta VLAN, con direcciones IP de la subred 10.2.8.0/22. Por ejemplo, Printer2 tiene la dirección IP 10.2.8.4 y el rango de hosts disponibles es de 10.2.8.4 a 10.2.11.254.

VOIP VLAN (VLAN 16): Los teléfonos IP se encuentran en esta VLAN, con direcciones IP de la subred 10.2.16.0/22. Por ejemplo, IP phone2 tiene la dirección IP 10.2.16.4 y el rango de hosts disponibles es de 10.2.16.4 a 10.2.19.254.

Switches y Multilayer Switch (VLANs 10, 4, 8, 16, 20): Los switches SW4, SW5, MSW0_intranet y el multilayer switch están conectados a múltiples VLANs y su configuración se adapta a la asignación de direcciones en cada VLAN.

DMZ:

Vlan1 (DMZ): El switch SW_DMZ está en esta VLAN con la dirección IP 161.130.3.1 y máscara de subred 255.255.255.240.

Web_Server y DNS server: Cada uno de estos servidores está asignado a una dirección IP específica en la red DMZ (161.130.3.2 y 161.130.3.3), con máscara de subred 255.255.255.240.

Internet:

R1_BOG, ISP_BOG, ISP_NET, ISP_ESP: Los enrutadores y proveedores de servicios están configurados con direcciones IP y máscaras de subred adecuadas para su función en la red.
En resumen, este detallado esquema de direccionamiento permite una distribución eficiente de direcciones IP en función de las necesidades específicas de cada red y VLAN

Tabla de direccionamiento: 

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/7e39e44f8e4c9cb3ce592c280fc8c6d4760daf11/TabDirecciona.jpg)
> Imagen 6 - Tabla direccionamiento de la red.
 
***

## 3. Configuración y Verificación.

### 3.1 Configuración básica


#### 3.1.1 Configuración básica switches y routers

Primeramente, para habilitar la conectividad serial, se tomó la decisión de apagar todos los routers y agregarles el módulo "NM-4A/S". Este módulo proporciona los puertos necesarios para los cables seriales y permitirá las conexiones requeridas entre los routers. 
Seguido a esto, se aplico la configuración básica de asignación de direcciones para todos los dispositivos, exceptuando los de la intranet Bogota, que tienen el server DHCP designado para eso. Además se definieron los hostnames y password (cisco) para cada dispositivo, junto con cada VLANs solicitada. La salidas troncales se conectaron a otros switches, routers y el multilayer switch, y los puertos de acceso a las impresoras, computadores y telefonos. 
Al DMZ se le asignó la subred única 161.130.3.0/28, que por si sola satisface todos los requerimientos.
Para la Intranet Bogotá se definieron las siguientes VLANs:
Vlan Guest: "172.18.0.0/22"
Vlan Internal: "172.18.4.0/22"
Vlan ServerPrint: "172.18.8.0/22"
Vlan VOIP: "172.18.12.0/22"
Vlan Native: "172.18.16.0/22"

Y para la intranet Madrid se definieron las siguientes VLANs:
Vlan 10 (guest): 10.2.0.0/22
Vlan 4 (internal): 10.2.4.0/22
Vlan 8 (ServerPrint): 10.2.8.0/22
Vlan 16 (VOIP): 10.2.16.0/22
Vlan 20 (native): 10.2.20.0/22

Una vez establecido este marco, pasamos a configurar los routers y a crear subinterfaces para cada VLAN existente.
Para el multilayer switch se aplicó la misma configuración para definir las VLANs dentro de la intranet Madrid, con las mismas subredes previamente seleccionadas.


#### 3.1.2 Configuración servidores

DNS
WEB

Se solicitó añadir un servidor DHCP a la intranet, así que la siguiente tarea consistió en habilitar el router para asignar direcciones IP automáticamente mediante este servidor. Utilizamos el comando "dhcp pool" para cada VLAN, configurando la "network", la puerta de enlace predeterminada y los servidores DNS. Dado que el switch ya tenía conocimiento de a qué dispositivo asignar la dirección IP en función de la VLAN, este proceso se automatizó de manera eficiente.


#### 3.1.3 Configuración Routing Protocol OSPF

Para garantizar el acceso de todos los dispositivos se implemento el protocolo de enrutamiento OSPF, en cada router con conección al Internet/ISP. La configuración de OSPF se realizó en todos los routers mediante el comando "router ospf 1". Esto nos permitió definir las direcciones de las conexiones seriales en cada router, lo que facilitó la transferencia de información entre la red de Madrid y los servidores. En los routers conectados a las redes también configuramos el paso de tráfico de cada VLAN de manera adecuada, garantizando una comunicación fluida y segura.

#### 3.1.4 Configuración ACL y NAT

Para satisfacer los requisitos de los filtros de paquetes establecidos por el Departamento de Tecnología, necesitaremos utilizar servicios de Network Address Translation (NAT) y listas de control de acceso (ACL) en los routers de la red. ACL se usa con el proposito de limitar y restringir los accesos desde distintos puertos y routers de cada intranet, y el NAT se implementa para traducir direcciones IP de origen o destino en caso de ser necesario. Estas tecnologías en tándem aseguran una comunicación efectiva bajo las restricciones de Departamento de Tecnología.

### 3.2 Verificación General 

#### 3.2.1 Verificación configuración routers y switches

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/d875b85236bc6a797843a65b7f41c4eaa7314a75/VeriSwitches.jpeg)
> Imagen 7 - Verificación Switches.

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/d875b85236bc6a797843a65b7f41c4eaa7314a75/VeriRouter.jpeg)
> Imagen 8 - Verificación Router .

#### 3.2.2 Verificación DHCP

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/285c02cd8a5781b0623324f471b823b2fbbfd6da/VeriDHCP.jpeg)
> Imagen 9 - Verificación DHCP de un PC.

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/285c02cd8a5781b0623324f471b823b2fbbfd6da/veriDHCP2.jpeg)
> Imagen 10 - Verificación Vlan Servidor DHCP.

#### 3.2.3 Verificación Conectividad Vlans

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/285c02cd8a5781b0623324f471b823b2fbbfd6da/VERIvlans.jpeg)
> Imagen 11 - Verificación Vlans switches.

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/285c02cd8a5781b0623324f471b823b2fbbfd6da/veriping.jpeg)
> Imagen 11 - Verificación conectividad misma y diferente Vlans.

#### 3.2.4 Verificación servidores WEB y DNS

![Image 4](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/285c02cd8a5781b0623324f471b823b2fbbfd6da/veriwebdns.jpeg)
> Imagen 12 - Verificación servidores WEB y DNS.

***
## 4. RESULTADOS Y ANÁLISIS

### 4.1 Pregunta 1
Tabla subneteo:

![Image 7](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/4bf0d827ddb61bb63d962fbdc61d38f27d1c6941/SubneteoTab.jpg)

Esta tabla describe la configuración de direccionamiento en la red de manera detallada. Cada fila representa una subred específica dentro de cada segmento de la red, y proporciona información esencial para comprender cómo las direcciones IP están asignadas y cómo se divide el espacio de direcciones.

Por ejemplo, en la red "Intranet BOG", la primera fila indica que la subred "172.18.0.0/22" utiliza una máscara de subred "255.255.252.0". Esta máscara permite que existan 1022 direcciones IP disponibles en esa subred. El rango de direcciones IP utilizables en esta subred va desde "172.18.0.1" hasta "172.18.3.254". Lo mismo ocurre con las otras subredes en "Intranet BOG" y también en "Intranet MAD".

En la red "DMZ", la subred "161.130.3.0/28" está configurada con una máscara de subred "255.255.255.240", lo que significa que hay 16 direcciones IP disponibles en total. El rango de direcciones IP va desde "161.130.3.1" hasta "161.130.3.14".

En resumen, esta tabla ofrece una visión rápida y clara de cómo se asignan las direcciones IP en cada subred, cuántas direcciones son utilizables y cuáles son los rangos específicos para cada segmento de la red. Esto facilita la administración y el seguimiento del direccionamiento en la red en general.

Tabla direccionamiento: 

![Image 6](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/7e39e44f8e4c9cb3ce592c280fc8c6d4760daf11/TabDirecciona.jpg)

La tabla de direccionamiento desglosa cómo se han asignado las direcciones IP en la red para diferentes dispositivos y segmentos específicos. Cada fila de la tabla representa un conjunto de dispositivos conectados a una VLAN particular y proporciona información clave sobre su configuración de red. Por ejemplo, en la red Intranet BOG, los dispositivos PC1 a PC3 pertenecen a la VLAN "Guest". Estos dispositivos tienen direcciones IP dentro de la subred 172.18.0.0/22. Por ejemplo, PC1 posee la dirección IP 172.18.0.4, y el rango de direcciones disponibles para esta VLAN abarca desde 172.18.0.4 hasta 172.18.3.254.

La tabla también describe otros dispositivos como impresoras, teléfonos IP y switches, todos vinculados a sus respectivas VLANs y puertos. Esto posibilita la segmentación ordenada de la red, asegurando que los dispositivos dentro de una misma VLAN puedan comunicarse eficientemente entre sí. Además, se detallan conexiones importantes, como los enlaces entre los routers y proveedores de servicios en Internet, lo que contribuye a una comprensión completa de cómo los datos fluyen a través de la red. En resumen, la tabla de direccionamiento es una herramienta esencial para organizar y administrar las direcciones IP en la red, permitiendo un enrutamiento efectivo y una comunicación fluida entre los dispositivos.

### 4.2 Pregunta 2

Las tablas de direccionamiento presentadas detallan la asignación de direcciones IP en diferentes segmentos de una red empresarial. En ellas, se especifican las subredes, máscaras de subred, rangos de direcciones IP y VLANs correspondientes para dispositivos como PCs, impresoras, servidores y switches en las redes "Intranet BOG", "Intranet MAD" y "DMZ". Este enfoque metódico de direccionamiento es crucial para el funcionamiento fluido de una red empresarial, ya que permite la identificación y comunicación eficiente entre dispositivos, segmentando el tráfico según la función y ubicación. Además, se emplea el protocolo de enrutamiento OSPF (Open Shortest Path First) para garantizar la conectividad en la red de Madrid. OSPF es un protocolo de estado de enlace que calcula las rutas más cortas y actualiza automáticamente la tabla de enrutamiento, permitiendo que la red de Madrid acceda a los servidores a través de un enrutamiento eficiente y confiable.

Para habilitar el acceso a la página web y los servidores DNS, se configuran el servidor web y el servidor DNS en la red DMZ. Se establecen restricciones utilizando listas de control de acceso (ACLs) para determinar qué dispositivos pueden acceder a través de los puertos 80 y 443. Esto se conoce como control de acceso basado en puertos (Port-Based Access Control), y asegura que los usuarios adecuados accedan a los recursos apropiados en función del protocolo utilizado.

En la red "Intranet BOG", la asignación de direcciones IP se realiza mediante un servidor DHCP que automáticamente proporciona direcciones IP a dispositivos en la red, garantizando una administración centralizada y eficiente de las direcciones IP. En cambio, en la red "Intranet MAD", el enrutador (router) asume la función de servidor DHCP mediante la configuración de "dhcp pool", permitiendo que los dispositivos de esa red reciban direcciones IP automáticamente.

En conjunto, esta planificación y configuración detallada optimiza la conectividad, seguridad y administración de una red empresarial, permitiendo una comunicación efectiva, acceso a recursos y gestión simplificada de direcciones IP.


***
## 5. Retos y Recomendaciones del grupo de trabajo

A lo largo de la práctica de laboratorio se presentaron problemas, obstáculos y retos que pudieron frenar la realización del mismo, pero después de hacer la debida investigación dichos retos fueron fáciles de superar. A continuación se exponen los retos que tuvo que enfrentar el grupo de trabajo y que solución encontraron para estos mismos:

Durante el establecimiento de la topología de red empresarial dada por el docente dentro de nuestro archivo .pkt, se nos presentaron obstáculos al trabajar con el router recomendado para la práctica de laboratorio, ya que este no contaba con un puerto designado para el cable serial, el cual es esencial para generar conexión con otros routers. Después de investigar y evaluar soluciones, el grupo de trabajo optó por una actualización de los routers que habilitara la conectividad serial, para hacer de esto posible se apagaron todos los routers y se les agregó el módulo "NM-4A/S". Dicho módulo proporciona los puertos necesarios para el cable serial requerido y así genera la conexión entre routers. Ya con este problema resuelto el grupo de trabajo fue capaz de seguir adelante con la asignación de direcciones IP, tal como se vio en el apartado de montaje.
***
## 6. Conclusiones

En conclusión, el grupo de trabajo considera que la presente práctica de laboratorio fue un éxito. De forma sintetizada, se puede afirmar que se satisfacen las necesidades de la topología de red, así como existe una correcta comunicación entre los múltiples dispositivos de la topología y sin retardos en estas mismas. Al momento de presentar problemas en el transcurso de la práctica de laboratorio el grupo fue capaz de revisar, investigar y dar solución a dichos obstáculos y llegar al resultado final de la práctica. Por otro lado, se le pudo dar respuesta a las preguntas planteadas por el docente dentro del documento dado al grupo de trabajo, a excepción de la tercera pregunta. Se pudo realizar la topología presente en el documento y construir las redes WAN y LAN requeridas utilizando subnetting-VLSM. De la misma forma, se pudo configurar los servicios DHCP, NAT Y ACL dentro de las redes LAN dadas, así como el servicio HTTP y DNS para contenidos WEB; el cual posteriormente permitió al grupo de trabajo realizar una simulación y de ella analizar el flujo de datos del servicio HTTP por toda la red empresarial.

***

## 7. Referencias

[1] Cisco (2014). Packet Tracer: configuración de ACL estándar [Online]. Available:  https://www.sapalomera.cat/moodlecf/RS/2/course/files/9.2.1.10%20Packet%20Tracer%20Configuring%20Standard%20ACLs%20Instructions.pdf

[2] Polar91 (27/09/2017). Configure Multilayer Switch on Packet Tracer [Online]. Available: https://polar91.wordpress.com/2017/09/27/configure-multilayer-switch-on-packet-tracer/

[3] "Small-medium-sized Enterprise Network", class notes for INFORM 275504-1, Departamento de Ingeniería, Universidad de la Sabana, 2023-2.

[4] El Profe Tech (27/03/2023) Configurar SERVIDOR DNS Y WEB EN PACKET TRACER | Configurar servidor dns y http packet tracer [Online]. Available: https://www.youtube.com/watch?v=GKQszQ4ZGwY

[5] Sal Rodriguez (07/02/2020) Crear Red con 3 router en Packet tracer [Online]. Available: https://youtu.be/v6Eo3e8pX38

[6] El Profe Tech (31/08/2022) Configurar dos redes LAN (Dos ciudades) | Configuración Red WAN Packet Tracer [Online]. Available: https://youtu.be/M9LDWjAAqgk

[7] Alvaro Rugama (19/07/2015) VLAN + DHCP [Online]. Available: https://www.youtube.com/watch?v=lAgDtUKnbf0

[8] JLSOFTWARE (25/02/2021) Dhcp y Vlans Ipv4 en Switch multicapa | 2021 Cisco Packet Tracer [Online]. Available: https://www.youtube.com/watch?v=13ksikxagQw

[9] Antonio Herrerías (23/02/2015) Configuración de 4 Teléfonos IP de Cisco - Simulación de Packet Tracer [Online]. Available: https://www.youtube.com/watch?v=9CRiZS4l8wg

