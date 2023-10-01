# Laboratorio de Administración de Redes #2

***

## 1. Introducción

Para la segunda práctica de laboratorio del curso de Administración de Redes, al grupo de trabajo se le dio la tarea de realizar el montaje de una topología de red empresarial dada por el docente en Cisco Packet Tracer, para entre tantos objetivos de la práctica, hacer un repaso de los conceptos relacionados con redes LAN e IPv4. Para ello, al grupo de trabajo se le pidió ya dentro de la topología dada, desarrollar un esquema de direccionamiento IPv4de acuerdo a las necesidades de la red, hacer las configuraciones de los dispositivos, servicios y demás dentro de la topología, entre otros requerimientos que se irán abordando a lo largo del informe de laboratorio. Cabe mencionar que a lo largo de la creación de la topología y la configuración de dispositivos y servicios, el grupo de trabajo se rigió de acuerdo a los pasos a seguir en el procedimiento dado por el profesor, así como el material de estudio para poder manejar un trabajo organizado y fácil de exponer tanto en el presente informe de laboratorio como en el video expuesto al docente, en donde se responde los ítems y preguntas existentes en el documento entregado por el docente.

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

## 3. Configuración y verificación

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/625051e8-4c12-4723-b753-53f52e743936)
> Imagen 7 - Tabla de direccionamiento IPv6.

### 3.1. Subneteo

#### 3.1.1. Paso 1: Selección del Rango de Direcciones IPv6:

Elegimos el rango de direcciones IPv6 2001:1200:A2::/64 como nuestro punto de partida. Este rango nos brinda suficiente espacio para asignar subredes a cada una de nuestras VLANs.

#### 3.1.2. Paso 2: Determinación de la Cantidad de Subredes Requeridas:

Identificamos las VLANs que necesitamos y determinamos la cantidad de subredes necesarias, en nuestro caso, cinco subredes para Guest, Internal, ServerPrint, VOIP y Native.

#### 3.1.3. Paso 3: Cálculo de la Máscara de Subred:

Para dividir el rango de direcciones en subredes más pequeñas, calculamos la máscara de subred adecuada. Dado que estamos utilizando /64 por defecto en IPv6, decidimos asignar /64 a cada una de nuestras subredes.

#### 3.1.4. Paso 4: Asignación de Direcciones IPv6 a las Subredes:

Dividimos el rango 2001:1200:A2::/64 en cinco subredes con las siguientes direcciones base:

•	Guest: 2001:1200:A2:1::/64

•	Internal: 2001:1200:A2:2::/64

•	ServerPrint: 2001:1200:A2:3::/64

•	VOIP: 2001:1200:A2:4::/64

•	Native: 2001:1200:A2:5::/64

Cada una de estas subredes es lo suficientemente grande como para acomodar dispositivos y hosts dentro de su VLAN respectiva.


Para las otras redes la tabla queda de la siguiente manera: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/0348f4ed-632a-4a0c-8f86-055639654b78)


 
### 3.2. DHCPv6:

Para habilitar la configuración automática de redes IPv6 en nuestra topología, hemos empleado el servicio DHCPv6. En particular, en la red de Bogotá, disponemos de un servidor dedicado que opera este servicio con el propósito de asignar direcciones IPv6 de manera automática a todos los dispositivos que se conecten a la red. La configuración de este servidor no se limita únicamente a la asignación de direcciones IPv6; también nos permite ofrecer información crucial, como la puerta de enlace (Gateway) y los servidores DNS pertinentes.


A continuación, presentamos la estructura del servidor DHCP, que se encuentra diseñado de la siguiente manera:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/fa8b8214-39ee-425f-8e31-df97897fced2)

Y aquí un ejemplo de cómo se ve en un computador (PC2):

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/61f7679c-b955-4d3d-9c31-82d4af3f6a36)

En el caso de la red de España no había un servidor DHCP por lo que esta configuración se hace directamente desde el router, en este caso R2_ESP, aquí se utilizan los comandos correspondientes para asignarles las direcciones ipv6 a cada dispositivo de la red, algunos de los comandos son los siguientes: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/18cca274-ff65-4098-ab87-adabe4aee6ec)

En este caso este sería para asignarle automáticamente la dirección ipv6 a al dispositivo que accede a la vlan 10, (Guest), pero se configura igual para cada vlan diferente.

