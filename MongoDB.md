Welcome to the consulta1bim-ByronCast09 wiki!
# MongoDB 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/MongoDB_Logo.svg/2560px-MongoDB_Logo.svg.png)
## Conceptos
### Es una base de datos de documentos que se caracteriza por código abierto, está en la clasificación de base de datos NoSQL ya que no sigue la estructura de la relacional. Hace uso de los formatos Json con esquemas dinámicos, no requiere un esquema predefinido antes de añadir datos. Están disponibles para sistemas como Windows, Linux, Os X y Solaris por su código abierto.
![](https://www.pragimtech.com/blog/contribute/article_images/2220211210231003/sql-vs-nosql.jpg)
## Características de MongoDB
* Se puede hacer búsqueda por campos, rangos y expresiones regulares.
![](https://miro.medium.com/v2/resize:fit:1400/1*VRDC_xfCwjalGWIasefKxw.png)
* Cualquier campo documentado puede ser indexado y añadir múltiples índices secundarios.
* Replicación de datos.
* Tiene la capacidad de ejecutarse de manera simultánea en múltiples servidores
* Puede ser utilizado también como un sistema de archivos.
* Tiene la capacidad de realizar consultas utilizando JavaScript, haciendo que estas sean enviadas directamente a la base de datos para ser ejecutadas.
# Comandos para instalación Linux
* curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
* apt-key list
* echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
* sudo apt update
* sudo apt install mongodb-org
## Iniciar el servicio de MongoDB
* sudo systemctl start mongod.service
* sudo systemctl status mongod
* sudo systemctl enable mongod
* mongo --eval 'db.runCommand({ connectionStatus: 1 })'
## Bibliografía
* Drake, M. (2020, septiembre 11). Cómo instalar MongoDB en Ubuntu 20.04. Digitalocean.com; DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04-es

* Robledano, A. (2019, octubre 28). Qué es MongoDB. Openwebinars.net. https://openwebinars.net/blog/que-es-mongodb/