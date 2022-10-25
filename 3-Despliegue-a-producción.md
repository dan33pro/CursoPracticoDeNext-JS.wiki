## next/head: SEO en Next.js

Para darle la configuración de los metadatos de la web vamos a crear un `_document.js` dentro de `pages` con:

```js
import Document, { Html, Head, Main, NextScript } from "next/document";

class MyDocument extends Document{
    render() {
        return (
            <Html lang="en">
                <Head>
                    <title>React:Shop</title>
                </Head>
                <body>
                    <Main />
                    <NextScript />
                </body>
            </Html>
        );
    }
}

export default MyDocument;
```

Y por ejemplo si quisiéramos cambiar el `title` dentro de alguna `page`, haríamos esto, ejemplo en `checkout.js`:

1. Importamos 

```js
import Head from 'next/head';
```

2. Cambiamos nuestro `return`

```js
return (
    <>
        <Head>
            <title>Checkout</title>
        </Head>
        <div className={styles.Checkout}>
            ...
        </div>
    </>
);
```

## Google Analytics con Next.js

Para poder medir las preferencias de nuestros usuarios vamos a implementar esta herramienta, tenemos que tener una cuenta en Google Analytics:

1. Nos vamos a administrar.
2. Le damos en crear una nueva propiedad
3. Damos nombre y configuración
4. Seleccionamos si es Web, Android o IOS
5. URl del sitio y nombre
6. Vamos a instrucciones de etiquetado
7. Y en manual introducimos las etiquetas en la base de nuestro proyecto, `_document.js`
```js
return (
    <Html lang="en">
        <Head>
            <title>React:Shop</title>
            <script async src="https://www.googletagmanager.com/gtag/js?id=G-C689L541VP"></script>
            <script dangerouslySetInnerHTML={{
                __html: `window.dataLayer = window.dataLayer || [];
                function gtag(){dataLayer.push(arguments);}
                gtag('js', new Date());
                gtag('config', 'G-C689L541VP');`
            }} />
        </Head>
        <body>
            <Main />
            <NextScript />
        </body>
    </Html>
);
```

## Preparando la app para el deploy a producción

1. Lo primero es ajustarse a las reglas de `eslint` para esto, corremos el comando 

```npm
npm run lint
``` 

2. En mi caso me pidió cambiar 
- `for` por `htmlFor`
- Algunos caracteres especiales por su carácter de escape
- Algunos `<a></a>` por `Link` y acomodar sus `href`
- Un cambio en el `custom hook` de `useGetProducts.js`
- Unas sugerencias sobre reubicar `<title>` y reubicar y modificar los scripts de `Google Analytics` por el componente `Script` de `next/script` que simplifica las cosas.

3. Ahora al intentar compilar nos arrojara los errores en base a nuestra configuración personalizada de `.eslintrc.js` que también deberemos de evaluar y corregir.


2. Hasta que no se reparen los errores no se podrá enviar a producción, para ajustes básicos como ; y tras cosas vamos a agregar en `package.json` el comando `"lint:fix": "eslint src/ --fix"` y lo corremos. Nos permitirá ir corrigiendo algunos errores y nos dará la documentación sobre algunas sugerencias.

## Corrección de Bugs

1. Una vez solucionados todos los problemas de compilación corremos el comando, que nos permitirá ver lo que se ha preparado en `build` para ver que funcione correctamente.

```npm
npm run start
```

## Deployment en Vercel

Para hacer el despliegue en Vercel basta con tener una cuenta en el sitio y hacerlo todo desde la interfaz grafica de ahí, es muy intuitivo y sencillo, muy similar a Netlify pero mejor.

## Progressive Web Apps con Next.js

Nos permite instalar nuestras webs como apps en teléfonos y computadoras, para esto.

1. Instalamos el paquete `next-pwa`

```npm
npm install next-pwa
```

2. Ahora en nuestro `next.config.js`

```js
const withPWA = require('next-pwa') ({
  dest: 'public',
  include: ['production'],
  register: true,
});

const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  images: {
    domains: ['placeimg.com', 'www.google.com', 'api.lorem.space', 'www.pngkey.com', 'images.unsplash.com'],
  },
}

module.exports = withPWA(nextConfig);
```

3. Para configurar unos factores adicionales de nuestra PWA vamos a [manifest](https://www.simicart.com/manifest-generator.html/) agregamos los datos, nos entregara un `JSON` y un `ZIP` con los logos en distinta escala.

4. Descomprimimos el ZIP y copiamos el Json dentro de `manifest` al archivo `manifest` que creamos en `public`

```json
{
    "theme_color": "#ACD9B2",
    "background_color": "#F7F7F7",
    "display": "standalone",
    "scope": "/",
    "start_url": "/",
    "name": "ReactShop",
    "short_name": "RShop",
    "description": "React Shop E-Comerce",
    "icons": [
        {
            "src": "/icon-192x192.png",
            "sizes": "192x192",
            "type": "image/png"
        },
        {
            "src": "/icon-256x256.png",
            "sizes": "256x256",
            "type": "image/png"
        },
        {
            "src": "/icon-384x384.png",
            "sizes": "384x384",
            "type": "image/png"
        },
        {
            "src": "/icon-512x512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}
```

5. Movemos los iconos a la carpeta `public`
6. Vinculamos nuestro archivo manifest en `_document.js` dentro de `pages`

```html
return (
  <Html lang="en">
    <Head>
      ...
      <link rel='manifest' href='/manifest.json' />
    </Head>
    <body>
      ...
    </body>
  </Html>
);
```
7. Movemos `public` a la raíz del proyecto que es donde debe estar

8. Corremos `npm run build` y una vez finalice `npm run start`

Desde las `DevTools` en la sección de `Aplicación` buscamos `Manifiesto` que es aquí donde encontramos la información de nuestra PWA.

## Performace: SSR vs. SSG

Para poder exportar nuestro sitio como estático, vamos a agregar un script en nuestro `packege.json`, ya que por ahora es lo que nosotros necesitamos para nuestra app:

```json
"export": "next build && next export",
```

Y lo corremos para construir nuestra app como estatica