En aras de garantizar que cada dispositivo tenga acceso a su VLAN correspondiente, se procedió a configurar minuciosamente cada uno de los switches involucrados en ambas redes. Es importante destacar que, en este escenario, la configuración aplicada a los switches de ambas redes fue idéntica.

### 3.3. Configuración de las VLANs:

La configuración de las VLANs se expone como una etapa fundamental en el proceso. Después de su creación, los puertos que enlazan con otros switches o con el router se establecen en modo "trunk". Esto permite que todos los dispositivos asociados a dichos puertos tengan acceso sin restricciones a todas las VLANs. Por otra parte, para los dispositivos que únicamente necesitan conectarse a una VLAN en particular, se configuran los puertos en modo "acceso". Esta configuración puntual desempeña un papel crítico al informar al servidor DHCPv6 sobre la pertenencia de cada dispositivo a su respectiva red.

#### 3.3.1. Ventajas de esta Configuración:

Esta estrategia de configuración garantiza una gestión eficaz de las VLANs y optimiza el despliegue de recursos en la red. Al asignar puertos en modo "trunk" para interconexiones y puertos en modo "acceso" para dispositivos individuales, se logra un equilibrio entre la seguridad y la accesibilidad. Además, facilita el trabajo del servidor DHCPv6 al identificar claramente a qué red pertenece cada dispositivo, lo que resulta en una asignación de direcciones IPv6 más precisa y eficiente.

En resumen, la configuración de las VLANs desempeña un papel crítico en la organización y eficiencia de la red. La decisión de utilizar puertos en modo "trunk" o "acceso" se basa en las necesidades específicas de cada dispositivo y VLAN. Este enfoque no solo mejora la seguridad de la red al limitar el acceso solo a las VLANs pertinentes, sino que también optimiza el funcionamiento del servidor DHCPv6 al brindarle información precisa sobre la afiliación de los dispositivos a cada red. En última instancia, esta configuración contribuye a una red más eficiente y segura para todos los usuarios y dispositivos involucrados.


### 3.4. Enrutamiento EIGRP 1 y EIGRPv6 

A continuación, se detalla la configuración realizada en los enlaces seriales entre los routers interconectados. Para esta configuración, se optó por asignar direcciones IPv4 pertenecientes a la red 190.90.2.0/24, las cuales se sometieron a un proceso de subneteo. Como resultado, se obtuvieron las siguientes redes disponibles:

•	190.90.2.1/30

•	190.90.2.5/30

•	190.90.2.10/30

•	190.90.2.6/30

•	190.90.2.21/30

•	190.90.2.2/30

•	190.90.2.9/30

•	190.90.2.19/30

•	190.90.2.18/30

•	190.90.2.22/30

Esta estrategia de asignación permitió que cada enlace serial compartiera el mismo espacio de red, lo que facilitó la comunicación efectiva entre ellos.

Por otro lado, en el caso de los enlaces seriales configurados con direcciones IPv6, se siguió la tabla de subneteo correspondiente. Para el enrutamiento, se implementó el protocolo EIGRP, utilizando EIGRP 1 para la red de Internet y EIGRPv6 para los enlaces IPv6. Este enfoque garantizó una administración eficiente de la red y un óptimo funcionamiento de la comunicación en ambos entornos.
Para verificar que se realizó correctamente el enrutamiento EIGRP, en el caso de IPv4 utilizamos el comando "show ip eigrp neigh" que por ejemplo en el router ISP_NET nos muestra lo siguiente:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/953840ad-0bdc-4728-99d8-c3364f1478d4)

Como podemos ver este tiene a tres “vecinos” ya que son sus 3 interfaces seriales que detectan a otros protocolos eigrp en el enlace correspondiente.

En el caso de ipv6 el comando es #show ipv6 eigrp neigh que por ejemplo en el router R1_BOG, nos muestra lo siguiente: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/99787ad6-4d0f-4f4f-9d57-075ad920d778)

### 3.5. Creación de túnel IPv6IP ISATAP:

La configuración del túnel ha sido un paso crucial en nuestra implementación, donde hemos empleado el protocolo IPv6IP ISATAP. Para comprender a fondo esta elección, es importante definir el protocolo ISATAP y su función en este contexto.

Protocolo ISATAP (Intra-Site Automatic Tunnel Addressing Protocol):

ISATAP es un protocolo que se utiliza para permitir la comunicación entre dispositivos IPv6 a través de redes IPv4. Su función principal es la de facilitar la transición de IPv4 a IPv6 en entornos donde coexisten ambas versiones de IP. ISATAP logra esto creando túneles virtuales que encapsulan paquetes IPv6 en paquetes IPv4 para su tránsito a través de una red IPv4.

