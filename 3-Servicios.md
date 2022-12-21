## Introducción a servicios: crea tu primer servicio

### The Clean Architecture

![image](https://user-images.githubusercontent.com/52634579/208915719-c62a7fa4-a4e4-4409-adbd-bf4a14dafd2f.png)

Otra forma de verlo es:

![image](https://user-images.githubusercontent.com/52634579/208915945-57af4615-4aa5-4d0b-b4d1-a12eff39b3f7.png)

Para seguir esto nuestros `routers` tienen que consumir nuestros servicios, en lugar de quemar nuestra información en ellos, como aun no estamos trabajando con BD esta información solo va a persistir en memoria.

Para esto creamos una carpeta `services` en la raíz del proyecto y dentro un archivo de service por entidad, ejemplo `products.service`:

```js
const { faker } = require('@faker-js/faker');

class ProductsService {
  constructor() {
    this.products = [];
    this.generate();
  }

  generate() {
    for (let i = 0; i < 200; i++) {
      this.products.push({
        id: faker.datatype.uuid(),
        name: faker.commerce.productName(),
        description: faker.commerce.productDescription(),
        price: faker.commerce.price(),
        image: faker.image.imageUrl(),
        categoryID: Math.trunc(Math.random() * 20),
      });
    }
  }

  create(product) {
    const { name, description, price, image, categoryID } = product;
    const newProduct = {
      id: faker.datatype.uuid(),
      name,
      description,
      price,
      image,
      categoryID,
    };

    this.products.push(newProduct);
    return newProduct;
  }

  find() {
    return this.products;
  }

  findWithSize(size) {
    return this.products.slice(0, parseInt(size));
  }

  findOne(id) {
    return this.products.find((product) => product.id == id);
  }

  findByCategory(categoryID) {
    return this.products.filter(
      (product) => product.categoryID == categoryID
    );
  }

  findByCategoryAndName(categoryId, productName) {
    return this.products.filter(
      (product) => product.categoryID == categoryId && product.name == productName
    );
  }

  update(id, body) {
    const index = this.products.findIndex(product => product.id === id);
    if ( index != -1 ) {
      this.products[index] = {
        id,
        ...body,
      };
      return this.products[index];
    }
    return undefined;
  }

  partialUpdate(id, change) {
    const index = this.products.findIndex(product => product.id === id);
    if ( index != -1 ) {
      const antes = this.products[index];
      this.products[index] = {
        ...antes,
        ...change,
      }
      return this.products[index];
    }

    return undefined;
  }

  delete(id) {
    const index = this.products.findIndex(product => product.id === id);
    if ( index != -1 ) {
      this.products.splice(index, 1);
      return { id };
    }
    return undefined;
  }
}

const service = new ProductsService();

module. Exports = service;
```

> No exporte la clase por que tiene que existir una relación entre los productos y las categorías, por lo que si lo hiciera tendríamos dos instancias en cada router o sería necesario compartirla entre ellos.

Con esto ya solo queda adaptar nuestro router para consumir el servicio, esto se hace por cada entidad, con lo que tendríamos 3 archivos en nuestro directorio `services`:

- categories.service.js
- products.service.js
- user.service.js

## Async await y captura de errores

Cuando estamos trabajando con servicios estos suelen ser asíncronos ya que hacen consultas a otras APIs o BD, por esto vamos a agregar la palabra clave `async` a los métodos que lo necesiten más adelante, a pesar de que todo lo estamos haciendo de manera síncrona.

1. En cada uno de nuestros archivos `.service.js` analizamos los métodos que lo necesitaran, ejemplo en `products.service.js`:

```js
async create(product) {
  const { name, description, price, image, categoryID } = product;
  const newProduct = {
    id: faker.datatype.uuid(),
    name,
    description,
    price,
    image,
    categoryID,
  };

  this.products.push(newProduct);
  return newProduct;
}

find() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(this.products);
    }, 3000);
  });
}

async findWithSize(size) {
  return this.products.slice(0, parseInt(size));
}

async findOne(id) {
  return this.products.find((product) => product.id == id);
}

async findByCategory(categoryID) {
  return this.products.filter(
    (product) => product.categoryID == categoryID
  );
}

async findByCategoryAndName(categoryId, productName) {
  return this.products.filter(
    (product) => product.categoryID == categoryId && product.name == productName
  );
}

async update(id, body) {
  const index = this.products.findIndex(product => product.id === id);
  if ( index != -1 ) {
    this.products[index] = {
      id,
      ...body,
    };
    return this.products[index];
  }

  throw new Error('product not found');
}

async partialUpdate(id, change) {
  const index = this.products.findIndex(product => product.id === id);
  if ( index != -1 ) {
    const antes = this.products[index];
    this.products[index] = {
      ...antes,
      ...change,
    }
    return this.products[index];
  }

  throw new Error('product not found');
}

async delete(id) {
  const index = this.products.findIndex(product => product.id === id);
  if ( index != -1 ) {
    this.products.splice(index, 1);
    return { id };
  }

  throw new Error('product not found');
}
```

> con `find()` simulamos un retardo.

2. Y en nuestros archivos `.router.js` también deberíamos hacer que nuestras arrow function sean asíncronas si los métodos consumen un servicio, continuando con el ejemplo anterior, uno de los métodos de nuestro `products.router.js` quedaría:

```js
router.get('/', async (req, res) => {
  const { size } = req.query;
  const numSize = parseInt(size);
  if (numSize) {
    res.json(await service.findWithSize(numSize));
  } else {
    res.json(await service.find());
  }
});
```

### Captura de errores

Si eres detallista notaras que los métodos `update`, `partialUpdate` y `delete` pueden lanzar una excepción, por lo que nuestros métodos `put`, `patch` y `delete` en nuestro `router` tienen que capturarlas de ser necesario, ejemplo nuestro `put`:

```js
router.put('/:id', async (req, res) => {
  try {
    const { id } = req.params;
    const body = req.body;
    const product = await service.update(id, body);

    res.json({
      message: 'update',
      data: product,
    });
  } catch (error) {
    res.status(404).json({
      message: error.message,
    });
  }
});
```