# Firebase Setup

## 1) Pegar tu configuracion

Completa estos archivos:

- `src/environments/environment.ts`
- `src/environments/environment.prod.ts`

Dentro de `firebase`:

```ts
firebase: {
  apiKey: '...',
  authDomain: '...',
  projectId: '...',
  storageBucket: '...',
  messagingSenderId: '...',
  appId: '...',
  measurementId: '...'
}
```

## 2) Activar Authentication

En Firebase Console:

1. Ve a `Authentication`.
2. Habilita `Email/Password`.

## 3) Cloud Firestore

Crear base en modo produccion (o test temporal).

Colecciones usadas por la app:

- `users` (doc id = `uid`)
- `orders`
- `supportMessages`

## 4) Primer usuario admin

1. Registra un usuario desde la app.
2. En Firestore, abre `users/{uid}`.
3. Cambia `role` a `admin`.

Luego, ese admin ya puede crear nuevos usuarios desde `Gestion de Usuarios` sin cerrar su propia sesion.

Roles soportados:

- `client` (usuario normal)
- `admin` (control total)
- `driver` (opcional, solo si usas reparto interno)

## 5) Reglas de Firestore (obligatorio para roles)

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() {
      return request.auth != null;
    }

    function isOwnUser(userId) {
      return signedIn() && request.auth.uid == userId;
    }

    function hasUserProfile() {
      return signedIn() && exists(/databases/$(database)/documents/users/$(request.auth.uid));
    }

    function role() {
      return hasUserProfile()
        ? get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role
        : null;
    }

    function isAdmin() {
      return role() == 'admin';
    }

    match /users/{userId} {
      allow read: if isOwnUser(userId) || isAdmin();
      allow create: if (isOwnUser(userId)
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.role == 'client')
        || (isAdmin()
          && request.resource.data.uid == userId
          && request.resource.data.role in ['client', 'admin', 'driver']
          && (!request.resource.data.keys().hasAny(['availability'])
            || request.resource.data.availability in ['available', 'busy']));
      allow update: if isAdmin()
        || (isOwnUser(userId)
          && request.resource.data.uid == resource.data.uid
          && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['uid', 'role', 'availability', 'createdAt']));
      allow delete: if isAdmin();
    }

    match /orders/{orderId} {
      allow create: if signedIn()
        && role() == 'client'
        && request.resource.data.clientId == request.auth.uid
        && request.resource.data.status == 'pending';
      allow read: if isAdmin() || (signedIn() && resource.data.clientId == request.auth.uid);
      allow update, delete: if isAdmin();
    }

    match /supportMessages/{messageId} {
      allow create: if signedIn() && request.resource.data.userId == request.auth.uid;
      allow read: if isAdmin() || (signedIn() && resource.data.userId == request.auth.uid);
      allow update, delete: if isAdmin();
    }
  }
}
```

## 6) Desplegar reglas e indices

Este proyecto ya tiene:

- `firestore.rules`
- `firestore.indexes.json`
- `firebase.json` configurado para ambos

Comandos:

```powershell
npx firebase-tools deploy --only firestore:rules
npx firebase-tools deploy --only firestore:indexes
```

## 7) Correr la app

```powershell
npm start
```

Android:

```powershell
npx cap sync android
npx cap open android
```
