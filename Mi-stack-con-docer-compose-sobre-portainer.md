
Para node-red hemos necesitado:

`sudo chown 1000:1000 -R /docker/nodered/data` 

Este comando viene de [aquí](https://nodered.org/docs/getting-started/docker#using-a-host-directory-for-persistence-bind-mount) (Sección: "Using a Host Directory for Persistence (Bind Mount)") recomendado por uno los cometarios del vídeo DomoticaSolar [Instalar Software Gestión Domótica y Solar. Más Fácil imposible!!](https://www.youtube.com/watch?v=qINfRMpXOVQ)

Pero no se si esto hace falta realmente, pq al final hemos optado por pasar a la versión 2.2.3 en vez de la latest que es de la 3.

### Archivo de desarrollo
version: '3'  
services:
 homeassistant:  
   container_name: homeassistant
   image: homeassistant/raspberrypi4-homeassistant:stable
   volumes:
      - /docker/homeassistant/config:/config
      - /etc/localtime:/etc/localtime:ro
   restart: always
   privileged: true
   network_mode: host
 
#services:
 node-red:
   container_name: nodered
   image: nodered/node-red:2.2.3 #investigar qué implica esta tag
   volumes:
      - /docker/nodered/data:/data
   restart: always
   ports:
     - 1880:1880
   network_mode: host
 
 grafana:
   container_name: grafana  
   image: grafana/grafana
   volumes:
      - /docker/grafana/var/lib/grafana:/var/lib/grafana
   restart: always
   ports:
     - 3000:3000/tcp
   user: "1000"
   dns: 172.17..0.1

# Sugieren en la web de nodered, no se si será necesario. Investigar.
#      networks: