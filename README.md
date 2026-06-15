# Landing Koru FactorIA

Landing page pública de Koru FactorIA, basada en la propuesta comercial. Pensada para
enlazar desde los perfiles de redes sociales.

## Contenido de la carpeta

- `index.html` — la página (todo el contenido y los estilos van dentro).
- `logo.png` — logotipo (espiral bronce).
- `og-image.png` — imagen de vista previa al compartir el enlace (1200×630).
- `favicon.png` — icono de la pestaña del navegador.
- `.nojekyll` — necesario para GitHub Pages (sirve los archivos tal cual).

## Publicar en GitHub Pages (sin instalar nada)

1. Entra en https://github.com/new e inicia sesión como **DavidKoru**.
2. Repository name: **`koru-landing`** · visibilidad **Public** · crea el repositorio.
3. En el repo: botón **Add file → Upload files**. Arrastra **todos** los archivos de esta
   carpeta (incluido `.nojekyll`). Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Build and deployment*, *Source* = **Deploy from a branch**,
   *Branch* = **main** y carpeta **/ (root)**. Pulsa **Save**.
5. Espera ~1 minuto. Tu landing estará en:

   **https://davidkoru.github.io/koru-landing/**

Ese es el enlace que pones en tus perfiles de RRSS.

> Si eliges otro nombre de repositorio, edita las **3 líneas marcadas** en `index.html`
> (bloque `▼ EDITAR estas URLs ▲`) para que la URL de la vista previa social sea correcta.

## Comprobar la vista previa social (recomendado tras publicar)

Pega tu URL en una de estas herramientas para ver cómo se mostrará el enlace en
LinkedIn/WhatsApp/etc. y forzar el refresco de la caché:

- https://www.opengraph.xyz/
- https://www.linkedin.com/post-inspector/

## Editar contenido

- Texto y secciones: directamente en `index.html`.
- Logo / imagen social: reemplaza `logo.png` / `og-image.png` (mismas dimensiones).
- CTA: el botón principal apunta a Cal.com
  (`https://cal.com/david-blanco-hernandez-arwic0/llamada-de-diagnostico`) y el secundario a
  `mailto:david@korufactoria.com`.

## Alternativa rápida sin GitHub: Netlify Drop

Arrastra esta carpeta a https://app.netlify.com/drop y obtienes una URL pública al instante.
