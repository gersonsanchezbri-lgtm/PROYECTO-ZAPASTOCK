flutter run# ZapaStock (Flutter) — Guía paso a paso para abrirlo y ejecutarlo

Pensada para principiantes y para Mac. Marca cada paso cuando lo termines.
El paquete de la app será **`com.zapastock.zapastock`** (así se evita el choque con `zapastockapp`).

---
## PARTE 1 · Instalar Flutter (una sola vez)

1. **Android Studio** (ya lo tienes). Ábrelo → menú **Android Studio → Settings… → Plugins** → busca **Flutter** → *Install* (instala también *Dart*) → reinicia Android Studio.
2. **Flutter SDK**: entra a https://docs.flutter.dev/install , elige *macOS* → *Android* y descarga el zip (Apple Silicon o Intel según tu Mac).
3. Descomprímelo en `~/development/` (queda `~/development/flutter`).
4. Abre **Terminal** y pega (agrega Flutter a tu PATH):
   ```
   echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.zshrc
   ```
   Cierra y vuelve a abrir Terminal.
5. Comprueba: `flutter --version` (debe mostrar la versión).
6. Acepta licencias de Android: `flutter doctor --android-licenses` (responde `y` a todo).
7. Revisa: `flutter doctor`. Lo importante es ✓ en **Flutter** y **Android toolchain**. (Xcode/Chrome no hacen falta.)

---
## PARTE 2 · Abrir el proyecto

1. Descomprime `ZapaStock_Flutter.zip` → carpeta **`zapastock`** (tiene `lib/`, `pubspec.yaml` y `tool/`).
2. En Terminal escribe `cd ` (con espacio), **arrastra la carpeta `zapastock` a la ventana de Terminal** y pulsa Enter.
3. Crea la parte Android del proyecto (solo Android):
   ```
   flutter create --platforms=android --org com.zapastock .
   ```
   (No borra tu código. Crea la carpeta `android/`.)
4. Borra el test de ejemplo (no lo usamos): `rm -rf test`
5. Descarga las librerías: `flutter pub get`  (necesita internet; tarda un poco).
6. Abre en Android Studio: **File → Open** → elige la carpeta `zapastock`.

---
## PARTE 3 · Firebase (usa tu MISMO proyecto de Firebase de antes)

Authentication y Firestore **ya los activaste**. Solo falta:

### 3.1 Registrar la app Flutter
1. https://console.firebase.google.com → tu proyecto → ⚙️ **Configuración del proyecto** → **Tus apps** → **Agregar app → Android**.
2. Nombre del paquete: `com.zapastock.zapastock` (exacto). Registrar.
3. **Descarga `google-services.json`** y cópialo a: `zapastock/android/app/google-services.json` (dentro de `app`, junto a `build.gradle.kts`).
4. En Firebase pulsa *Siguiente* hasta terminar (no copies el código que muestra).
> Si dice "ya existe una app con este paquete", entra a ⚙️ → *Tus apps* y descarga el archivo de esa app.

### 3.2 Reglas de seguridad (reemplazan las anteriores)
Firebase → **Firestore Database → Reglas** → borra todo → pega el contenido de **`firestore.rules`** → **Publicar**.

### 3.3 Crear tu cuenta de ADMINISTRADOR (solo se hace aquí, no en la app)
1. Firebase → **Authentication → Usuarios → Agregar usuario** → correo y contraseña de admin → copia su **UID**.
2. **Firestore Database → Datos → Iniciar colección** (o abrir `usuarios`):
   - ID del documento: **pega el UID**
   - Campos (tipo *string*): `correo` = el correo, `nombre` = tu nombre, `rol` = **ADMIN** (en mayúsculas).
3. Los **clientes** se registran solos desde la app (botón "Regístrate").

---
## PARTE 4 · Preparar Android (automático)

En Terminal, dentro de la carpeta `zapastock`:
```
dart tool/preparar_android.dart
```
(Es un pequeño ayudante escrito en Dart, que ya viene con Flutter. **No hace falta Python** y no forma parte de la app: solo configura la carpeta `android/`.) Hace por ti: activa Google Services, sube minSdk a 24, agrega permisos de internet y GPS, y revisa que `google-services.json` coincida con el paquete. Debe terminar en **Listo.** (si ves `[!!]` lee el aviso).

**¿Prefieres hacerlo a mano?** (opcional, solo si el ayudante muestra `[!!]` en esos pasos)
- `android/app/build.gradle.kts`: dentro de `plugins { }` agrega `id("com.google.gms.google-services")`, y cambia `minSdk = flutter.minSdkVersion` por `minSdk = 24`.
- `android/settings.gradle.kts`: dentro de `plugins { }` agrega `id("com.google.gms.google-services") version "4.5.0" apply false`.
- `android/app/src/main/AndroidManifest.xml`: antes de `<application` agrega los permisos `INTERNET`, `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`; y justo dentro de `<application ...>` agrega `<meta-data android:name="com.google.android.geo.API_KEY" android:value="TU_CLAVE"/>`.

