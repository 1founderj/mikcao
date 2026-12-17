# Mi Kcao — sitio web

Sitio estático de **Mi Kcao Chocolates y Café** (Arequipa, Perú), hecho con HTML, CSS y JavaScript sin frameworks. La versión publicada vive en [www.mikcaochocolatesycafe.com](https://www.mikcaochocolatesycafe.com/).

## Páginas

- `index.html` — inicio
- `finca-organica.html` — finca y origen
- `cafeteria-rooftop.html` — cafetería
- `carta.html` — carta
- `talleres.html` y `taller-cacao-chuncho.html` — talleres
- `turismo-vivencial.html` — turismo vivencial
- `tienda.html` y `mayoristas.html` — tienda y ventas mayoristas
- `nosotros.html` — historia
- `contacto.html` — contacto, mapa y formulario
- `privacidad.html` y `terminos.html` — textos legales (borradores pendientes de revisión legal)
- `404.html` — página de error

## Estructura

- `assets/css/site.css` — estilos compartidos
- `assets/js/site.js` — navegación, idioma, tema, pestañas de la carta y formularios
- `assets/js/locales.js` — traducciones y metadatos por idioma
- `assets/fonts/` — Fraunces y Manrope auto-hospedadas
- `assets/img/` — originales de las fotos
- `assets/img/opt/` — variantes WebP optimizadas que usa el sitio con `srcset`
- `robots.txt`, `sitemap.xml`, `site.webmanifest` y faviconos

## Cómo previsualizar

No hay paso de compilación. Se puede abrir `index.html` directamente o servir la carpeta:

```bash
python -m http.server 8080
```

El formulario de contacto se envía mediante FormSubmit y el mapa usa un iframe de Google Maps; esas funciones requieren conexión y funcionan mejor en el dominio publicado.

## Idiomas

El sitio abre en español. El selector de la cabecera permite cambiar a inglés, francés y alemán; la preferencia se guarda en el navegador. Las traducciones se aplican del lado del cliente. Las páginas legales están en español y las versiones estáticas por idioma con `hreflang` quedan como mejora pendiente.

## Publicación

- El `canonical` de las páginas apunta a `https://www.mikcaochocolatesycafe.com/`.
- Subir el contenido de la rama `main` conservando la carpeta `assets/`.
- Si se publica con GitHub Pages, configurar el dominio personalizado mediante un archivo `CNAME`.
- Antes de publicar cambios de horarios, precios, enlaces o afirmaciones comerciales, verificarlos con el negocio.

## Ramas

- `main` — versión nueva del sitio.
- `old_main` — versión anterior, conservada como respaldo.

## Pendientes conocidos

- Revisión legal de `privacidad.html` y `terminos.html`.
- Enlaces oficiales de plataformas y aliados (hoy algunos apuntan a búsquedas genéricas).
- Confirmar horarios de talleres en domingo y sustento de las afirmaciones “orgánico” y “comercio justo”.
- Prueba social visible, analítica con consentimiento y versiones estáticas por idioma.
