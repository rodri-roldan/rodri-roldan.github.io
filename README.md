# Portfolio & CV — Rodrigo Roldán Bordas

Página web estática en **HTML y CSS puros** (sin frameworks ni instalación necesaria) lista para publicar gratis en **GitHub Pages**.

## Estructura de archivos

```text
rodrigo-portfolio/
├── index.html          # Todo el contenido de tu CV en español (HTML semántico)
├── style.css           # Diseño responsive, modo oscuro y estilo ATS para imprimir a PDF
├── assets/             # Carpeta para tu CV en PDF o foto de perfil opcional
│   └── LEEME.txt
└── README.md           # Esta guía
```

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio público en GitHub llamado exactamente:
   `rodri-roldan.github.io`
   *(Si prefieres otro nombre, como `portfolio`, tu web quedará en `https://rodri-roldan.github.io/portfolio/`).*
2. Sube los archivos `index.html`, `style.css`, `README.md` y la carpeta `assets/` a la rama `main`.
3. Ve a **Settings → Pages** dentro del repositorio.
4. En **Build and deployment**, selecciona:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
5. Pulsa **Save** y espera 1–2 minutos. Tu portfolio estará publicado en:
   `https://rodri-roldan.github.io`

## Cómo actualizar tu información

- **Editar texto, fechas o habilidades:** abre `index.html` (incluso desde el propio editor web de GitHub pulsando el icono del lápiz) y guarda los cambios con *Commit*.
- **Añadir un nuevo proyecto:** en `index.html` busca el comentario `<!-- PARA AÑADIR UN NUEVO PROYECTO: ... -->`, descomenta el bloque `<article>` y rellena los datos y la URL exacta del repositorio.
- **Añadir un enlace de descarga de tu PDF:** guarda tu archivo en `assets/Rodrigo_Roldan_CV.pdf` y descomenta la línea `<a class="btn btn-secondary" href="assets/Rodrigo_Roldan_CV.pdf" download>...</a>` en la cabecera de `index.html`.
- **Añadir foto de perfil (opcional):** guarda tu imagen en `assets/foto.jpg` y descomenta el bloque `<figure class="hero-photo ...">` en `index.html`.
- **Generar un CV en PDF apto para ATS:** abre tu web en el navegador, pulsa **Imprimir / Guardar PDF** y elige *Guardar como PDF* (desactivando «Encabezados y pies de página» en el cuadro de impresión). El CSS oculta los botones/menús y convierte el diseño a una sola columna legible por filtros ATS.
- **Privacidad del teléfono:** si prefieres no dejar tu número visible públicamente en Internet, borra o comenta la línea `<a href="tel:+34601493244">...</a>` en `index.html`.
