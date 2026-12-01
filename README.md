🏋️ DAEMON FITNESS | FRONTEND

🎓 Información académica

Detalle	Información

Materia	TAW-251e Desarrollo WEB Backend

Proyecto	Daemon Fitness

Estudiante	Avilés Loza Michelle Jeicy


<p align="center">
<img src="https://img.shields.io/badge/FRONTEND-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Deploy-Vercel-black?style=for-the-badge&logo=vercel" />
</p>

🌐 Descripción

Daemon Fitness es una aplicación web diseñada para facilitar la administración y gestión de equipamiento fitness.

Cuenta con una interfaz moderna, intuitiva y adaptable a dispositivos móviles, permitiendo administrar los diferentes módulos del sistema de manera organizada.

✨ Funcionalidades principales
📊 Panel principal de administración.
🏋️ Gestión de equipamiento.
📁 Administración de categorías.
👥 Gestión de usuarios.
💳 Módulo de créditos.
🔐 Inicio y cierre de sesión.
📱 Diseño adaptable a celulares, tablets y computadoras.
🛠️ Tecnologías utilizadas
React
TypeScript
React Router DOM
CSS
Axios [si se utiliza]
🚀 Instalación y ejecución
Clonar el repositorio:
bash
git clone https://github.com/jeicy11/daemon-fitness-frontend.git

Ingresar al proyecto:
bash
cd daemon-fitness-frontend

Instalar dependencias:
bash
npm install

Configurar la URL del backend en las variables de entorno correspondientes.
Ejecutar el proyecto:
bash
npm run dev

🌍 Aplicación desplegada

<p align="center">
<a href="https://daemon-fitness-frontend.vercel.app/">
<img src="https://img.shields.io/badge/ABRIR%20DAEMON%20FITNESS-2563EB?style=for-the-badge&logo=vercel&logoColor=white" />
</a>
</p>

🔐 Credenciales de demostración
Campo	Acceso
Usuario: Licenciado
Contraseña:	taw123$
Credenciales de demostración para acceder a la aplicación desplegada. No utilizar estas credenciales en entornos de producción.
🔗 Repositorios relacionados
💻 Frontend - GitHub
⚙️ Backend - GitHub

<p align="center">
<b>DAEMON FITNESS</b><br/>
<i>Gestión inteligente para el mundo fitness.</i>
</p>



<!-- Personalizar según las tecnologías reales del proyecto -->

Node.js
Express
Base de datos: [Indicar motor utilizado]
API REST
[Indicar otras dependencias utilizadas]
🚀 Instalación y ejecución
Clonar el repositorio:
bash
git clone https://github.com/jeicy11/daemon-fitness-backend.git

Ingresar al proyecto:
bash
cd daemon-fitness-backend

Instalar dependencias:
bash
npm install

Configurar las variables de entorno en el archivo .env.
Ejecutar el servidor:
bash
npm run dev

🔗 Enlaces relacionados
🌐 Aplicación web
💻 Repositorio Frontend
⚙️ Repositorio Backend

<p align="center">
<b>DAEMON FITNESS</b><br/>
<i>Gestión inteligente para el mundo fitness.</i>
</p>

# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```

You can also install [eslint-plugin-react-x](https://npmx.dev/package/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://npmx.dev/package/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```
