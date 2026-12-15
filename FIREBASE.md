# Configurar la nube (Firebase) para ver los datos en cualquier dispositivo

Con Firebase, cada usuario entra con su correo y contraseña y ve la información que ya cargó, en la computadora o en el celular. Es gratis para este uso.

## 1. Crear el proyecto
1. Entra a https://console.firebase.google.com con una cuenta de Google y toca **Crear un proyecto** (por ejemplo `fraiche-comercial`). Google Analytics no hace falta.
2. En el proyecto, toca el ícono **</>** (Web) para registrar una app web. Ponle un nombre y **no** marques Firebase Hosting.
3. Firebase muestra un bloque `firebaseConfig`. Copia los valores `apiKey`, `authDomain`, `projectId` y `appId`. No son secretos: están hechos para ir dentro de la página.

## 2. Activar el acceso con correo
1. Menú **Authentication** → **Comenzar** → pestaña **Método de acceso** → **Correo electrónico/contraseña** → Habilitar → Guardar.
2. Pestaña **Configuración** → **Acciones del usuario**: desmarca **Habilitar creación (registro)**, para que solo tú puedas crear usuarios.
3. Pestaña **Configuración** → **Dominios autorizados**: agrega `fraiche-ecuador.github.io`.
4. Pestaña **Usuarios** → **Agregar usuario**: escribe el correo y una contraseña para cada persona que usará el aplicativo.

## 3. Crear la base de datos
1. Menú **Firestore Database** → **Crear base de datos** → ubicación `southamerica-east1` (o la que sugiera) → modo **producción**.
2. Pestaña **Reglas**, reemplaza todo por esto y toca **Publicar**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{uid}/{doc=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Con estas reglas, cada usuario solo puede leer y escribir sus propios datos.

## 4. Poner los datos en el aplicativo
En `index.html`, busca la línea `const FIREBASE={apiKey:'',authDomain:'',projectId:'',appId:''};` y llena los cuatro valores.
Mientras esa línea esté vacía, el aplicativo sigue guardando los datos solo en el navegador.
