## ¿Qué es Express?

Es el framework web más popular de Node, y es la librería subyacente para un gran número de otros [frameworks web de Node](https://expressjs.com/en/resources/frameworks.html) populares. Proporciona mecanismos para:

- Escritura de manejadores de peticiones con diferentes verbos HTTP en diferentes caminos URL (rutas).
- Integración con motores de renderización de “vistas” para generar respuestas mediante la introducción de datos en plantillas.
- Establecer ajustes de aplicaciones web como qué puerto usar para conectar, y la localización de las plantillas que se utilizan para renderizar la respuesta.
- Añadir procesamiento de peticiones “middleware” adicional en cualquier punto dentro de la tubería de manejo de la petición.

## Configuración del entorno de desarrollo

1. Primero en nuestro directorio donde vamos a desarrollar el proyecto iniciamos con:

```npm
npm init -y
```

2. Iniciamos nuestro control de versiones

```git
git init
```

3. Vamos a crear un archivo para es estándar de desarrollo, `.editorconfig` con:

```
# Editor configuration, see https://editorconfig.org
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.js]
quote_type = single

[*.md]
max_line_length = off
trim_trailing_whitespace = false
```

4. Creamos otro archivo `.eslintrc.json` para nuestro linting con:

```json
{
    "parserOptions": {
        "ecmaVersion": 2018
    },
    "extends": [
        "eslint:recommended",
        "prettier"
    ],
    "env": {
        "es6": true,
        "node": true,
        "jest": true
    },
    "rules": {
        "no-console": "warn"
    }
}
```

5. Creamos un `index.js` inicialmente con:

```js
console.log('Mi tienda');
```

6. Instalamos las siguientes dependecias de desarrollo:

```js
npm i nodemon eslint eslint-config-prettier eslint-plugin-prettier prettier -D 
```

7. En nuestro `package.json` agregamos los siguientes comandos:

```json
"scripts": {
  "dev": "nodemon index.js",
  "start": "node index.js",
  "lint": "eslint"
},
```

## Instalación de Express.js y tu primer servidor HTTP

1. Instalamos la dependencia de express:

```npm
npm i express
```

2. En nuestro `index.js` importamos la dependencia:

```js
const express = require('express');
```

3. Iniciamos nuestra app y declaramos nuestro puerto:

```js
const app = express();
const port = 3000;
```

4. Creamos nuestra respuesta a un path:

```js
app.get('/', (req, res) => {
    res.send('Este es mi server en Express');
});
```

5. Asignamos el puerto donde se estará escuchando:

```js
app.listen(port, () => {
    console.log('Corrinedo en: http://localhost:' + port);
});
```

## Routing con Express.js

Ya vimos un poco sobre cómo crear rutas en nuestro servidor HTTP, sin embargo, la respuesta no siempre es del mismo tipo, por lo general nuestros clientes van a ser apps Frontend, que se encargan de renderizar el contenido, así que la respuesta más común es en **JSON**, en nuestro `index.js` agregamos las siguientes de ejemplo:

```js
app.get('/', (req, res) => {
    res.send('<h1>Este es mi server en Express</h1>');
});

app.get('/new-route', (req, res) => {
    res.send('<h1>Esta es mi nueva ruta</h1>');
});

app.get('/products', (req, res) => {
    res.json({
        name: 'Tablet',
        price: 200
    });
});
```

### JSON Viewer

Es una extensión que nos facilitara la lectura de estas respuestas, ya que a menudo son respuestas complejas, por lo que es mejor verlas de forma estructurada é identada, descárgala en [JSONViewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh/related?hl=es-419). 