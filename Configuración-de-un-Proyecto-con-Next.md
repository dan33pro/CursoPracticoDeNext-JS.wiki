## ¿ Qué es Next.js ?

Next.js es un marco de desarrollo de código abierto construido sobre Node.js que permite funcionalidades de aplicaciones web basadas en React, como la representación del lado del servidor y la generación de sitios web estáticos.

### Características principales de Next.js:

* Facilidad para aprender
* Optimizado para SEO
* Posibilidad de combinar páginas estáticas junto a páginas dinámicas
* Compatibilidad con todos los recursos de React.js

En este curso se utilizará la versión 12 de Next.js y React 18. Se llevará a cabo la optimización del anterior proyecto realizado con webpack.

## Primeros pasos en Next.js
Ejecutar `create-next-app <nombre-de-tu-app>` instala algunas dependencias como `react`, `react-dom`, 
 `next` y `eslint`.

Además que por defecto crea un directorio con el nombre de tu app y dentro de él también crea lo siguiente:

* |_ 📂 node_modules
* |_ 📂 pages
* |_ 📂 public
* |_ 📂 styles
* 📜 .eslintrc.json
* 📜 .gitignore
* 📜 next.config.js
* 📜 package-lock.json
* 📜 package.json
* 📜 README

Dentro del `package.json` se crean los siguientes scripts que incluyen algunos comandos de Next CLI

```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "next lint"
}
```
## ESLint, Prettier y JSConfig con Next.js

1. Vamos a mover las carpetas principales `pages`, `public` y `styles` a una nueva llamada `src` por lo que tenemos que agregar un archivo en la raíz del proyecto `jsconfig.json` con:

```json
{
    "compilerOptions": {
        "baseUrl": "src",
        "paths": {
            "@pages": [
                "pages/"
            ]
        }
    }
}
```

2. Como estamos trabajando con `eslint` para definir algunas reglas que tiene que seguir el proyecto, vamos también creamos un archivo `.eslintignore` con

```
node_modules
```

3. Vamos a renombrar el archivo `.eslintrc.json` a `.eslintrc.js` para poder exportarlo como un módulo, con:

```js
module.exports = {
  root: true,
  env: {
    browser: true,
    amd: true,
    node: true,
    es6: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:jsx-a11y/recommended', // Accesibilidad
    'plugin:prettier/recommende', // Sintaxis
    'next',
    'next/core-web-vitals',
  ],
  rules: {
    'semi': ['error', 'always'], // Siempre ; al final
  }
}
```

4. Ahora con figuramos el estándar de sintaxis, creamos un archivo `prettier.config.js` con

```js
module.exports = {
    semi: true, // ;
    singleQuote: true, // '
    printWidth: 200, // Cracteres en pantalla
    tabWindth: 2,
    useTabs: false,
    trailingComma: 'es5',
    bracketSpacing: true,
}
```
5. Ahora instalamos las dependencias necesarias y que previeamnente configuramos con

```npm
npm install prettier eslint-plugin-prettier eslint-plugin-jsx-a11y eslint-config-prettier eslint-config-next
```

## next.config.js

En este archivo podemos habilitar el modo estricto de `react`, propiedades como `customKey` para poder trabajar en la nube, el `basePath` de la app, si queremos compresión, o incluso las redirecciones para cuando trabajemos con rutas, un archivo de ejemplo se vería algo así:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  env: {
    customKey: 'customValue',
  },
  basePath: '/dist',
  compress: true,
  async redirects() {
    return [
      {
        source: '/ejemplo',
        destination: '/example o URL',
        permanent: true,
      }
    ]
  }
}

module. Exports = nextConfig
```