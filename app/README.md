# App ZÜRS

App de ZÜRS: tienda (ERA-01 y lo que está en el taller), los 23 dorsales, feed vertical de mentalidad con vídeos y la libélula, chat global «Vestuario», buzón de ideas con premio (50 % o envío gratis) y panel del dueño. Frase cada hora y cita del día.

Icono de la app: `resources/icon.png` (el logo MZ). Genera todos los tamaños con `npx @capacitor/assets generate`.

Todo el código está en `www/index.html`. Capacitor lo convierte en app de iOS y Android.

## Antes de subirla a las tiendas: lo que falta

1. **Base de datos propia.** En la versión de claude.ai, el chat, las ideas y las reservas usan la base de datos de Claude, que solo funciona dentro de claude.ai. En la app de las tiendas hay que cambiarla por un servidor propio (recomendado: Supabase, tiene plan gratis), con inicio de sesión de clientes y moderación del chat.
2. **Panel del dueño:** con Supabase, protégelo con usuario y contraseña.
3. **Política de privacidad**: las tiendas la exigen porque la app pide nombre e Instagram. Puedes reutilizar la de tu web ZÜRS Madrid.

## Cuentas que necesitas

- **Apple Developer Program**: de pago (cuota anual). Necesitas un Mac con Xcode para compilar la app de iPhone.
- **Google Play Console**: pago único. Basta con Android Studio en cualquier ordenador.

## Pasos para generar las apps

Necesitas Node.js instalado.

```bash
npm install
npm run add:android      # crea el proyecto Android
npm run add:ios          # crea el proyecto iOS (solo en Mac)
npm run sync             # copia www/ dentro de las apps
npm run android          # abre Android Studio -> Build > Generate Signed Bundle
npm run ios              # abre Xcode -> Product > Archive
```

Cada vez que cambies `www/index.html`, vuelve a ejecutar `npm run sync`.

## Aviso sobre la App Store

Apple rechaza apps que son solo una web metida en una app (norma 4.2, funcionalidad mínima). Para que la acepten, añade funciones propias de app antes de enviarla: notificaciones (aviso cuando abra la preventa, frase del día), inicio de sesión de clientes y la base de datos real.
