# Web pública AisloQ — cambios v20 (4 dic 2026)

## SEO técnico
- Home: nuevo title y meta description con "cuadrante de turnos" (más buscado que "programa de cuadrantes" según Google Trends ES).
- Home: el H1 real ahora es "Cuadrantes de turnos para sanidad, con tu convenio ya integrado". Antes el H1 estaba en la pantalla de selección y el titular visible era un H2.
- La pantalla de selección a pantalla completa ya no tapa la página: se sustituye por un selector "Soy un centro / Soy profesional" dentro del hero. "Soy profesional sanitario" enlaza a /guardias-extra-enfermeria (página propia, indexable y compartible); se elimina la vista profesional oculta de la home (contenido duplicado) y su JS/sessionStorage. La landing de guardias tiene el mismo selector para volver a la home.
- JSON-LD nuevo en la home: Organization (WEAISLOQ, S.L.), WebSite, SoftwareApplication (AisloQ) y MobileApplication (Connections). Se mantiene FAQPage.
- Landings: FAQPage y BreadcrumbList en JSON-LD, generados a partir de sus preguntas.
- Las 3 páginas: favicon (favicon.svg + apple-touch-icon.png), theme-color, meta robots, precarga de fuentes 400/600.
- sitemap.xml con las 3 URL y lastmod (antes solo la home).
- vercel.json: 301 de /index.html, /index_v19.html y www → https://aisloq.com/; caché larga para fuentes e imágenes.
- Eliminado index_v19.html del despliegue (era una copia idéntica de index.html: contenido duplicado).

## Fallo corregido
- Landings: el script del selector de perfil buscaba #perfil-selector, que no existe en esas páginas. Si la visitante venía de la home (sessionStorage con perfil), lanzaba "Cannot read properties of null (reading 'classList')". Reproducido con Playwright en la versión original; eliminado el código muerto y su CSS.

## Medición (GA4, solo con consentimiento)
- select_content (perfil profesional) al pulsar el selector.
- generate_lead al enviar con éxito "Solicitar reunión" (marcarlo como evento clave en GA4).
- sign_up al pulsar "Apúntate gratis a la red".
- clic_tienda_app (app_store / google_play), clic_solicitar_reunion.

## Diseño (mismos textos, colores y estructura)
- Hero: "AisloQ en acción" incluye una réplica de la Vista Persona real (mismos colores de turno M/T/N1/L/VAC/IT, fechas con puntos de estado, avatar con iniciales y etiqueta ENFERMERA/O, grupo UCI). Se rellena turno a turno, entra una baja (IT) el 3/12 y la cubre una compañera interna; las 4 filas entran escalonadas.
- Cifras de las encuestas: contadores animados + barra de porcentaje; "hasta 10 h/mes" destacada.
- "Empieza en tres pasos": línea de progreso que une los pasos.
- "Así es AisloQ por dentro": pestañas Persona / Cobertura dentro de un marco de navegador.
- IA: mapa de riesgo de 14 días por unidad (datos de demostración) encima de la lista.
- Connections: el flujo de cobertura se ilumina paso a paso, con la etiqueta "6 h".
- Aparición suave al hacer scroll, relieve en tarjetas, sombra en la barra de navegación.
- Móvil: botón fijo "Solicitar reunión" tras el hero (se oculta con el banner de cookies y en el formulario).
- Todo respeta prefers-reduced-motion y funciona sin JS (el contenido nunca queda oculto).

## Pendiente fuera de este zip
- app.aisloq.com: poner noindex (Google está indexando /cookies con una descripción antigua de "clínicas privadas").
- Enviar sitemap.xml en Search Console.
- Si el dominio www ya redirige desde el panel de Vercel, la regla de host de vercel.json sobra pero no molesta.
