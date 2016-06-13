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