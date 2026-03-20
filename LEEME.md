# Mi CRM — Guía de instalación

## ¿Qué vas a necesitar?
- Cuenta de Google (para Firebase)
- Cuenta en Vercel (gratis, entrás con Google)

---

## Paso 1 — Crear la base de datos en Firebase

1. Entrá a https://console.firebase.google.com
2. Hacé clic en **"Agregar proyecto"** → ponele un nombre (ej: "mi-crm") → seguí los pasos
3. Dentro del proyecto, en el menú de la izquierda, buscá **"Realtime Database"**
4. Hacé clic en **"Crear base de datos"**
5. Elegí la región más cercana (ej: us-central1) → **Modo de prueba** → Aceptar

---

## Paso 2 — Obtener las credenciales

1. En el inicio del proyecto Firebase, hacé clic en el ícono **`</>`** (Agregar app web)
2. Poné cualquier nombre (ej: "mi-crm-web") → Registrar app
3. Firebase te muestra un bloque de código así:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "mi-crm.firebaseapp.com",
  databaseURL: "https://mi-crm-default-rtdb.firebaseio.com",
  projectId: "mi-crm",
  storageBucket: "mi-crm.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123..."
};
```

4. **Copiá ese bloque** — lo vas a necesitar en el Paso 4

---

## Paso 3 — Subir la app a Vercel

1. Entrá a https://vercel.com → Iniciá sesión con Google
2. Hacé clic en **"Add New Project"**
3. Elegí **"Deploy from template"** o simplemente arrastrá la carpeta `crm-app` completa
   - Alternativa fácil: subí los archivos a GitHub y conectá el repo en Vercel
4. Hacé clic en **Deploy** — Vercel te da una URL del tipo `mi-crm-xyz.vercel.app`

---

## Paso 4 — Conectar Firebase desde la app

1. Abrí tu URL de Vercel en el navegador
2. La app te va a mostrar una pantalla de configuración
3. Pegá el bloque `firebaseConfig` que copiaste en el Paso 2
4. Hacé clic en **"Conectar y empezar"**

¡Listo! La app queda guardada y cualquiera que entre a esa URL va a ver los mismos datos.

---

## Compartir con tu colaboradora

Simplemente mandále la URL de Vercel (ej: `mi-crm-xyz.vercel.app`). Puede abrirla desde cualquier navegador, en celular o computadora, sin instalar nada.

---

## Preguntas frecuentes

**¿Los datos son seguros?**
Sí, están en tu propia cuenta de Firebase de Google. Nadie más tiene acceso.

**¿Tiene costo?**
No. Firebase y Vercel tienen planes gratuitos más que suficientes para este uso.

**¿Qué pasa si cierro el navegador?**
Los datos quedan guardados en Firebase. Podés cerrar y volver cuando quieras.
