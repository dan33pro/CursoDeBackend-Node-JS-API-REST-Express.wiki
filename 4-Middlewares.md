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

Primero vamos a crear en la raíz un directorio `middlewares` con un archivo `error.handler.js` que va a tener dos **middlewares** uno para el log de los errores y otro para darle formato y devolverlo al cliente, en ambos casos son de tipo error.

1. Agregamos los `middlewares` al archivo recién creado y exportamos:

```js
function logErrors ( err, req, res, next ) {
    console.error(err);
    next(err);
}

function errorHandler( err, req, res, next ) {
    res.status(500).json({
        message: err.message,
        stack: err.stack,
    });
}

module.exports = { logErrors, errorHandler };
```

> Es importante agregar el **error** dentro del `next()` para que se mande a un middleware de tipo error

Por ahora estamos incurriendo en una mala practica el status code, pero eso lo solucionaremos luego.

2. Ahora en nuestro `index.js` con la instancia de nuestra app, vamos a agregar el uso de estos dos middlewares, antes del `app.listen()`:

```js
app.use(logErrors);
app.use(errorHandler);
```

> El orden de ejecución de los `middlewares` es muy importante ya que pueden estancar la ejecución de otros

3. Recuerde que para cada router sera necesario ver que peticiones pueden arrojar un error para manejarlas con el try catch correspondiente, para estas las funciones anónimas deben recibir el argumento `next` que usaríamos en caso de capturar un error, ejemplo:
```js
router.get('/', async (req, res, next) => {
  try {
    const { size } = req.query;
    const numSize = parseInt(size);
    if (numSize) {
      res.json(await service.findWithSize(numSize));
    } else {
      res.json(await service.find());
    }
  } catch (error) {
    next(error);
  }
});
```