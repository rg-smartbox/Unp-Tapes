# SNDWV — Guía de Configuración
## Firebase + GitHub Pages

---

## PASO 1 — Crear proyecto Firebase

1. Ve a https://console.firebase.google.com
2. Clic en "Agregar proyecto" → ponle un nombre (ej: `sndwv-musica`)
3. Desactiva Google Analytics (opcional) → Crear proyecto

---

## PASO 2 — Activar servicios

### Authentication
1. Menú izquierdo → Build → **Authentication**
2. "Comenzar" → pestaña "Sign-in method"
3. Habilitar **Correo electrónico/contraseña**

### Firestore Database
1. Menú izquierdo → Build → **Firestore Database**
2. "Crear base de datos" → **Modo de prueba** (30 días gratis para probar)
3. Elegir región → Listo

### Storage
1. Menú izquierdo → Build → **Storage**
2. "Comenzar" → **Modo de prueba**
3. Elegir región → Listo

---

## PASO 3 — Reglas de seguridad de Storage

En Firebase Console → Storage → Pestaña "Rules", pega esto:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /artists/{userId}/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

---

## PASO 4 — Reglas de Firestore

En Firebase Console → Firestore → Pestaña "Rules", pega esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artists/{userId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == userId;

      match /tracks/{trackId} {
        allow read: if true;
        allow write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

---

## PASO 5 — Obtener credenciales

1. Firebase Console → ⚙ Configuración del proyecto
2. Scroll abajo → "Tus apps" → clic en **</>** (Web)
3. Registrar app con cualquier nombre
4. Copia el objeto `firebaseConfig`

---

## PASO 6 — Pegar credenciales en los archivos

Abre **index.html** y **dashboard.html** y busca este bloque (está en ambos):

```javascript
const firebaseConfig = {
  apiKey:            "TU_API_KEY",
  authDomain:        "TU_PROYECTO.firebaseapp.com",
  ...
};
```

Reemplaza con tus valores reales. Son los mismos en los dos archivos.

---

## PASO 7 — Subir a GitHub Pages

```bash
# 1. Crea un repo en github.com (puede ser privado o público)

# 2. En tu carpeta con index.html y dashboard.html:
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main

# 3. En GitHub → Settings → Pages
#    Source: Deploy from a branch → main → / (root) → Save
```

Tu sitio estará en: `https://TU_USUARIO.github.io/TU_REPO/`

---

## PASO 8 — Agregar dominio autorizado en Firebase

1. Firebase Console → Authentication → Settings → **Authorized domains**
2. Agregar: `TU_USUARIO.github.io`

---

## Estructura de archivos

```
tu-repo/
├── index.html       ← página pública (todos los artistas)
└── dashboard.html   ← panel de artista (login/registro/gestión)
```

---

## Flujo de uso

1. Artista va a `dashboard.html` → se registra
2. Sube sus tracks con portada e imagen de perfil
3. Todo aparece automáticamente en `index.html`
4. Los visitantes escuchan y descargan sin necesidad de cuenta

---

## Costo

- Firebase Spark (plan gratuito):
  - Storage: **5 GB gratis**
  - Firestore: **1 GB gratis**
  - Auth: **ilimitado**
- GitHub Pages: **gratis**

Para una plataforma pequeña de artistas independientes, el plan gratuito es más que suficiente.
