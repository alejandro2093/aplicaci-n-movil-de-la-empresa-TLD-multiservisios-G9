# Publicar en Firebase Hosting (Ionic/Angular)

## 1) Iniciar sesion

```powershell
npx firebase-tools login --no-localhost
```

Si se abre un enlace, autorizas tu cuenta y pegas el codigo en la terminal.

## 2) Verificar proyecto activo

```powershell
npx firebase-tools use app-ionic-89cb8
```

## 3) Construir y desplegar

```powershell
npm run hosting:deploy
```

## 4) Compartir enlace

Al finalizar veras URLs como:

- `https://app-ionic-89cb8.web.app`
- `https://app-ionic-89cb8.firebaseapp.com`

Comparte cualquiera de esas dos.

## 5) Publicar cambios futuros

Cada vez que hagas cambios:

```powershell
npm run hosting:deploy
```

## 6) Publicar seguridad de Firestore (roles y permisos)

Cuando cambies reglas o indices:

```powershell
npx firebase-tools deploy --only firestore:rules
npx firebase-tools deploy --only firestore:indexes
```
