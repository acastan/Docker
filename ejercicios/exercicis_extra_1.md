## 1

Els instituto no te ha dado permisos para instalar programas en tu ordenador. ¿Cómo podrías utilizar un contenedor Docker para ejecutar con la herramienta *Nmap* un análisis de los puertos abiertos del ordenador de tu compañero?


---


## 2

Este contenedor simula en tu equipo las pantallas de ordenador que ves en la películas de hackers y de informática. Pruébalo.

    docker run -it --name hacker sixeyed/hollywood

Extrae del contenedor o de la imagen el fichero ejecutable *hollywood* para poderlo ejecutar en tu anfitrión. Mira en tu chuleta de comandos qué comandos sobre imágenes y qué comandos sobre contenedores te pueden servir.


---


## 3

Para administrar contenedores gráficamente des de un navegador puedes instalar *Portainer*, que es un contenedor con una aplicación web que se accede navegando por <https://localhost:9443> :

    $ sudo docker volume create portainer_data

    $ sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always \
         -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data \
         portainer/portainer-ce:latest

    $ sudo docker ps

Entrega captura de pantalla de un navegador accediendo a *Portainer* y la explicación de cada unos de los parámetros del `docker run` que has ejecutado.


---


## 4

Explica qué hace el comando `docker scout cves <imagen>`

Haz una prueba de dicho comando con una imagen, por ejemplo una imagen antigua de Python o PHP basada en Debian. Entrega captura de la salida.

Haz la misma prueba con la misma imagen de Python o PHP pero basada en Alpine. Entrega captura de la salida.

¿Qué ves en la diferencia de salida del comando `docker images` o `docker image ls` entre las dos imágenes?

¿Qué deduces de la diferencia de salida del comando `docker scout` entre las dos imágenes?


---


## 5

¿Cuál es la red por defecto? ¿Qué IPs han recibido los contenedores que se han ejecutado en tu red por defecto? ¿Con qué comando lo has encontrado?


---


## 6

Limpia tu sistema de redes Docker, volúmenes Docker, imágenes y contenedores. Escribe todos los comandos utilizados.


---


## 7

Haz los ejercicios de comandos Docker que aparecen en <https://kodekloud.com/free-labs/docker/docker-basic-commands> . Entrega las respuestas y los comandos utilizados.


---


## 8

Haz los ejercicios de comandos `docker run` que aparecen en <https://kodekloud.com/free-labs/docker/docker-run> .  Entrega las respuestas y los comandos utilizados.


---


## 9

Haz los ejercicios de almacenamiento Docker que aparecen en <https://kodekloud.com/free-labs/docker/docker-storage> . Entrega las respuestas y los comandos utilizados.


---


## 10

Haz los ejercicios de redes Docker que aparecen en <https://kodekloud.com/free-labs/docker/docker-network> . Entrega las respuestas y los comandos utilizados.
