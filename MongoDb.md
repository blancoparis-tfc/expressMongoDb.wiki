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
sudo apt-get install -y mongodb-org
```

Fijar la versión:

```
echo "mongodb-org hold" | sudo dpkg --set-selections
echo "mongodb-org-server hold" | sudo dpkg --set-selections
echo "mongodb-org-shell hold" | sudo dpkg --set-selections
echo "mongodb-org-mongos hold" | sudo dpkg --set-selections
echo "mongodb-org-tools hold" | sudo dpkg --set-selections
```


> La información la he sacado de la siguiente URL:(https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