#### 3.5.1. Configuración del Túnel:

En nuestro caso, hemos configurado un túnel entre los routers ISP_BOG e ISP_ESP para permitir que los paquetes IPv6 atraviesen una red IPv4 de manera eficiente. El proceso de configuración implica varios pasos.

##### 3.5.1.1. Paso 1: Asignación de ID al Túnel:

Para iniciar, asignamos un identificador (ID) al túnel, en este caso, hemos utilizado ID=0. El comando empleado para activar el túnel es "#interface tunnel 0."

##### 3.5.1.2. Paso 2: Configuración de Parámetros del Túnel:

A continuación, configuramos los siguientes parámetros del túnel:

•	Tunnel Source: Especificamos la fuente del túnel, que se refiere a la interfaz o dirección IPv4 desde la cual se originará el túnel.

•	Dirección IPv6 del Túnel: Asignamos una dirección IPv6 al túnel para identificarlo y encapsular los paquetes IPv6.

•	Tunnel Destination: Definimos la dirección IPv4 de destino del túnel, que corresponde al otro extremo del túnel en el router ISP_ESP.

•	Protocolo: Indicamos el protocolo ISATAP como el utilizado para este túnel.

Ejemplo de Configuración para el Router ISP_BOG:

interface tunnel 0 tunnel source [Dirección IPv4 de origen] tunnel mode ipv6ip isatap tunnel destination [Dirección IPv4 de destino] ipv6 address [Dirección IPv6 del túnel] 

Para el router ISP_BOG, la configuración del túnel quedaría de la siguiente manera:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/8f568958-4d27-41bc-bf0d-99f4c3c623c1)

Como se puede observar también se configura el protocolo EIGRP en este túnel.

Esta configuración permite que los paquetes IPv6 sean encapsulados en paquetes IPv4 y viajen a través del túnel desde ISP_BOG a ISP_ESP, facilitando así la comunicación IPv6 en nuestra red.

El uso de ISATAP en esta implementación es esencial para habilitar la coexistencia de IPv4 e IPv6 y garantizar la conectividad sin problemas de los dispositivos en nuestra red.

### 3.6. Enrutamiento para direcciones ipv6:

En el contexto de nuestro proyecto, se ha vuelto esencial implementar el enrutamiento IPv6, ya que es necesario direccionar de manera efectiva los paquetes hacia destinos específicos. En particular, en este laboratorio, se nos ha requerido redirigir los paquetes generados tanto en la red de Madrid como en la red de Bogotá hacia nuestros servidores. Este redireccionamiento se hace necesario debido a que los dispositivos en ambas redes requieren acceder a un sitio web alojado en los servidores. Para lograr este enrutamiento IPv6, utilizamos el comando "ipv6 route".

El Comando "ipv6 route" y su Funcionalidad:

El comando "ipv6 route" desempeña un papel fundamental en la configuración y gestión de rutas IPv6 en nuestros routers. Su función principal es especificar cómo los paquetes IPv6 deben ser enrutados dentro de la red. Este comando permite al administrador definir rutas específicas para los paquetes, indicando el camino que deben seguir para llegar a su destino final. Cada entrada creada con "ipv6 route" consta de dos partes clave:

1.	Dirección de destino IPv6: Esta dirección especifica la red o el host al que se desea llegar.
      
2.	Próximo salto (Next Hop): Esta es la dirección IPv6 del siguiente nodo en la ruta que se utilizará para reenviar los paquetes hacia su destino.
   
Ejemplo de Configuración con "ipv6 route":

Para nuestro escenario, configuramos las rutas de la siguiente manera:

ipv6 route [Dirección de Destino] [Próximo Salto]

Esto asegura que los paquetes generados en las redes de Madrid y Bogotá sean dirigidos correctamente hacia los servidores. Los dispositivos en ambas redes pueden acceder al sitio web alojado en los servidores, ya que el enrutamiento IPv6 les proporciona la guía necesaria para alcanzar su destino.

### 3.7. Verificación de las Rutas con "#show ipv6 routes":

Para verificar la correcta configuración de las rutas IPv6 en nuestros routers, utilizamos el comando "#show ipv6 routes". Este comando nos muestra una lista detallada de las rutas configuradas en el router y proporciona información crucial sobre las rutas, como la dirección de destino, la métrica y el próximo salto. Un ejemplo de cómo se visualiza esto en el router ISP_BOG se muestra a continuación:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/0401e7b6-46c8-48ca-bf9e-6941b024b7c3)

