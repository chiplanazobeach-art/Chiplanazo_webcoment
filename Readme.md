# Chiplanazo — Módulo de Comentarios (`Chiplanazo_webcoment`)

Componente web (HTML/JS) para mostrar y recibir reseñas moderadas de clientes en la app de **Chiplanazo**, con espacio para respuesta del local.

## Integración
- **App principal:** `chiplanazo-beach-app.netlify.app`
- **Base de datos:** Firebase Firestore
- **Colección:** `comentarios_chiplanazo`

## Campos esperados por documento
- `autor` (string): nombre o apodo del cliente
- `calificacion` (number): puntaje (ej. 1 a 5)
- `comentario` (string): texto de la reseña
- `respuestaDueño` (string | null): respuesta de Chiplanazo
- `aprobado` (boolean): control de moderación antes de mostrar en público
- `creadoEn` (timestamp): fecha de envío

## Notas de seguridad y publicación
- Si el repositorio es **público**, no incluir secretos ni claves de administración.
- Validar en las **Firestore Security Rules** el formato de los campos, límites de longitud y el estado de moderación (`aprobado`).
- Para pruebas aisladas, se puede publicar desde **Settings → Pages** en la rama principal.

## Contacto y canales de Chiplanazo
- **WhatsApp:** 2262-219436
- **Instagram:** @chiplanazo_beach
- **Facebook:** @chiplanazobeach
- **Correo:** chiplanazobeach@gmail.com
- **Zona:** Necochea y Quequén
