## ¿Qué son los Middlewares?
Un middleware es un bloque de código que se ejecuta entre la petición que hace el usuario (request) hasta que la petición llega al servidor.

Checa la [documentación de Express.js](https://expressjs.com/en/guide/writing-middleware.html) para entender cómo escribir middlewares, qué son y [qué casos de uso](https://expressjs.com/en/guide/using-middleware.html) le puedes dar en tus apps como:

- Middleware a nivel de aplicación
- Middleware a nivel de direccionamiento (routers)
- Middleware para manejo de errores
- Middlewares incorporados
- Middleware de terceros

### Ejemplos

1. Uno de los más comunes
```js
function (req, res, next) {
    if (something) {
        res.send('end');
    } else {
        next();
    }
}
```
2. Middleware de tipo error
```js
function (error, req, res, next) {
    if (error) {
        res.status(500).json({error});
    } else {
        next();
    }
}
```

### Casos de uso

- Funcionar como pipes
- validar datos
- Capturar errores
- Validar permisos
- Controlar accesos

## Middleware para HttpErrors