Este comando es fundamental para asegurarse de que las rutas estén configuradas correctamente y de que el enrutamiento IPv6 funcione sin problemas en nuestra red. De esta manera, garantizamos que los dispositivos en las redes de Madrid y Bogotá puedan acceder sin dificultades al recurso web hospedado en nuestros servidores.

### 3.8. Access list IPv6:

En la etapa actual de nuestro proyecto, hemos asegurado la disponibilidad de la página web alojada en nuestros servidores y hemos verificado que todos los dispositivos pueden acceder a ella sin dificultades utilizando el nombre de dominio "cadasa.net".

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/655f5feb-0523-494c-88e2-f24c725a5f38)

Ahora en el informe que requieren que ciertos dispositivos accedan a los servidores a través del puerto 80, mientras que otros deben hacerlo a través del puerto 443. En el caso de la red de Bogotá, específicamente, se ha determinado que los dispositivos PC1 y PC3 deben acceder a través del puerto 80, mientras que los demás deben utilizar el puerto 443.
Uso de Access List IPv6 (Lista de Control de Acceso IPv6):

Para implementar esta restricción y permitir el acceso diferenciado a los puertos, hemos empleado una herramienta clave llamada "Access List IPv6" o "Lista de Control de Acceso IPv6". Una Access List IPv6 es una lista de reglas que se utiliza para controlar el flujo de paquetes en una red IPv6. Cada regla define condiciones específicas que los paquetes deben cumplir para ser permitidos o denegados.
Configuración de Access List IPv6:

El proceso para lograr esta configuración implica varios pasos:

#### 3.8.1. Paso 1: Creación de la Access List IPv6:

Primero, creamos una Access List IPv6 utilizando el comando "#ipv6 access-list [nombre]". En nuestro caso, hemos nombrado la Access List como "HTTP-HTTPS."


#### 3.8.2. Paso 2: Definición de las Reglas de Acceso:

A continuación, definimos las reglas dentro de la Access List para restringir el acceso a ciertas redes a través de determinados puertos. Para el caso de PC1 y PC3 en la red de Bogotá, la configuración se vería de la siguiente manera:

#ipv6 access-list HTTP-HTTPS 

#deny tcp [Dirección de Red] any eq 443 

#permit tcp [Dirección de Red] any eq 80 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/70d3659d-8ed7-4d40-8ba4-042ce5d09912)

Esto significa que las redes con la dirección 2001:1200:A2:1::/64 no podrán acceder al puerto 443, pero se les permitirá el acceso al puerto 80.

Esta configuración permite una diferenciación clara en el acceso a los servidores, asegurando que los dispositivos PC1 y PC3 en la red de Bogotá puedan utilizar el puerto 80, mientras que otros dispositivos accedan a través del puerto 443. Las Access Lists IPv6 son una herramienta esencial para administrar y controlar el flujo de tráfico en una red IPv6, lo que garantiza una mayor seguridad y eficiencia en la distribución de recursos y servicios.

hemos detallado la configuración y verificación de un proyecto de redes denominado "Lab2AdminRedes". A lo largo del proyecto, hemos trabajado en la creación de una red IPv6, configuración de VLANs, asignación de direcciones IPv6 mediante DHCPv6 y asignación manual, enrutamiento EIGRP y EIGRPv6, implementación de túneles ISATAP para la coexistencia de IPv4 e IPv6, y control de acceso mediante listas de control de acceso IPv6 (Access Lists IPv6).

Para la asignación de direcciones IPv6, utilizamos el rango 2001:1200:A2::/64 y dividimos este rango en cinco subredes para su asignación a VLANs específicas.

Implementamos DHCPv6 en la red de Bogotá para asignar direcciones IPv6 de manera automática, mientras que en la red de España configuramos las direcciones IPv6 directamente en el router.

Configuramos enrutamiento EIGRP y EIGRPv6 para garantizar la conectividad en ambas redes y permitir la comunicación entre los dispositivos.

Establecimos túneles ISATAP para permitir que los paquetes IPv6 atraviesen una red IPv4, facilitando así la comunicación IPv6 en nuestra red.

Utilizamos Access Lists IPv6 para controlar el acceso a los servidores a través de diferentes puertos, permitiendo que algunos dispositivos accedan al puerto 80 y otros al puerto 443.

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

