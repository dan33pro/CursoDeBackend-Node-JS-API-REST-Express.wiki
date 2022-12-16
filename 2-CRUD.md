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
