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

Y por ejemplo si quisiéramos cambiar el `title` dentro de alguna `page`, hariamos esto, ejemplo en `checkout.js`:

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


2. Hasta que no se reparen los errores no se podrá enviar a producción, para ajustes básicos como ; y tras cosas vamos a agregar en `package.json` el comando `"lint:fix": "eslint src/ --fix"` y lo corremos. Nos permitirá ir corrigiendo algunos errores y nos dara la documentación sobre algunas sugerencias.

## Corrección de Bugs

1. Una vez solucionados todos los problemas de compilación corremos el comando, que nos perimitira ver lo que se ha preparado en `build` para ver que funcione correctamente.

```npm
npm run start
```

## Deployment en Vercel

Para hacer el despliegue en Vercel basta con tener una cuenta en el sitio y hacerlo todo desde la interfaz grafica de ahí, es muy intuitivo y sencillo, muy similar a Netlify pero mejor.

## Progressive Web Apps con Next.js

