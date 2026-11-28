# Publicar Joblu en la web

Joblu se publica en tres servicios gratuitos:

| Parte | Servicio |
|---|---|
| Base de datos | MongoDB Atlas (cluster M0) |
| Backend (`backend/`) | Render, configurado por `render.yaml` |
| Frontend (`frontend/`) | Vercel |

Seguí los pasos en este orden.

## 1. MongoDB Atlas (unos 5 minutos)

1. Creá una cuenta en https://www.mongodb.com/cloud/atlas/register.
2. Elegí **Create cluster**, con el plan **M0 Free**.
3. En **Database Access → Add New Database User**, creá un usuario y una contraseña. Guardalos.
4. En **Network Access → Add IP Address**, elegí **Allow access from anywhere** (`0.0.0.0/0`).
5. En **Database → Connect → Drivers**, copiá la URI y reemplazá `<password>`.
   Agregá `joblu` antes del `?`:
   `mongodb+srv://usuario:clave@cluster0.xxxxx.mongodb.net/joblu?retryWrites=true&w=majority`

## 2. Backend en Render (unos 5 minutos)

1. Entrá a https://render.com con tu cuenta de GitHub.
2. Elegí **New → Blueprint** y seleccioná el repositorio `Tesis-Joblu` y la rama `main`.
3. Render lee `render.yaml` y te pide estas variables:
   - `MONGODB_URI`: la URI del paso 1.
   - `AI_API_KEY`: tu clave de Google Gemini, que sacás gratis en https://aistudio.google.com/apikey.
   - `FRONTEND_URL`: por ahora poné `http://localhost:5173`. La cambiás en el paso 4.
   - `JWT_SECRET` no se pide porque Render la genera solo.
4. Elegí **Apply** y esperá a que termine el deploy, que tarda unos minutos porque descarga Chrome.
5. Copiá la URL del servicio, por ejemplo `https://joblu-backend.onrender.com`.
   Para comprobar que funciona, abrí `https://joblu-backend.onrender.com/api/health`.
   Tiene que mostrar `{"ok":true}`.

## 3. Frontend en Vercel (unos 3 minutos)

1. Entrá a https://vercel.com con tu cuenta de GitHub.
2. Elegí **Add New → Project** e importá `Tesis-Joblu`.
3. En **Root Directory** elegí `frontend`. El framework, Vite, se detecta solo.
4. En **Environment Variables** agregá:
   - `VITE_API_URL` = la URL de Render, sin `/` al final.
5. Elegí **Deploy** y copiá la URL que te da, por ejemplo `https://tesis-joblu.vercel.app`.

## 4. Conectar los dos

En Render, entrá a **joblu-backend → Environment** y cambiá `FRONTEND_URL` por la URL de Vercel.
Guardá los cambios. El backend se reinicia solo.

A partir de ahí, cada `git push` a `main` vuelve a publicar los dos automáticamente.

## Limitaciones del plan gratis

- **El backend se apaga** después de 15 minutos sin uso. La primera visita después de eso tarda entre 30 y 50 segundos. Antes de una presentación, abrí la página unos minutos antes.
- **Los archivos subidos se pierden.** Las fotos de perfil y los CV de la carpeta `uploads/` se borran en cada reinicio o deploy de Render. Para que sean permanentes hay que guardarlos en un servicio externo, como Cloudinary.
- **La memoria es de 512 MB.** Si la generación de PDF con Puppeteer falla por falta de memoria, hay que pasar al plan Starter de Render.
