# «¿Qué comemos?» — versión para Netlify + Firebase

## Archivos
- `index.html` — la app (misma de siempre; solo cambia dónde guarda los datos).
- `firebase-config.js` — configuración del proyecto quecomemos-6f8be (ya puesta).
- `firebase-app-compat.js`, `firebase-firestore-compat.js` — librería de Firebase 10.14.1.
- `firestore.rules` — reglas de seguridad para pegar en Firestore.
- `cargar-datos.html` + `datos-iniciales.js` — carga única de los 119 restaurantes y 3 visitas.
- `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — nombre e ícono al instalarla.
- `netlify/functions/leer-cuenta.mjs`, `package.json`, `package-lock.json` — función que lee la foto
  en «Dividir la cuenta». Usa el AI Gateway de Netlify (sin clave propia) y gasta créditos del plan.
  Topes: 12 lecturas al día y 40 al mes; se cambian con las variables `CUENTA_TOPE_DIA` y
  `CUENTA_TOPE_MES` en Netlify (0 apaga el lector; escribir la cuenta a mano sigue funcionando).
  Una lectura que falla sin llegar al modelo no cuenta. Después de publicar, abre
  `https://TU-SITIO.netlify.app/api/leer-cuenta`: `{"listo":true}` dice que el lector tiene su clave
  (no gasta créditos de lectura). Si dice `false`, espera unos minutos y vuelve a abrirla.

## Pasos
1. **Firestore**: en la consola de Firebase, proyecto quecomemos-6f8be > Compilación >
   Firestore Database > Crear base de datos (modo producción). Si ya la creaste, sigue.
2. **Reglas**: pestaña Reglas > borra lo que hay > pega el contenido de `firestore.rules` > Publicar.
3. **Código de acceso**: pestaña Datos > Iniciar colección > ID de colección `groups` >
   ID de documento `COMIDA2026` > campo `active`, tipo boolean, valor `true` > Guardar.
4. **GitHub**: crea un repositorio nuevo y sube todos los archivos de esta carpeta
   (los archivos sueltos, no la carpeta dentro de otra).
5. **Netlify**: Add new site > Import an existing project > elige el repositorio > Deploy.
   Luego cambia el nombre del sitio (por ejemplo `quecomemos`).
6. **Datos**: abre `https://TU-SITIO.netlify.app/cargar-datos.html`, escribe `COMIDA2026`
   y toca «Cargar datos». Se hace una sola vez.
7. Abre `https://TU-SITIO.netlify.app/`, escribe el código y listo. Comparte enlace y código
   con tus amigos. En Android: menú del navegador > Instalar app / Agregar a pantalla de inicio.

## Para tener en cuenta
- Todos los que tengan el código ven y editan la misma lista y las mismas visitas.
- El código es la única llave: quien lo tenga puede agregar, editar y borrar.
- Para cambiar el código hay que crear otro documento en `groups` y volver a cargar los datos.
