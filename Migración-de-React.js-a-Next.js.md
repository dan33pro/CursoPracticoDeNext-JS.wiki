## Estructura de carpetas: de React.js a Next.js

Al pasar de `React.js` a `Next.js` ya no es necesaria la configuración personalizada que hicimos con `webpack`, por lo que solo vamos a traer la carpeta `src` a la raíz actual de nuestro proyecto con un nombre distinto `src2` para luego fusionarlas.

1. En el proyecto de `React.js` teníamos un folder `pages` lo vamos a renombrar por `templates`
2. Vamos a traer las carpetas de `public`, `pages` y las pegamos en `src2`
3. Los archivos dentro de la carpeta `styles` de nuestro proyecto actual los vamos a pegar dentro de la carpeta `styles` dentro de `src2`
4. Eliminamos la carpeta vacía y renombramos `src2` por `src`
5. El archivo `index.js` que era nuestro punto de entrada lo vamos a eliminar porque ya no es necesario.

Ahora dentro de la carpeta `pages` buscamos el `index.js` y borramos los `import` que luego veremos que nos ofrece `Next` con ellos, y vamos a borrar la estructura dentro del `return` la vamos a remplazar de la siguiente forma:

```js
import Header from '@components/Header';

export default function Home() {
  return (
    <>
      <Header />
    </>
  )
}
```

1. Como vemos estamos usando un alias, así que lo vamos a agregar en `jsconfig.json`

```json
"paths": {
    "@pages": [    
        "pages/"
     ],
     "@components": [
         "components/"
     ],
}
```
2. Revisamos que conflictos podriamos tener con nuestro componente `Header`, veremos alias que faltan, así que nuevamente los agregamos

```json
{
    "compilerOptions": {
        "baseUrl": "src",
        "paths": {
            "@pages/*": [
                "pages/*"
            ],
            "@components/*": [
                "components/*"
            ],
            "@containers/*": [
                "containers/*"
            ],
            "@context/*": [
                "context/*"
            ],
            "@logos/*": [
                "assets/logos/*"
            ],
            "@icons/*": [
                "assets/icons/*"
            ],
            "@styles/*": [
                "styles/*"
            ]
        }
    }
}
```

## Estilos del Header

1. Es necesario agregar las dependencias para trabajar con `sass` así que vamos a hacerlo

```npm
npm install sass
```
2. Ahora dentro de cada componente donde trabajemos con estilos en `sass` vamos a cambiar el import
para traerlos como un `modulo` de la siguiente forma, en el caso de `Header.jsx`:

```jsx
import styles from '@styles/Header.module.scss';
```

Y en la etiqueta contenedora del `return` agregamos los estilos, de la siguiente forma:

```jsx
<nav className={styles.Nav}>
...
</nav>
```

Repetimos este proceso de los estilos por cada componente que lo necesite.

> También es necesario hacerlo para cada clase `styles.ejemplo`, `styles['eje-mplo']` o 
```js
className={`${styles.ejemplo} ${styles['a-si']}`}
```

3. En el archivo `_vars.scss` vamos a modificarlo así:

```scss
$--white: #FFFFFF;
$--black: #000000;
$--very-light-pink: #C7C7C7;
$--text-input-field: #F7F7F7;
$--hospital-green: #ACD9B2;
$--sm: 14px;
$--md: 16px;
$--lg: 18px;
```
4. Renombramos todos nuestros archivos `.scss` que estemos importando como modulo para algun componente
por `<nameFile>.module.scss`.

5. Vamos a remplazar las variables de los estilos por la sintaxis adecuada en todos los archivos donde las usemos, y el `@use 'vars` lo reemplazamos por `@import 'vars`.

6. Vamos a dejar la configuración por default de `next.config.js` ya que no vamos a tocarla hasta que volvamos el proyecto una `PWA`.

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
}

