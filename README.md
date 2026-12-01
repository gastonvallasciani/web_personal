# web_personal

Portfolio personal de Gastón Vallasciani, ingeniero electrónico especializado en sistemas embebidos, firmware e IoT industrial (IIoT).

**Sitio:** https://web-personal-pied.vercel.app/

![Captura del portfolio](assets/images/general/Web.PNG)

## Stack

- HTML5 estático, sin build
- SCSS compilado a `css/styles.css`
- Bootstrap 5 (navbar y carruseles) y Font Awesome, por CDN
- Formulario de contacto con [FormSubmit](https://formsubmit.co) (envío por AJAX)
- Deploy en Vercel desde la rama `main`

## Estructura

```
index.html            Página única
css/styles.css        CSS compilado (no editar a mano si se usa Sass)
scss/                 Fuentes SCSS (base, components, utilities, views)
assets/images/        Imágenes en WebP con respaldo JPG/PNG
assets/documents/     CV en PDF
robots.txt, sitemap.xml
```

## Desarrollo local

Abrir `index.html` con cualquier servidor estático (por ejemplo, la extensión Live Preview de VS Code).

Para recompilar los estilos:

```bash
sass --watch scss/styles.scss css/styles.css
```

## Imágenes

Las imágenes nuevas se agregan en WebP (máximo 1200 px) con un JPG de respaldo, sin metadatos EXIF, y se insertan con `<picture>`, `width`/`height` y `loading="lazy"`.
