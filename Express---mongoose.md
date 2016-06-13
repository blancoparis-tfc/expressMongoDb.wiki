La idea, es crear el mongodb.
#Depedencias:

Ahora vamos a ver las dependencias que vamos a necesitar.

## body-parser
Ejecutamos el siguiente comando.
```
npm install body-parser
```

## method-override

Ejecutamos el siguiente comando.
```
npm install method-override
```

## PackageJson
Aqui podemos ver la configuración de librerias:

```json
{
  "name": "dbp",
  "version": "1.0.0",
  "description": "Ejemplo de creación de un proyecto express",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/blancoparis-tfc/expressHolaMundo.git"
  },
  "author": "David Blanco París",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/blancoparis-tfc/expressHolaMundo/issues"
  },
  "homepage": "https://github.com/blancoparis-tfc/expressHolaMundo#readme",
  "dependencies": {
    "express": "^4.13.4",
    "body-parser":"^1.15.1",
    "method-override":"^2.3.6",
    "mongoose":"^4.5.0" 
  }
}
```