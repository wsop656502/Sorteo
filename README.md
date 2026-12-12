# Sorteo360 — MVP

## 1. Supabase
Crea un proyecto en https://supabase.com. En SQL Editor ejecuta una sola vez todo `supabase/schema.sql`. En Project Settings / API (o Connect) copia URL y clave publishable/anon. Nunca uses service_role en el frontend.

## 2. Google OAuth
En https://console.cloud.google.com crea un proyecto y configura Google Auth Platform (branding, audience y data access: openid, email, profile). Crea un cliente OAuth de tipo Web application. En Supabase Authentication > Providers > Google copia la callback URL que muestra Supabase (normalmente https://PROJECT.supabase.co/auth/v1/callback) y agrégala a Authorized redirect URIs de Google. Copia client ID y secret en Supabase y habilita Google. Si Google está en Testing agrega las cuentas de prueba; para usuarios externos configura producción según Google. En Supabase Authentication > URL Configuration configura Site URL y Redirect URLs para localhost:3000 y tu dominio Vercel exacto.

## 3. Local
Instala Node.js 22. Copia .env.example a .env.local y completa las dos variables. Ejecuta `npm install`, `npm run dev` y abre http://localhost:3000. Inicia sesión con Google. No registres negocio con la cuenta owner.

## 4. Owner
En Supabase Authentication > Users copia el UUID de tu cuenta tras iniciar sesión. En SQL Editor ejecuta `insert into public.owners(id) values ('UUID-DE-TU-CUENTA');` sustituyendo el UUID. Recarga la web. Nunca permitas que usuarios se asignen este rol.

## 5. GitHub y Vercel
Crea un repositorio privado en GitHub. En la carpeta del proyecto ejecuta `git init`, `git add .`, `git commit -m "Sorteo360 MVP"`, `git branch -M main`, `git remote add origin URL_DE_TU_REPO`, `git push -u origin main`. En https://vercel.com importa el repositorio, selecciona Next.js y agrega las dos variables de .env.example con valores reales. Deploy. Actualiza Site URL y Redirect URLs en Supabase con el dominio HTTPS final. Prueba Google desde ese dominio. Los pushes a main despliegan cambios automáticamente. El esquema SQL se aplica por separado en Supabase.

## 6. Pruebas obligatorias
Con dos cuentas Google distintas del owner, solicita acceso para dos negocios. Comprueba que antes de aprobar no pueden emitir; aprueba uno y crea un sorteo; genera un ticket, repite comprobante (debe fallar), agota el cupo, suspende el local y comprueba bloqueo. Verifica aislamiento entre locales y que un local no pueda invocar RPC administrativas. Abre el enlace público sin sesión: no debe mostrar datos personales. Cierra sorteo y verifica que no se emiten tickets; sortea y comprueba que no se puede repetir. Revisa el ganador en Supabase tickets por UUID si no aparece entre los 200 recientes.

## Límites y decisiones
MVP no ejecutado ni probado contra servicios reales. Una cuenta por local, aprobación manual, cupo por sorteo, un ticket por comprobante por local, un ganador definitivo, teléfonos ecuatorianos. WhatsApp abre un mensaje, no lo envía automáticamente. El enlace público usa UUID aleatorio y no expone datos personales. No hay QR, invitaciones, exportación, paginación completa, anulación ni auditoría independiente todavía. La factura es declarada por el operador; no se verifica contra un sistema de ventas. Un operador autorizado podría inventar comprobantes hasta su cupo. No hay garantía de entrega de WhatsApp. Añade aviso de privacidad, consentimiento o base legal aplicable, reglas del sorteo y política de retención antes de operar. Verifica términos de planes gratuitos: Vercel Hobby se orienta a uso personal no comercial; para uso comercial puede requerirse Pro u otro hosting autorizado. Supabase Free tiene límites y posibles pausas. No se han comprobado tarifas actuales.