---
## PARTE 5 · Google Maps (para el mapa) — puedes dejarlo para después
Sin esto la app funciona, pero el **mapa sale gris** (el GPS y las direcciones sí funcionan).
1. https://console.cloud.google.com → mismo proyecto de Firebase → **APIs y servicios → Biblioteca → "Maps SDK for Android" → Habilitar** (pide cuenta de facturación; el uso normal de móvil entra en la cuota gratuita).
2. **Credenciales → Crear credenciales → Clave de API** → copia la clave.
3. (Recomendado) restringe la clave: *Apps de Android* → paquete `com.zapastock.zapastock` + tu SHA-1. SHA-1 de pruebas:
   ```
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
   ```
4. Pon la clave en el proyecto: `dart tool/preparar_android.dart TU_CLAVE`

---
## PARTE 6 · Ejecutar
**Emulador:** Android Studio → *Device Manager* → *Create Device* (Pixel, imagen con **Google Play**) → ▶.
**Tu celular:** Ajustes → Acerca del teléfono → toca 7 veces *Número de compilación* → Opciones de desarrollador → *Depuración USB* → conecta el cable y acepta.

Luego, en Terminal (en la carpeta `zapastock`):
```
flutter run
```
(o el botón ▶ de Android Studio). La primera vez tarda varios minutos.

---
## PARTE 7 · Primera prueba (en este orden)
1. Entra con tu **admin** (botón "PARA ADMINISTRADORES →") → pestaña **Inventario** → **Cargar ejemplos**.
2. Cierra sesión (🚪) → **Regístrate** como cliente → mira la **Tienda**.
3. Agrega al carrito → **Continuar** → **Mi ubicación (GPS)** o **Elegir en mapa** → **Confirmar compra** → verás tu **Boleta**. (Perfil → *Mis compras* la guarda.)
4. **Reventa → + Vender**: foto, datos, punto de encuentro → **Continuar al pago** → **Pagar** → queda **EN REVISIÓN** (en *Mis ventas*).
5. Entra como admin → **Reventas → En revisión** → abre y **Aprobar**.
6. Con otro cliente: la publicación aparece en **Reventa → Explorar**; prueba **Cerca de mí**, **WhatsApp** y **Cómo llegar**.
7. **Sin internet:** activa modo avión → la app sigue mostrando catálogo, reventas, carrito y sesión; las compras/publicaciones quedan en cola y se envían al volver la red.

---
## Qué usa cada cosa
| Función | Dónde |
|---|---|
| Login / registro | Firebase Authentication (`lib/services/auth_service.dart`) |
| Roles cliente/admin | Firestore `usuarios/{uid}.rol` |
| Catálogo y stock | Firestore `zapatillas` |
| Reventa + aprobación + pago de tarifa | Firestore `reventas` (estado: PENDIENTE_PAGO → EN_REVISION → APROBADA/RECHAZADA → VENDIDA) |
| Boletas | Firestore `pedidos` |
| GPS | `geolocator` + `geocoding` (`lib/services/ubicacion_service.dart`) |
| Mapas | `google_maps_flutter` (`lib/widgets/mapa.dart`) |
| Datos sin internet | Caché de Firestore + `shared_preferences` (sesión y carrito) |
| Tarifa de publicación | `kTarifaPublicacion` en `lib/screens/reventa_pago_screen.dart` (hoy S/ 10.00) |

---
## Problemas frecuentes
| Síntoma | Solución |
|---|---|
| `flutter: command not found` | Repite Parte 1 paso 4 y reabre Terminal. |
| `No matching client found for package name` | `google-services.json` es de otra app. Debe ser la de `com.zapastock.zapastock` (el ayudante `dart tool/preparar_android.dart` te lo dice). |
| `File google-services.json is missing` | Cópialo en `android/app/`. |
| Error de `minSdkVersion` | Ejecuta de nuevo `dart tool/preparar_android.dart`. |
| Login: "configuration not found" | Falta habilitar *Correo/contraseña* en Authentication. |
| "permission-denied" / datos no cargan | Reglas sin publicar (3.2) o tu usuario no tiene documento en `usuarios`. |
| Admin entra como cliente | El campo `rol` debe ser exactamente `ADMIN` en el documento con tu UID. |
| Mapa gris | Parte 5 (clave, API habilitada, paquete/SHA-1). |
| El GPS no responde en el emulador | En el emulador: `⋯ → Location` y pon una ubicación; acepta el permiso. |
| `flutter pub get` falla por versiones | Copia el mensaje completo y envíamelo. |

## Nota importante sobre el pago
El pago de la tarifa y el de la compra son **simulados** (para practicar el flujo completo). Para cobrar de verdad hay que integrar una pasarela (p. ej. Culqi, Niubiz o Mercado Pago) y confirmar el pago desde un servidor (Cloud Function), no desde la app.
