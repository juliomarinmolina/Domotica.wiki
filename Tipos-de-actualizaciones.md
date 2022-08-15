# Actualziar Docker-compose.
Viene de [esta web](http://www.santiagocarlos.com/como-actualizar-docker-compose-a-la-ultima-version)



# Actualizar un contenedor:

Resumen de [este video](https://youtu.be/5mHkRI0zPr4)
## Por comandos:

## En Portainer:

## Desde Docker compose:

Te tienes que ir al directorio de ese stack, pq si no no va a encontrar el archivo de comfiguración:

`pi@raspberrypi:~ $ cd IOTstack/`

Y allí, ejecutar el comando de actualización:

`pi@raspberrypi:~/IOTstack $ docker-compose pull portainer-ce`
