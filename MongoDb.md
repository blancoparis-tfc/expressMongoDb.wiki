# Instalarlo en una versión de ubuntu

Para configurar el paquete de mongoDb
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
```
Creamos el fichero:/etc/apt/sources.list.d/mongodb-org-3.2.list

```
sudo echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list

```

Actualizamos los paquetes
```
sudo apt-get update
```
Instalamos la versión de mongo db.
```
sudo apt-get install -y --allow-unauthenticated mongodb-org
```

Configuramos el servicio
```
sudo nano /etc/systemd/system/mongodb.service
```

Ponemos el siguiente contenido:
```
[Unit]
Description=High-performance, schema-free document-oriented database
After=network.target

[Service]
User=mongodb
ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

[Install]
WantedBy=multi-user.target
```
Arranamos el servicio

```
sudo systemctl start mongodb
```
Vemos su status
```
sudo systemctl status mongodb
```

Commando para arrancar
```
sudo systemctl  stop mongodb
sudo systemctl  start mongodb
```

> La información la he sacado de la siguiente URL:(https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
> Mirar los datos (https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04)
