# ¿ Qué es Next.js ?

Next.js es un marco de desarrollo de código abierto construido sobre Node.js que permite funcionalidades de aplicaciones web basadas en React, como la representación del lado del servidor y la generación de sitios web estáticos.

## Características principales de Next.js:

* Facilidad para aprender
* Optimizado para SEO
* Posibilidad de combinar páginas estáticas junto a páginas dinámicas
* Compatibilidad con todos los recursos de React.js

En este curso se utilizará la versión 12 de Next.js y React 18. Se llevará a cabo la optimización del anterior proyecto realizado con webpack.

# Primeros pasos en Next.js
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
