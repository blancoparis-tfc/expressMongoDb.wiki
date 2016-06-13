# Operaciones básicas.

##Arrancar la shell:

Ejecutamos el comando mongo.

```
mongo
```

Al arrancar la shel le podemos indicar la BD, a la que ir.
```
mongo <BD>
```
## Cerrar la shell (exit).

Simplemente, tenemos que ejecutar el comando **exit**

```
>exit
```

## Saber a que B.D estamos conectados (db)
Simplemente tenemos que ejecutar el comando **db**
```
>db
``` 
Nos devuelve
```
test
```

### ¿Que BD tenemos creadas?

La idea es recupera todas las B.D que tenemos.
```
>show dbs
```
Resultado
```
local  0.000GB
```
> Como podemos ver, la BD, no esta creada, esto quiere decir que conectar, no quiere decir que este creada.

### ¿Como cambiar de BD? (use)
Este comnado sirve para cambiar de BD.

**use** <_bd_>

```
>use test
```
### ¿Como ver las colecciones creadas?
Este comando nos dice las colecciones creadas.
```
show collections
```
> Si no existe la BD, no nos muestra nada.

### ¿Como eliminar un colección?

Usaremos el comando **drop**, o si solo queremos eliminar los datos **remove({})** 

### ¿Como borrar una bd?

```
db.dropDatabase()
```
### ¿Como crear una BD?
En este caso es facil simplemente, tenemos que crear una colección.

```
db.usuario.insert( { nombre : "David" } )
```

### ¿Consultar los datos de una colección?
```
db.usuario.find()
```
En plan bonito
```
db.usuario.find().pretty()
```
# Referencias:

Para realizar este resumen me he apollado en el siguiente articulo (http://www.mongodbspain.com/es/2014/10/15/first-steps-with-mongodb/)