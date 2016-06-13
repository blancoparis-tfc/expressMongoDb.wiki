#Al iniciar la shell no sale un error **transparent_hugepage**

El aviso, es que mongodb, se lleva mal con el sistema de gestion de paginas grandes (THP) de linus.

##Error

Al abrir la consola nos sale el siguiente error:
```
Server has startup warnings: 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 

```
## Solución:

Esta solución la hemos aplicado en un ubuntu 15, y la documentación oficial de mongodb.

### 1) Creación del init.d

Tenemos que crear el siguiente script (/etc/init.d/disable-transparent-hugepages):

```
sudo nano /etc/init.d/disable-transparent-hugepages
```

```
#!/bin/sh
### BEGIN INIT INFO
# Provides:          disable-transparent-hugepages
# Required-Start:    $local_fs
# Required-Stop:
# X-Start-Before:    mongod mongodb-mms-automation-agent
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Disable Linux transparent huge pages
# Description:       Disable Linux transparent huge pages, to improve
#                    database performance.
### END INIT INFO

case $1 in
  start)
    if [ -d /sys/kernel/mm/transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/transparent_hugepage
    elif [ -d /sys/kernel/mm/redhat_transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/redhat_transparent_hugepage
    else
      return 0
    fi

    echo 'never' > ${thp_path}/enabled
    echo 'never' > ${thp_path}/defrag

    unset thp_path
    ;;
esac
```
### 2) Ponemos los permisos

```
sudo chmod 755 /etc/init.d/disable-transparent-hugepages
```
### 3) Configuramos el script en el inicio de la aplicación

Este comando es para debian/ubuntu:
```
sudo update-rc.d disable-transparent-hugepages defaults
``` 
> En la documentación de mongodb, explica como hacerlo con los diferentes sistemas linux.
### 4) Validamos:
```
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag
```
Y se espera algo asi:
```
always madvise [never]
```
##Referencias:

En la documentación oficial nos dan la siguiente solución (https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/#transparent-huge-pages-thp-settings).