# Lumina Salon Boutique — Demo Premium

Sitio de una sola página (`index.html`), sin build ni backend, pensado como
**demo de ventas** para mostrar a dueños de estéticas/spas/barberías y, una
vez aprobado, adaptarlo rápido a los datos reales de cada cliente.

Vive en la raíz del repositorio y se despliega tal cual (sin paso de build)
en Vercel/GitHub Pages/Netlify o cualquier hosting estático. La URL de
referencia usada en el SEO (`canonical`, Open Graph, `sitemap.xml`,
`robots.txt`) es `https://enestalologramos.vercel.app/` — cámbiala en esos
archivos si el dominio final es otro.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa: hero, servicios, equipo, paquetes, testimonios, promociones, contacto, reservas, FAQ, galería. |
| `servicios.html` | Catálogo de servicios en detalle (sub-servicios, precio y duración de cada uno). Página aparte para no sobrecargar la principal; enlazada desde el footer ("Catálogo completo"). Sus botones "Reservar" abren WhatsApp directo; "Reservar con calendario" manda a `index.html?abrir=reservas`, que abre automáticamente el modal de citas. |
| `privacidad.html` | Aviso de privacidad de referencia (no es asesoría legal). |
| `terminos.html` | Términos de servicio de referencia (no es asesoría legal). |
| `favicon.svg` | Ícono del sitio (también usado en el manifest). |
| `site.webmanifest` | Metadatos PWA básicos (nombre, colores, ícono). |
| `robots.txt` / `sitemap.xml` | SEO técnico. |

## Guía rápida de personalización para un cliente nuevo

Todo lo que hay que tocar para convertir esta demo en el sitio real de un
negocio está concentrado en unos cuantos lugares:

1. **Nombre del negocio, dirección, teléfono, horarios**: sección
   "Visítanos" (`id="contacto"` en `index.html`), el `tel:`/`mailto:` del
   header, el pie de página, y el bloque `application/ld+json` (Schema.org
   `BeautySalon`) cerca del `<head>` — ese JSON es lo que Google usa para el
   SEO local, así que debe quedar sincronizado con el resto del sitio.
2. **WhatsApp**: busca `const WHATSAPP_NUMBER = "525512345678";` cerca del
   final de `index.html` (código de país + número, sin `+` ni espacios). Un
   solo cambio actualiza el botón flotante, el CTA del hero y el flujo de
   reservas.
3. **Correo de confirmación (opcional)**: si el cliente quiere que la
   clienta reciba un correo automático al reservar, sigue las instrucciones
   junto a `EMAILJS_PUBLIC_KEY` en el mismo bloque `<script>` (cuenta
   gratuita en emailjs.com). Mientras esas claves estén vacías, el sitio
   funciona igual, solo sin ese correo.
4. **Horarios de reserva**: `HORARIOS_BASE` (mismo bloque de configuración)
   define los horarios que ofrece el negocio; `OCUPADOS` es donde
   normalmente conectarías un sistema real de reservas (Fresha, Booksy, o
   un backend propio) — hoy trae unos horarios de ejemplo ya ocupados para
   que el calendario no se vea vacío en la demo.
5. **Redes sociales**: enlaces de Instagram/Facebook/TikTok en el footer y
   en "Ver más en Instagram" (sección Galería).
6. **Colores de marca**: variables CSS `--rosa`, `--dorado`, `--negro`, etc.
   al inicio del `<style>`, y la paleta equivalente dentro de
   `tailwind.config` (mismo archivo, un poco más abajo) — hay que
   actualizar ambas para que quede consistente.
7. **Servicios, precios y duraciones**: tarjetas de la sección "Nuestros
   Servicios" y los paquetes de "Experiencias Integrales". Cada tarjeta de
   servicio y de paquete trae su precio, duración aproximada y el texto que
   se manda a WhatsApp (atributo `data-service`) — edítalos juntos.
