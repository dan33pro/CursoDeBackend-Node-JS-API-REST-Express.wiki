## Consideraciones para producción

- **Cors**: Evaluar a quienes se les da acceso para hacer solicitudes.
- **https**: Montar la API sobre un servidor https para tener una conexión cifrada.
- **Procesos de Build**: Garantizar que estos procesos esten corriendo bien, por ejemplo procesos con TypeScript, etc.
- **Remover logs**: Los logs son una mala practica en ambientes de producción, para esto hay mejores herramientas logger.
- **Seguridad (Helmet)**: Este es un apartado fundamental, con Helmet ya damos una capa de seguridad con su colección de Middlewares.
- **Testing**: Pruebas unitarias o pruebas de integración.

## Cors

Por defecto nuestros Backend tiene una capa de protección, donde solo aceptan solicitudes desde el mismo dominio, pero lo más común es que realicemos peticiones desde otros clientes, que pueden estar sobre otro dominio, por lo que al momento de realizar la petición es rechazada.  

1. Para solucionar esto podemos primero, instalar la siguiente dependencia:

```npm
npm i cors
```

2. Luego en nuestro `index.js` principal importamos y usamos:

```js
...
const cors = require('cors');
...
const app = express();
...
app.use(cors());
...
```

Con esto basta para una API pública, pero para controlar nuestra lista de clientes con acceso entonces debemos continuar.

3. Vamos a crear una lista de dominios permitidos y hacemos una pequeña configuración:

```js
...
const whitelist = ['http://localhost:8080', 'https://myapp.com.co'];
const options = {
  origin: (origin, callback) => {
    if (whitelist.includes(origin) || !origin) {
      callback(null, true);
    } else {
      callback(new Error('No permitido en este origen'));
    }
  }
};
app.use(cors(options));
...
```

Con esto solo va a aceptar peticiones desde los dominios en nuestra lista blanca.

## Deployment a Heroku

1. Primero necesitamos instalar el cliente de Heroku, para esto podemos seguir las instrucciones [aquí](https://devcenter.heroku.com/articles/heroku-cli), con los pasos adecuados para cada sistema operativo.

Yo seguí los siguientes pasos:
- Primero corrí: `curl https://cli-assets.heroku.com/install.sh | sh`
- Luego verifique la versión `heroku --version`
- Después corrí `heroku login` para iniciar  sesión, si aun no tienes una cuenta, puedes crearla también en el sitio que se abre con este comando.

2. Ahora ya podemos correr nuestro `heroku create`, donde por medio de git se realizan los despliegues, para la configuración puedes seguir las guias en la web de heroku.

> A día de hoy, ya no es posible desplegar gratis en heroku.

## Deploy a Vercel

Vercel esta enfocado principalmente en el despliegue de Frontend pero eso no significa que no podamos desplegar Backend, por ahora agreagamos el proyecto en la WEB de Vercel, luego tendremos que hacer unos cambios que nos pide Vercel para desplegar nuestras APIs:

1. Nuestras carpetas de `middlewares`, `routes`, `schemas` y `services`, así como nuestro `index.js` deben estar dentro de una carpeta `api`.
2. En nuestro `package.json` cambiamos los comandos:

```json
"dev": "nodemon api/index.js",
"start": "node api/index.js",
```

3. Todas las rutas deben comenzar con `/api/`, así que hacemos estos cambios en el `index.js` ya que en el `/routes/index.js` ya se tenía presente.
4. Leer el puerto en nuestro `index.js` desde una variable de ambiente:

```js
const port = process.env.PORT || 3000;
```

5. Ahora para que se comporte como un Back y no como un Front, vamos a crear un archivo en nuestra raiz `vercel.json` con:

```json
{
    "rewrites": [
        {
            "source": "/api/(.*)",
            "destination": "/api"
        }
    ]
}
```

Subimos cambios a main y ya esta en nuestro entorno de producción.