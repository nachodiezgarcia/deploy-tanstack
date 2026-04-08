#  TanStack Router Deployment Node.js

Este es el repositorio de **producción** optimizado para desplegar en la nube (Render, Railway, etc.). Contiene la aplicación de React compilada y servida a través de un servidor Express para garantizar que el enrutamiento de **TanStack Router** funcione perfectamente sin errores 404 al refrescar.

---

## 👀 Ecosistema del Proyecto

Para entender cómo funciona todo, aquí tienes los accesos directos:

* **🌍 Demo en Vivo:** [Explorar Aplicación](https://deploy-tanstack.onrender.com/)
* **🏗️ Código Fuente (Frontend):** [Repo de Desarrollo](https://github.com/nachodiezgarcia/ejemplo-TanStack)
* **📦 Este Repo (Build/Server):** [Repo de Deploy](https://github.com/nachodiezgarcia/ejemplo-TanStack--NON_SPA-)

---

## 🛠️ ¿Por qué este repositorio es diferente?

A diferencia de un repo de frontend tradicional, este está preparado para el **"Real-World Routing"**:

1.  **Zero 404s:** Configurado con un middleware de Express que captura todas las rutas y las sirve al `index.html`.
2.  **Lightweight:** Solo contiene los archivos estáticos ya minificados y el servidor mínimo necesario.
3.  **Ready to Cloud:** Configurado con variables de entorno para el puerto (`process.env.PORT`) para despliegue inmediato.

---

## 🧞 Despliegue Rápido

Si quieres replicar este despliegue en **Render**:

1.  Conecta este repositorio a un nuevo **Web Service**.
2.  **Build Command:** `npm install`
3.  **Start Command:** `node index.js` (o `npm start`)

---

## 📐 Arquitectura de esta Build

```text
/
├── index.js          # Servidor Express (El motor)
├── package.json      # Dependencias de producción
└── public/           # Assets compilados (Vite Build)
      ...
    ├── index.html
    └── assets/       # JS y CSS minificados
      ...
