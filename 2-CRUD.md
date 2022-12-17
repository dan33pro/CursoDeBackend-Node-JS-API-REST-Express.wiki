## ¿Qué es una RESTful API?

**REST: Representational State Transfer**
Es una convección que se refiere a servicios web por protocolo HTTP

### Métodos:

- **Get**: Obtener
- **Put**: Modificar/Actualizar
- **Patch**: Modificar/Actualizar
- **Post**: Crear
- **Delete**: Eliminar

#### Patch

El método de solicitud HTTP PATCH aplica modificaciones parciales a un recurso.

**PATCH** es algo análogo al concepto de “actualización” que se encuentra en [CRUD](https://developer.mozilla.org/en-US/docs/Glossary/CRUD), Una solicitud se considera un conjunto de instrucciones sobre cómo modificar un recurso. Contrasta esto con [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT); que es una representación completa de un recurso. 

**PATCH**
 no es necesariamente idempotente, aunque puede serlo. Contrasta esto con [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT); que siempre es idempotente.

> La palabra “idempotente” significa que cualquier número de solicitudes repetidas e idénticas dejará el recurso en el mismo estado.

Por ejemplo, si un campo de contador de incremento automático es una parte integral del recurso, entonces un [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT) lo sobrescribirá naturalmente (ya que sobrescribe todo), pero no necesariamente para **PATCH**

PATCH (como [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST)) puede tener efectos secundarios sobre otros recursos.

### Convención

|  Method |  /products |  /products/{id} |
| ------------ | ------------ | ------------ |
|  **GET** |  Get list |  Get |
|  **PUT** |  *Replace* |  Update/Replace |
|  **PATCH** |  No Apply |  Update |
|  **POST** |  Create |  No Apply |
|  **DELETE** |  *Delete* |  Delete |

## GET: recibir parámetros

Cuando hacemos una petición GET, deberíamos tener una entidad y luego un id si es necesario, también podemos establecer relaciones en los **endpoints**, unos ejemplos de estos:

- api.example.com/tasks/{id}/
- api.example.com/people/{id}/
- api.example.com/users/{id}/tasks/

> Por convención las entidades deben ser en plural

### Código Endpoints

Para ejemplificar quememos dos arrays, `products` y `categories`:

```js
let products = [
  {
    id: 1,
    name: 'Tablet',
    price: 200,
    categoryID: 1,
  },
  {
    id: 2,
    name: 'TV',
    price: 400,
    categoryID: 1,
  },
  {
    id: 3,
    name: 'Cama',
    price: 100,
    categoryID: 3,
  },
];

let categories = [
  {
    id: 1,
    name: 'Tecnología',
  },
  {
    id: 2,
    name: 'Exteriores',
  },
  {
    id: 3,
    name: 'Muebles',
  },
];
```

Como endpoints podríamos tener: 

- Todos los elementos:
```js
app.get('/products', (req, res) => {
  res.json(products);
});

app.get('/categories', (req, res) => {
  res.json(categories);
});
```

- Un elemento:
```js
app.get('/products/:id', (req, res) => {
  const { id } = req.params;
  const product = products.filter((product) => product.id == id);
  res.json(product);
});

app.get('/categories/:id', (req, res) => {
  const { id } = req.params;
  const category = categories.filter((category) => category.id == id);
  res.json(category);
});
```

- Todos los productos de una categoría:
```js
app.get('/categories/:id/products', (req, res) => {
  const categoryID = req.params.id;
  const productsRes = products.filter((product) => product.categoryID == categoryID);
  res.json(productsRes);
});
```

- Los productos de una categoría con un nombre en específico:
```js
app.get('/categories/:categoryId/products/:productName', (req, res) => {
  const { categoryId, productName } = req.params;
  const productsRes = products.filter(
    (product) => product.categoryID == categoryId && product.name == productName
  );
  res.json(productsRes);
});
```

## GET: parámetros query

Este tipo de parámetros son opcionales y se usan principalmente para filtrar ó paginar, unos ejemplos serían:

- api.example.com/products?page=1
- api.example.com/products?limit=10&offset=0
- api.example.com/products?region=USA
- api.example.com/products? Region=USA&brand=XYZ

### Ejemplos

1. Supongamos que para nuestro endpoint `/products` nos interesa devolver todos los productos o solo algunos, nuestro parámetro opcional sería `size` y se implementaría de forma similar a:

```js
app.get('/products', (req, res) => {
  const { size } = req.query;
  if ( parseInt(size) ) {
    const productsR = products.slice(0, parseInt(size));
    res.json(productsR);
  } else {
    res.json(products);
  }
});
``` 

2. Ahora para ejemplificar quememos una lista de usuarios, lo haremos usando una dependencia `faker-js/faker` de la siguiente forma:

```js
const { faker } = require('@faker-js/faker');
let users = [];
for (let i = 0; i < 20; i++) {
  users.push({
    id: i,
    name: faker.name.firstName(),
    phone: faker.phone.number(),
  });
}
```

Y en nuestro endpoint `users` nos interesa tener los query params `limit` y `offset` que trabajaremos más adelante cuando estemos haciendo paginación, por ahora, nuestro ejemplo podría ser:

```js
app.get('/users', (req, res) => {
  const { limit, offset } = req.query;
  if ( limit && offset ) {
    const usersR = [];
    const nuLimit = parseInt(limit);
    const numOffset = parseInt(offset);
    if ( (nuLimit + numOffset) - 1 < users.length ) {
      for ( let i = offset; i < nuLimit + numOffset; i++ ) {
        usersR.push(users[i]);
      }
    }
    res.json(usersR);
  } else {
    res.json(users);
  }
});
```

> Podríamos hacerlo con `slice()` y obtener el mismo resultado.

### Recordatorios

Los endpoints específicos deben ir antes de los que son dinámicos, esto para evitar problemas, ejemplo: 

```js
app.get('/products/filter', (req, res) => {
  res.send('Yo soy un filter');
});

app.get('/products/:id', (req, res) => {
  const { id } = req.params;
  const product = products.filter((product) => product.id == id);
  res.json(product);
});
```

> Si pusiéramos el endpoint `/products/filter`despues sería tomado como **id**.

## Separación de responsabilidades con express.Router

Uno de los conceptos necesarios para que nuestros proyectos sean escalables es la separación de responsabilidades, para poder seguir este patrón, vamos a crear una carpeta `routes` en ella vamos a crear un archivo `entidad.router.js` por cada entidad que tengamos y un archivo `index.js` que sera nuestro controlador.

- products.router.js
- categories.router.js
- users.router.js
- index.js

1. En `products.router.js` quedaría de la siguiente forma:

```js
const express = require('express');
const { faker } = require('@faker-js/faker');

const router = express.Router();

// Quemando productos
let products = [];
for (let i = 0; i < 200; i++) {
  products.push({
    id: i,
    name: faker.commerce.productName(),
    description: faker.commerce.productDescription(),
    price: faker.commerce.price(),
    image: faker.image.imageUrl(),
    categoryID: Math.trunc(Math.random() * 19),
  });
}

router.get('/', (req, res) => {
  const { size } = req.query;
  if (parseInt(size)) {
    const productsR = products.slice(0, parseInt(size));
    res.json(productsR);
  } else {
    res.json(products);
  }
});

router.get('/filter', (req, res) => {
  res.send('Yo soy un filter');
});

router.get('/:id', (req, res) => {
  const { id } = req.params;
  const product = products.filter((product) => product.id == id);
  res.json(product);
});

module.exports = { router, products };
```

> No debería exportarse **products** pero lo necesitamos en `categories` así que para ejemplificar lo haremos así.

2.  Para `categories.router.js` quedaría:

```js
const express = require('express');
const { faker } = require('@faker-js/faker');
const products = require('./products.router').products;

const router = express.Router();

// Quemando categorias
let categories = [];
for ( let i = 0; i < 20; i++ ) {
  categories.push({
    id: i,
    name: faker.commerce.department(),
  })
}

router.get('/', (req, res) => {
  res.json(categories);
});

router.get('/:id', (req, res) => {
  const { id } = req.params;
  const category = categories.filter((category) => category.id == id);
  res.json(category);
});

router.get('/:id/products', (req, res) => {
  const categoryID = req.params.id;
  const productsRes = products.filter(
    (product) => product.categoryID == categoryID
  );
  res.json(productsRes);
});

router.get('/:categoryId/products/:productName', (req, res) => {
  const { categoryId, productName } = req.params;
  const productsRes = products.filter(
    (product) => product.categoryID == categoryId && product.name == productName
  );
  res.json(productsRes);
});

module.exports = router;
```

3. En `users.router.js` pondríamos:

```js
const express = require('express');
const { faker } = require('@faker-js/faker');

const router = express.Router();

// Quemando usuarios
let users = [];
for (let i = 0; i < 20; i++) {
  users.push({
    id: i,
    name: faker.name.firstName(),
    phone: faker.phone.number(),
  });
}

router.get('/', (req, res) => {
  const { limit, offset } = req.query;
  if ( limit && offset ) {
    const usersR = [];
    const nuLimit = parseInt(limit);
    const numOffset = parseInt(offset);
    if ( (nuLimit + numOffset) - 1 < users.length ) {
      for ( let i = offset; i < nuLimit + numOffset; i++ ) {
        usersR.push(users[i]);
      }
    }
    res.json(usersR);
  } else {
    res.json(users);
  }
});

module.exports = router;
```

4. Y en nuestro `routes/index.js` nuestro controlador:

```js
const productsRouter = require('./products.router').router;
const categoriesRouter = require('./categories.router');
const usersRouter = require('./users.router');

function routerApi(app) {
  app.use('/products', productsRouter);
  app.use('/categories', categoriesRouter);
  app.use('/users', usersRouter);
}

module.exports = routerApi;
```

> Como se nota los endpoints dentro de cada archivo `.router.js` se omite la entidad, ya que esta va dentro del archivo `routes/index.js`

5. Por último, en nuestro `index.js` quedaría así:

```js
const express = require('express');
const routerApi = require('./routes');

const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('<h1>Este es mi server en Express</h1>');
});

app.get('/new-route', (req, res) => {
  res.send('<h1>Esta es mi nueva ruta</h1>');
});

routerApi(app);

app.listen(port, () => {
  console.log('Corrinedo en: http://localhost:' + port);
});

```

Con esto ya estamos separando resposabilidades.

## Instalación de Postman o Insomia

Para probar nuestra API de forma eficiente es necesario instalar un cliente de APIs, los más populares son **Insomnia** y **Postman**.

### Insomnia

Como cliente para probar APIs cuenta con características muy buenas, como una interfaz limpia y sencilla, pero a la vez potente, donde podemos configurar ambientes, exportar e importar, además de soporte con GraphQL, etc.

#### Instalación
La instalación es sencilla, solo tienes que ingresar a [link](https://insomnia.rest/download) y descargar el instalador. Una vez esté descargado lo ejecutas y sigues los pasos de la instalación; en caso de Windows descarga un archivo .exe, en caso de Mac descarga un .dmg, y finalmente, en caso de Ubuntu descargas el .deb.

### Postman

Es uno de los más usados y legendariamente nos ha acompañado por mucho tiempo, además cuenta con características similares a Insomnia como: exportar e importar, ambientes, entornos, y provee una API para hacer testing muy potente.

#### Instalación Windows y Mac
La instalación es sencilla solo tienes que ingresar a [link](https://www.postman.com/downloads/) y descargar el instalador, una vez esté descargado lo ejecutas y sigues los pasos de la instalación, en caso de Windows descarga un archivo .exe y en caso de Mac descargas un archivo comprimido lo descomprimes y ahí sigues el proceso.

#### Instalación Linux

```
# Debian, Ubuntu y derivados
sudo apt install postman
# Arh, Manjaro
sudo pacman -S postman
# Fedora
sudo yam install postman
```

## POST: método para crear

En nuestro `products.router.js` vamos a agregar el `post` para nuestro endpoint principal, para esto agregamos:

```js
router.post('/', (req, res) => {
  const body = req.body;
  products.push(body);
  res.json({
    message: 'created',
    data: body,
  });
});
```

Pero para que podamos enviar el cuerpo de la petición es necesarió agregar un **Middleware** que viene por defecto en express, para esto en nuestro `index.js` principal agregamos:

```js
app.use(express.json());
```

> Con esto ya lo podemos probar en el cliente de APIs que prefieras.

### Cambio a versiones

En una API es muy comun que se tenga más de un tipo cliente, por lo que es necesario dar soporte a todos, pero conforme se van haciendo cambios en la API una práctica muy recomendable es trabajar con versiones, con esto evitamos conflicto entre clientes.

Para dejar paso a estos futuros cambios, en nuestro `routes/index.js` vamos hacer un pequeño cambio:

1. Importamos `express`

```js
const express = require('express');
```

2. Y en nuestro método `routerApi`

```js
function routerApi(app) {
  const router = express.Router();
  app.use('/api/v1', router);
  router.use('/products', productsRouter);
  router.use('/categories', categoriesRouter);
  router.use('/users', usersRouter);
}
```

## PUT, PATCH y DELETE

Para ejemplificar estas peticiones vamos a agregarlas a `products.router.js`, como recordaran por estándar `put` actualiza recibiendo todas las propiedades, por lo que quedaría:

```js
router.put('/:id', (req, res) => {
  const { id } = req.params;
  const body = req.body;

  products = products.map((product) => {
    if ( product.id == id ) {
      return body;
    }
    return product;
  });

  res.json({
    message: 'update',
    data: body,
  });
});
```

En cambio `patch` actualiza recibiendo información parcial:

```js
router.patch('/:id', (req, res) => {
  const { id } = req.params;
  const body = req.body;

  products = products.map((product) => {
    if ( product.id == id ) {
      return {
        ...product,
        ...body,
      };
    }
    return product;
  });

  res.json({
    message: 'update',
    data: body,
  });
});
```

En cuanto a `delete` es similar, pero la petición no recibe un cuerpo, sería:

```js
router.delete('/:id', (req, res) => {
  const { id } = req.params;

  products = products.filter((product) => product.id != id);

  res.json({
    message: 'deleted',
    id,
  });
});
```

> Claramente para ejemplificar venimos trabajando con información en memoria, ya que no contamos con una base de datos, en el siguiente repo, si conectaremos nuestra API a una.

## Códigos de estado o HTTP response status codes

Códigos de estado de respuesta HTTP
Los códigos de estado de respuesta HTTP indican si se ha completado satisfactoriamente una solicitud HTTP específica. Las respuestas se agrupan en cinco clases:

- Respuestas informativas (100–199),
- Respuestas satisfactorias (200–299),
- Redirecciones (300–399),
- Errores de los clientes (400–499),
- Errores de los servidores (500–599).

Los códigos de estado se definen en la sección 10 de[RFC 2616](https://tools.ietf.org/html/rfc2616#section-10). Puedes obtener las especificaciones actualizadas en [RFC 7231.](https://tools.ietf.org/html/rfc7231#section-6.5.1)

> Información tomada de [mozilla](https://developer.mozilla.org/es/docs/Web/HTTP/Status)

### Implementación básica

Tomando como ejemplo `products.router.js` un caso sería:

```js
router.get('/:id', (req, res) => {
  const { id } = req.params;
  const product = products.filter((product) => product.id == id);
  if ( product.length == 0 ) {
    res.status(404).json({
      message: 'not found',
    });
  } else {
    res.status(200).json(product);
  }
});
```

> Por defecto se envía 200

Otro ejemplo sería el de nuestro `POST` que se vería así:

```js
router.post('/', (req, res) => {
  const body = req.body;
  products.push(body);
  res.status(201).json({
    message: 'created',
    data: body,
  });
});
```

De forma similar para las demás peticiones en cada uno de los `.router.js`


