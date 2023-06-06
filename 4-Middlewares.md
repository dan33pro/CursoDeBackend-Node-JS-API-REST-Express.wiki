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

## Manejo de errores con Boom

1. Comenzamos instalando el paquete:
```npm
npm i @hapi/boom
```

2. La importamos en cada archivo `.service` que lo necesite:
```js
const boom = require('@hapi/boom');
```

3. Para cada método que pueda mandar un error deberíamos implementar este paquete, ya que nos permite manejar los errores con middlewares y un buen status code, naturalmente podríamos hacerlo de forma tradicional pero acabaríamos repitiendo lienas de codigo innecesarias. Un ejemplo de su uso podría ser en `products.service.js`:
```js
async findOne(id) {
  const product = this.products.find((product) => product.id == id);
  if ( product.isBlock ) {
    throw boom.conflict('product is block');
  }
  if ( product ) {
    return product;
  }
  throw boom.notFound('product not found');
}
```
4. Para nuestro middleware podríamos agregar el siguiente en nuestro `error.hendler.js`:
```js
function boomErrorHandler(err, req, res, next) {
    if ( err.isBoom ) {
        const { output } = err;
        res.status(output.statusCode).json(output.payload);
    }
    next(err);
}
``` 

> No olvides exportarlo y agregarlo en el lugar correcto en nuestro `index.js` de la raíz.

```js
app.use(logErrors);
app.use(boomErrorHandler);
app.use(errorHandler);
```
5. Recuerda que para los métodos que representan una petición en cada `.router` donde podamos devolver un error, debemos agregar el argumento `next` y usarlo junto con `trycatch`.

## Validación de datos con Joi

1. Instalamos la librería Joi  que nos facilitara la validación de datos.
```npm
npm i joi
```

2. Ahora vamos a crear un Schema para algun objeto que necesitemos, en el caso de un e-commerce un producto, para esto creamos un directorio en la raíz con nombre `schemas` y un archivo dentro `product.schema.js`:

```js
const Joi = require('joi');

const id = Joi.string().uuid();
const name = Joi.string().min(3).max(15);
const price = Joi.number().integer().min(10);
const description = Joi.string().min(20).max(500);
const image = Joi.string().uri();
const categoryID = Joi.number().integer().min(1).max(20);

const createProductSchema = Joi.object({
    name: name.required(),
    description: description.required(),
    price: price.required(),
    image: image.required(),
    categoryID: categoryID.required(),
});

const updateProductSchema = Joi.object({
    name: name,
    description: description,
    price: price,
    image: image,
    categoryID: categoryID,
});

const getProductSchema = Joi.object({
    id: id.required(),
});

module.exports = { createProductSchema, updateProductSchema, getProductSchema };
``` 

Es recomendable separar los atributos antes para poder reusarlos donde sean requeridos o no, y para nuestro `get` aunque es solo un atributo para el objeto también recomendable dejarlo de esta forma.

3. También debemos crear un `middleware` para esta tarea de validación, para esto creamos un archivo en nuestro directorio `middlewares` con nombre `validator.handler.js`, este **middleware** sera dinámico, así que no recibirá los parámetros convencionales directamente sino que usara un closure para esto:

```js
const boom = require('@hapi/boom');

function validatorHandler(schema, property) {
    return (req, res, next) => {
        const data = req[property];
        const { error } = schema.validate(data);
        if ( error ) {
            next(boom.badRequest(error));
        }
        next();
    };
}

module.exports = validatorHandler;
```

En este caso nuestro `validatorHandler` recibe el `schema` y `property` el primero para saber cuales son los criterios de validación y el segundo para saber de donde obtener la información, ya que está varía de lugar dependiendo el tipo de petición http, puede venir en body, en params, query, etc.  

Una opción que tenemos es mandar todos los errores en conjunto si hay más de uno en nuestra validación, para esto pasamos un objeto con la propiedad `abortEarly` en `false` como parametro en nuestro `schema.validate`

```js
const boom = require('@hapi/boom');

function validatorHandler(schema, property) {
    return (req, res, next) => {
        const data = req[property];
        const { error } = schema.validate(data, { abortEarly: false });
        if ( error ) {
            next(boom.badRequest(error));
        }
        next();
    };
}

module.exports = validatorHandler;
```

4. En el caso de los otros middlewares que se podían usar desde nuestro `index.js` principal, en este al tener que pasar nuestro `schema` y nuestra `property`, lo tenemos que usar desde nuestro `.router.js` donde en se implementa en cada path dependiendo la necesidad, ejemplo:

```js
router.post(
  '/',
  validatorHandler(createProductSchema, 'body'),
  async (req, res) => {
    const body = req.body;
    const respuesta = await service.create(body);
    res.status(201).json(respuesta);
  }
);

router.put(
  '/:id',
  validatorHandler(getProductSchema, 'params'),
  validatorHandler(updateProductSchema, 'body'),
  async (req, res, next) => {
    try {
      const { id } = req.params;
      const body = req.body;
      const product = await service.update(id, body);

      res.json({
        message: 'update',
        data: product,
      });
    } catch (error) {
      next(error);
    }
  }
);
```
> Note que se puede usar más de uno.

## Middlewares populares en Express.js

A continuación te compartiré una lista de los middlewares más populares en Express.

- **CORS**: Middleware para habilitar CORS (Cross-origin resource sharing) en nuestras rutas o aplicación. [consulte aquí](http://expressjs.com/en/resources/middleware/cors.html)
- **Morgan**: Un logger de solicitudes HTTP para Node.js. [consulte aquí](http://expressjs.com/en/resources/middleware/morgan.html)
- **Helmet**: Helmet nos ayuda a proteger nuestras aplicaciones Express configurando varios encabezados HTTP. ¡No es a prueba de balas de plata, pero puede ayudar! [consulte aquí](https://github.com/helmetjs/helmet)
- **Express Debug**: Nos permite hacer debugging de nuestras aplicaciones en Express mediante el uso de un toolbar en la pagina cuando las estamos desarrollando. [consulte aquí](https://github.com/devoidfury/express-debug)
- **Express Slash**: Este middleware nos permite evitar preocuparnos por escribir las rutas con o sin slash al final de ellas. [consulte aquí](Este middleware nos permite evitar preocuparnos por escribir las rutas con o sin slash al final de ellas.)
- **Passport**: Passport es un middleware que nos permite establecer diferentes estrategias de autenticación a nuestras aplicaciones. [consulte aquí](https://github.com/jaredhanson/passport)

> Si quieres descubrir más puedes [consultar aquí](http://expressjs.com/en/resources/middleware.html)

Recordatorio, revisar como usar `Swagger` para documentar EndPoints