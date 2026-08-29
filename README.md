# Sitio web de Federico Acosta y Lara

Sitio académico construido con Quarto y publicado automáticamente en Netlify desde la rama `master`.

## Estructura

```text
website/
├── index.qmd             # Página principal
├── research.qmd          # Página Research
├── publications.qmd      # Listado de artículos publicados
├── working-papers.qmd    # Listado de working papers
├── other-works.qmd       # Listado de otros trabajos
├── teaching.qmd          # Página Teaching
├── side-notes.qmd        # Listado de Side Notes
├── cv.qmd                # Página de CV
├── articles/             # Una carpeta por artículo publicado
├── working-papers/       # Una carpeta por working paper
├── works/                # Una carpeta por otro trabajo
├── side-notes/           # Una carpeta por nota
├── assets/images/        # Fotografías e imágenes generales
├── assets/files/         # CV, PDF y otros documentos descargables
├── templates/            # Plantillas que Quarto no publica
├── _quarto.yml           # Navegación y configuración general
└── styles.scss           # Diseño, colores y tipografía
```

## Crear una entrada

Los nombres de carpetas y archivos deben estar en minúsculas, sin espacios ni tildes. La fecha debe tener el formato `AAAA-MM-DD`.

### Artículo publicado

```bash
mkdir -p articles/2026-08-29-titulo-corto
cp templates/peer-reviewed-article.qmd.template articles/2026-08-29-titulo-corto/index.qmd
```

Abrir el nuevo `index.qmd`, reemplazar todos los campos escritos en mayúsculas y guardar. Aparecerá automáticamente en **Peer-Reviewed Articles**.

### Working paper

```bash
mkdir -p working-papers/2026-08-29-titulo-corto
cp working-papers/_template/index.qmd working-papers/2026-08-29-titulo-corto/index.qmd
```

En el archivo copiado, cambiar `draft: true` por `draft: false` cuando esté listo para publicarse.

### Otro trabajo

```bash
mkdir -p works/2026-08-29-titulo-corto
cp templates/other-work.qmd.template works/2026-08-29-titulo-corto/index.qmd
```

### Side Note

```bash
mkdir -p side-notes/2026-08-29-titulo-corto
cp side-notes/_template/index.qmd side-notes/2026-08-29-titulo-corto/index.qmd
```

En el archivo copiado, cambiar `draft: true` por `draft: false` cuando esté listo para publicarse. Las plantillas de artículos y otros trabajos terminan en `.qmd.template`; las de Working Papers y Side Notes tienen `draft: true`. Ninguna se publica.

## Imágenes y documentos

- Imágenes generales: `assets/images/`
- CV y documentos descargables: `assets/files/`
- Archivos exclusivos de una entrada: dentro de la misma carpeta que su `index.qmd`

Para insertar una imagen ubicada junto a una entrada:

```markdown
![Descripción accesible](nombre-de-la-imagen.png)
```

Para enlazar un PDF ubicado junto a la entrada:

```markdown
[Download PDF](documento.pdf)
```

## Vista previa local

Instalar Quarto y, desde esta carpeta, ejecutar:

```bash
quarto preview
```

Quarto abrirá una vista local y actualizará la página al guardar cambios. Para detenerla, presionar `Control + C`.

## Comprobar el sitio completo

```bash
quarto render
```

El resultado se crea en `_site/`. Esa carpeta es temporal y no debe agregarse a Git.

## Publicar o actualizar

Revisar primero los cambios:

```bash
git status
```

Luego publicar:

```bash
git add -A
git commit -m "Update website"
git push origin master
```

Después del `push`, Netlify compila el proyecto con Quarto y actualiza el sitio automáticamente. El estado del proceso puede verse en **Deploys** dentro del panel de Netlify.

## Si el deploy falla

1. Abrir el deploy fallido en Netlify y leer el primer error del registro.
2. Ejecutar `quarto render` localmente para reproducirlo.
3. Corregir el archivo indicado, volver a hacer commit y ejecutar `git push origin master`.

La configuración de publicación está en `netlify.toml`; normalmente no es necesario modificarla.