8. **Equipo**: sección "Conoce al Equipo" — nombres, especialidad y foto de
   cada especialista.
9. **Testimonios**: sección "Lo que dicen nuestras clientas" — son
   **testimonios de ejemplo** (marcados como tal en el propio sitio y sin
   atribuirse a clientas reales por nombre). Sustitúyelos por reseñas reales
   de tus clientas antes de publicar, o por reseñas tomadas de Google con su
   permiso.
10. **Galería**: fotos en la sección "Nuestra Magia en Acción" y los
    "Antes y Después". Todas las imágenes actuales vienen de una
    herramienta de generación de imágenes con IA (`googleusercontent.com`,
    URLs temporales) — hay que sustituirlas por fotos reales del negocio
    subidas al propio repositorio antes de un lanzamiento definitivo.
11. **FAQ**: sección de preguntas frecuentes (modal "FAQ" del menú).
12. **Google Maps y reseñas**: el `src` del `<iframe>` en "Visítanos" usa la
    dirección como texto de búsqueda; cuando el negocio tenga su ficha de
    Google Business, sustitúyelo por el enlace de "Compartir → Insertar un
    mapa" de esa ficha para que aparezcan reseñas reales y el pin exacto.
    El enlace "Déjanos tu reseña en Google" (footer) trae un
    `placeid=REEMPLAZAR_CON_PLACE_ID` de ejemplo — cámbialo por el Place ID
    real de la ficha del negocio.
13. **SEO**: `<title>`, meta description, Open Graph, Twitter Card y
    `canonical` están al inicio de `index.html`; `robots.txt` y
    `sitemap.xml` en la raíz.
14. **Nota de demo**: el sitio marca claramente que es una demostración en
    varios lugares — la franja al inicio del hero ("Demo — contenido,
    precios e imágenes de ejemplo"), la etiqueta "Testimonios de ejemplo",
    "Perfiles de ejemplo" en Equipo, "(ejemplo)" junto a las calificaciones
    de Google, la leyenda bajo las cifras del hero, y la nota discreta del
    footer. Quita todas estas menciones al personalizar el sitio para un
    cliente real (búscalas por el texto "ejemplo" o "demostración").

## Cómo funciona la reserva de citas

No hay backend. El modal de reservas (calendario + horarios + datos de
contacto) arma un mensaje con nombre, teléfono, servicio, fecha y hora, y
lo abre directo en WhatsApp (`wa.me`) listo para enviar al número
configurado arriba. Es la forma más rápida de tener algo funcional sin
servidor; si el negocio crece, lo natural es migrar a un sistema real de
reservas (Fresha, Booksy, o un backend propio con Google Sheets/Apps
Script). El correo de confirmación por EmailJS (opcional, punto 3 arriba)
es un paso intermedio entre "solo WhatsApp" y un backend completo.

## Nota sobre rendimiento

El sitio usa Tailwind CSS vía CDN (`cdn.tailwindcss.com`) en vez de un build
compilado, y GSAP vía CDN para las animaciones de scroll. Es una decisión
deliberada para mantener el proyecto sin paso de build (cualquiera lo puede
editar directo en `index.html` y desplegarlo tal cual). Para producción a
gran escala convendría compilar Tailwind con purga de clases no usadas y
autohospedar las fuentes; para una demo de ventas o el sitio de un negocio
pequeño, el costo extra de la CDN es aceptable y se compensa con la
simplicidad de mantenimiento. GSAP carga con `defer` y toda la entrada de
la página (preloader → hero) funciona con CSS puro, así que el sitio se ve
y funciona igual aunque GSAP tarde en cargar o falle.

## Deploy

Sitio 100% estático: no requiere paso de build. Cualquier hosting estático
(Vercel, GitHub Pages, Netlify, Cloudflare Pages) puede servir la raíz del
repositorio tal cual. Si usas GitHub Pages, habilita *Settings → Pages →
Source* apuntando a la rama que quieras publicar.
