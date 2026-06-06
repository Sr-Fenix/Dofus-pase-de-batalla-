# ⚔️ Pase de Batalla — Dofus Retro

Sistema completo de Battle Pass para gremios de Dofus Retro.  
Hospedado en **GitHub Pages** (gratis) con **Firebase** como base de datos (gratis).

---

## 📁 Archivos del proyecto

```
dofus-battlepass/
├── index.html       ← Pantalla de login / entrada
├── battlepass.html  ← Vista de cada integrante
├── admin.html       ← Panel del líder (ve el progreso de todos)
└── README.md        ← Este archivo
```

---

## 🚀 PASO 1 — Crear el repositorio en GitHub

1. Ve a https://github.com y crea una cuenta si no tienes una.
2. Haz clic en **"New repository"**.
3. Nómbralo: `dofus-battlepass`
4. Déjalo en **Public**.
5. Haz clic en **"Create repository"**.
6. Sube los 4 archivos (index.html, battlepass.html, admin.html, README.md).
   - Puedes arrastrarlos directamente en la página del repositorio.
7. Ve a **Settings → Pages**.
8. En "Source" selecciona **"main"** y carpeta **"/ (root)"**.
9. Guarda. En 1-2 minutos tu sitio estará en:
   `https://TU_USUARIO.github.io/dofus-battlepass/`

---

## 🔥 PASO 2 — Crear el proyecto en Firebase

1. Ve a https://console.firebase.google.com
2. Haz clic en **"Agregar proyecto"**.
3. Nombre del proyecto: `dofus-battlepass` (o el que quieras).
4. Desactiva Google Analytics (no es necesario) → **Crear proyecto**.
5. Espera que se cree y haz clic en **Continuar**.

---

## 🗄️ PASO 3 — Crear la base de datos Firestore

1. En el menú izquierdo de Firebase, haz clic en **"Firestore Database"**.
2. Haz clic en **"Crear base de datos"**.
3. Selecciona **"Comenzar en modo de prueba"** → Siguiente.
4. Elige la ubicación más cercana (ej: `us-central`) → **Listo**.

---

## 🔐 PASO 4 — Configurar reglas de seguridad en Firestore

En Firestore, ve a la pestaña **"Reglas"** y reemplaza todo con esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /players/{playerId} {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

Haz clic en **Publicar**.

> ⚠️ Estas reglas son simples para empezar. Cuando el gremio crezca,
> puedes agregar autenticación real.

---

## ⚙️ PASO 5 — Obtener la configuración de Firebase

1. En Firebase, haz clic en el ícono ⚙️ (engranaje) → **"Configuración del proyecto"**.
2. Baja hasta **"Tus apps"** y haz clic en el ícono **`</>`** (Web).
3. Registra la app con el nombre `battlepass` → **Registrar app**.
4. Copia el bloque `firebaseConfig` que aparece. Se ve así:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "dofus-battlepass-xxxxx.firebaseapp.com",
  projectId: "dofus-battlepass-xxxxx",
  storageBucket: "dofus-battlepass-xxxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

---

## ✏️ PASO 6 — Pegar la configuración en los 3 archivos HTML

En cada uno de los 3 archivos (index.html, battlepass.html, admin.html),
busca este bloque y reemplázalo con tu configuración real:

```javascript
// ── REEMPLAZA CON TU CONFIG FIREBASE ──
const firebaseConfig = {
  apiKey:            "TU_API_KEY",
  authDomain:        "TU_PROJECT.firebaseapp.com",
  projectId:         "TU_PROJECT_ID",
  storageBucket:     "TU_PROJECT.appspot.com",
  messagingSenderId: "TU_SENDER_ID",
  appId:             "TU_APP_ID"
};
// ──────────────────────────────────────
```

Guarda los archivos y vuelve a subirlos a GitHub.

---

## 🔑 PASO 7 — Cambiar la contraseña del líder

En `index.html`, busca esta línea y cambia la contraseña:

```javascript
const ADMIN_KEY = "lider2024";  // ← Cámbiala por algo secreto
```

---

## 📤 PASO 8 — Compartir con el gremio

Comparte este enlace con tus integrantes:

```
https://TU_USUARIO.github.io/dofus-battlepass/
```

Cada jugador:
1. Entra al link.
2. Escribe su nombre de personaje exacto.
3. Marca sus misiones completadas → se guardan automáticamente en la nube.

Tú como líder:
1. Entras al mismo link.
2. Haces clic en **"Acceso Líder del Gremio"**.
3. Escribes la contraseña secreta.
4. Ves el progreso de todos los integrantes en tiempo real.

---

## 📋 Notas importantes

- El progreso se guarda automáticamente 1.2 segundos después de marcar una misión.
- Si un integrante borra el caché del navegador pero recuerda su nick exacto, recupera su progreso.
- Firebase gratuito soporta hasta **1 GB de datos** y **50.000 lecturas/día** → más que suficiente para un gremio.
- La contraseña del líder es simple (prompt de JS). No es ultra-segura, pero funciona para un gremio de confianza.

---

## ❓ Problemas comunes

| Problema | Solución |
|---|---|
| "Error al conectar con Firebase" | Verifica que pegaste el firebaseConfig correcto en los 3 archivos |
| La página no carga en GitHub Pages | Espera 2-3 minutos después de activar Pages |
| No veo integrantes en el panel del líder | Asegúrate que las reglas de Firestore estén publicadas |
| Un integrante perdió su progreso | Debe entrar con el mismo nick exacto (mayúsculas importan) |

---

*⚔️ Temporada I — Dofus Retro Battle Pass*
