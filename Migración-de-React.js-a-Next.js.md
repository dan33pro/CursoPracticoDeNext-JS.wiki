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

Con esto ya deberiamos solucionar todos los problemas de estilos.