module.exports = nextConfig
```

Con esto ya deberíamos solucionar todos los problemas de estilos.

## React Context en el Header

Antes nosotros teníamos dentro de `routes` nuestro archivo `App.jsx` donde iniciabamos el contexto de nuestra aplicación, pero ahora este ya no va a ser la base de nuestro proyecto, por lo que tenemos que cambiarlo.

1. Nos movemos a `pages` y veremos que nuestro archivo `index.js` ahora será la base de la app, pero necesitamos subir un nivel más para agregar nuestro `context`, por esto nos referimos al archivo `_app.js` que aunque no es interpretado como ruta, si contiene el contexto de nuestra app, en el hacemos los siguientes cambios.

```js
import '@styles/globals.css';
import AppContext from '@context/AppContext';
import useInitialState from '@hooks/useInitialState';

function MyApp({ Component, pageProps }) {
  const initialState = useInitialState();

  return (
    <AppContext.Provider value={initialState} >
      <Component {...pageProps} />
    </AppContext.Provider>
  );
}

export default MyApp;
```

No se olviden de verificar que todos los `hooks` estén en nuestro `jsconfig.json`.

> Para `Next.js` ya no vamos a trabajar con `BrowserRoutes`

## next/image: assets en Next.js

Para trabajar nuestras imágenes necesitamos usar un recurso que provee Next, vamos a buscar todos los componentes donde estemos trabajando con imágenes y vamos a agregar el siguiente `import`:

```jsx
import Image from 'next/image';
```

Y luego reemplazamos todas las etiqutes `img` por `Image` solo el texto. Con esto agregamos una capa de performance para mejorar el rendimiento de nuestra app.

## Lista de Productos

Ahora vemos que en nuestro `index.js` tenemos el componente `Header` como hijo, pero lo ideal sería que se mostrara en todas las vistas, así que lo vamos a mover a `_app.js`

```js
import AppContext from '@context/AppContext';
import useInitialState from '@hooks/useInitialState';
import Header from '@components/Header';

import '@styles/globals.css';

function MyApp({ Component, pageProps }) {
  const initialState = useInitialState();

  return (
    <AppContext.Provider value={initialState} >
      <Header />
      <Component {...pageProps} />
    </AppContext.Provider>
  );
}

export default MyApp;
```

Y en nuestro archivo `index.js` ahora vamos a agregar el componente `ProductList`.

```js
import ProductList from "@containers/ProductList";

export default function Home() {
  return (
    <>
      <ProductList />
    </>
  );
};
```

Y como los productos los obteníamos consumiendo una API corremos un comando para la siguiente dependencia

```npm
npm install axios
```

También es necesario modificar el `custom hook` `useGetProducts.js` para que no tengamos inconvenientes, remplazamos la función `useEffect` por.

```js
useEffect(() => {
    (async () => {
        const response = await axios(API);
        setProducts(response.data);
    })();
}, []);
```

Dentro de `ProductItem.jsx` vamos a reemplzar `Image` por

```jsx
<Image 
  loader={() => product.images[0]}
  src={product.images[0]} 
  alt={product.title}
  width="100%"
  height="100%"
  layout="responsive"
  onClick={() => handleToggleProductInfo(product)} 
/>
```

## Páginas en Next.js

Como mencione ya no trabajamos con `BrowserRoutes`, así que para trabajar rutas `Nest` solo necesitamos agregar en `pages` un archivo con `<nombreComponente>.js` y copiamos el contenido de su `.jsx` correspondiente, esto más los demás temas que hemos trabajado en esta sección.

Hacemos eso para cada archivo de `templates`.

### Problema de Dominio

Cuando traemos imágenes de una API es necesario asignar el dominio en `next.config.js` de la siguiente forma

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  images: {
    domains: ['placeimg.com', 'api*lorem.space'],
  },
}

module. Exports = nextConfig
```

## next/link: enlaces en Next.js

1. En donde necesitemos redirigir vamos a importar, ejemplo `MyOrder.jsx`

```jsx
import Link from 'next/link';
```
2. Canbiamos el `button` por el componenete `Link`

````jsx
<Link className={styles['primary-button']} href="/checkout">
    Checkout
</Link>
```

3. También puede ser en el `Header.jsx`

```jsx
<Link href="/">
    <Image src={logoYS} alt="logo" className={styles['nav-logo']} />
</Link>
```

