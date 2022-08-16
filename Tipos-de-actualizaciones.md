# Actualziar Docker-compose.
Viene de [esta web](http://www.santiagocarlos.com/como-actualizar-docker-compose-a-la-ultima-version)
Antes de lo que viene en esa web vamos a hacer copia de seguridad, de almenos lo que llevamos hecho:


## Y yo he creado un stack nuevo centalitadomotica".
Pero como lo he creado con el portainer-ce que se había creado con el Stack anterior IOTStack, tenemos que ver donde guarda los datos de usurio el portainer-ce de IOTStack
tenmos que ir a:

`IOTstack/volumes/portainer-ce/data/compose/2/docker-compose.yml`

y nos copiamos su contenido:

`version: '3'`   
`services: 
 homeassistant:  
   container_name: homeassistant
    image: homeassistant/raspberrypi4-homeassistant:stable
    volumes:
      - /docker/homeassistant/config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: always
    privileged: true
    network_mode: host`

## Paramos docker-compose:
`pi@raspberrypi:~ $ cd IOTstack/`  
`pi@raspberrypi:~/IOTstack $ docker-compose down`  
`WARNING: Some networks were defined but are not used by any service: iotstack_nw_internal`  
`Stopping portainer-ce ... done`  
`Stopping pihole       ... done`  
`Removing portainer-ce ... done`  
`Removing nextcloud    ... done`  
`Removing mosquitto    ... done`  
`Removing openhab      ... done`  
`Removing nextcloud_db ... done`  
`Removing homer        ... done`  
`Removing influxdb     ... done`  
`Removing mariadb      ... done`  
`Removing grafana      ... done`  
`Removing pihole       ... done`  
`Removing network IOTstack_Net`  
`Removing network iotstack_default`  
`Removing network IOTstack_VPN`  
`Removing network IOTstack_NextCloud`  

Desintalamos la version de docker-compose
`sudo apt-get remove docker-compose`

el comando anterio parece no haber surtido efecto.
Pruebo con:

`sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-compose-plugin`

ahora sí,
y tb borro contenedores, imagenes.... con

`sudo rm -rf /var/lib/docker`     
`sudo rm -rf /var/lib/containerd`  
`sudo apt-get update`  
 
Y ya aqui, ir a [mi manual "Instalar Docker desde 0"](https://github.com/juliomarinmolina/Domotica/wiki/Instalacion-de-Docker-desde-0#instalar-docker)  


# Actualizar un contenedor:

Resumen de [este video](https://youtu.be/5mHkRI0zPr4)
## Por comandos:

## En Portainer:

## Desde Docker compose:

Te tienes que ir al directorio de ese stack, pq si no no va a encontrar el archivo de comfiguración:

`pi@raspberrypi:~ $ cd IOTstack/`

Y allí, ejecutar el comando de actualización:

`pi@raspberrypi:~/IOTstack $ docker-compose pull portainer-ce`

## De lo que se creó con IOTStack, guardo el archivo
`IOTstack/docker-compose.yml `

Quizás unca nos sirva, pero aquí queda:

_pi@raspberrypi:~ $ more IOTstack/docker-compose.yml 
version: '3.6'
services:
  grafana:
    container_name: grafana
    image: grafana/grafana
    restart: unless-stopped
    user: "0"
    ports:
    - "3000:3000"
    environment:
    - GF_PATHS_DATA=/var/lib/grafana
    - GF_PATHS_LOGS=/var/log/grafana
    volumes:
    - ./volumes/grafana/data:/var/lib/grafana
    - ./volumes/grafana/log:/var/log/grafana
    networks:
    - iotstack_nw

  homer:
    image: b4bz/homer:latest
    container_name: homer
    environment:
    - UID=1000
    - GID=1000
    volumes:
    - ./volumes/homer/assets:/www/assets
    ports:
    - "8881:8080"
    restart: unless-stopped
  mariadb:
    image: linuxserver/mariadb
    container_name: mariadb
    environment:
    - TZ=Etc/UTC
    - PUID=1000
    - PGID=1000
    - MYSQL_ROOT_PASSWORD=IOtSt4ckToorMariaDb
    - MYSQL_DATABASE=default
    - MYSQL_USER=mariadbuser
    - MYSQL_PASSWORD=IOtSt4ckmariaDbPw
    volumes:
    - ./volumes/mariadb/config:/config
    ports:
    - "3306:3306"
    restart: unless-stopped
    networks:
    - iotstack_nw
  influxdb:
    container_name: influxdb
    image: "influxdb:latest"
    restart: unless-stopped
    ports:
    - "8086:8086"
    environment:
    - INFLUXDB_HTTP_FLUX_ENABLED=false
    - INFLUXDB_REPORTING_DISABLED=false
    - INFLUXDB_HTTP_AUTH_ENABLED=false
    - INFLUX_USERNAME=dba
    - INFLUX_PASSWORD=supremo
    - INFLUXDB_UDP_ENABLED=false
    - INFLUXDB_UDP_BIND_ADDRESS=0.0.0.0:8086
    - INFLUXDB_UDP_DATABASE=udp
    volumes:
    - ./volumes/influxdb/data:/var/lib/influxdb
    - ./backups/influxdb/db:/var/lib/influxdb/backup
    networks:
    - iotstack_nw

  mosquitto:
    container_name: mosquitto
    image: eclipse-mosquitto
    restart: unless-stopped
    user: "1883"
    ports:
    - "1883:1883"
    volumes:
    - ./volumes/mosquitto/data:/mosquitto/data
    - ./volumes/mosquitto/log:/mosquitto/log
    - ./volumes/mosquitto/pwfile:/mosquitto/pwfile
    - ./services/mosquitto/mosquitto.conf:/mosquitto/config/mosquitto.conf
    - ./services/mosquitto/filter.acl:/mosquitto/config/filter.acl
    networks:
    - iotstack_nw
  nextcloud:
    image: nextcloud
    container_name: nextcloud
    ports:
    - "9321:80"
    volumes:
    - ./volumes/nextcloud/html:/var/www/html:rw
    restart: unless-stopped
    depends_on:
    - nextcloud_db
    links:
    - nextcloud_db
    networks:
    - iotstack_nw
    - nextcloud_internal
    environment:
    - MYSQL_HOST=nextcloud_db
    - MYSQL_PASSWORD=IOtSt4ckmySqlDbPw
    - MYSQL_DATABASE=nextcloud
    - MYSQL_USER=nextcloud

  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
    - "8089:80/tcp"
    - "53:53/tcp"
    - "53:53/udp"
    - "67:67/udp"
    environment:
    - WEBPASSWORD=IOtSt4ckP1Hol3
    - INTERFACE=eth0
    volumes:
    - ./volumes/pihole/etc-pihole/:/etc/pihole/
    - ./volumes/pihole/etc-dnsmasq.d/:/etc/dnsmasq.d/
    dns:
    - 127.0.0.1
    - 1.1.1.1
    cap_add:
    - NET_ADMIN
    restart: unless-stopped
    networks:
    - iotstack_nw
    - vpn_nw

# Recommended but not required (DHCP needs NET_ADMIN)
#   https://github.com/pi-hole/docker-pi-hole#note-on-capabilities
  portainer-ce:
    container_name: portainer-ce
    image: portainer/portainer-ce
    restart: unless-stopped
    ports:
    - "8000:8000"
    - "9000:9000"
    volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - ./volumes/portainer-ce/data:/data
  openhab:
    image: "openhab/openhab:latest"
    container_name: openhab
    restart: unless-stopped
    network_mode: host
    ports:
    - "4050:4050"
    - "4051:4051"
    volumes:
    - "/etc/localtime:/etc/localtime:ro"
    - "/etc/timezone:/etc/timezone:ro"
    - "./volumes/openhab/addons:/openhab/addons"
    - "./volumes/openhab/conf:/openhab/conf"
    - "./volumes/openhab/userdata:/openhab/userdata"
    environment:
    - OPENHAB_HTTP_PORT=4050
    - OPENHAB_HTTPS_PORT=4051
    - EXTRA_JAVA_OPTS=-Duser.timezone=Etc/UTC"
  nextcloud_db:
    image: linuxserver/mariadb
    container_name: nextcloud_db
    volumes:
    - ./volumes/nextcloud/db:/config
    environment:
    - MYSQL_ROOT_PASSWORD=IOtSt4ckToorMySqlDb
    - MYSQL_PASSWORD=IOtSt4ckmySqlDbPw
    - MYSQL_DATABASE=nextcloud
    - MYSQL_USER=nextcloud
    restart: unless-stopped
    networks:
    - nextcloud_internal

networks:
  iotstack_nw: # Exposed by your host.
    # external: true
    name: IOTstack_Net
    driver: bridge
    ipam:
      driver: default
      config:
      - subnet: 10.77.60.0/24
        # - gateway: 10.77.60.1

  iotstack_nw_internal: # For interservice communication. No access to outside
    name: IOTstack_Net_Internal
    driver: bridge
    internal: true
    ipam:
      driver: default
      config:
      - subnet: 10.77.76.0/24
        # - gateway: 10.77.76.1
  vpn_nw: # Network specifically for VPN
    name: IOTstack_VPN
    driver: bridge
    ipam:
      driver: default
      config:
      - subnet: 10.77.88.0/24
        # - gateway: 192.18.200.1

  nextcloud_internal: # Network for NextCloud service
    name: IOTstack_NextCloud
    driver: bridge
    internal: true

  # default:
  #   external: true
  #   name: iotstack_nw

  # hosts_nw:
  #   driver: hosts
_
