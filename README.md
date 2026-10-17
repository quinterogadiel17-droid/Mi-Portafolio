# Portafolio — Gadiel Quintero Herrera

Sitio web personal 100 % estático: **HTML5 + CSS3**, sin JavaScript, sin frameworks, sin backend y sin recursos externos. Listo para GitHub Pages.

## Estructura

```
index.html
css/styles.css
assets/
  cv/HV-Gadiel-Quintero-Herrera.pdf
img/
  proyecto-cineverse.png, proyecto-biblioteca.png,
  proyecto-academica.png, proyecto-infraestructura.png   (portadas de proyectos)
  logo-mie.png              (logo MIE original)
  favicon.ico, favicon.png  (favicon: logo GQH)
  foto.jpg                  (añadir cuando exista)
README.md
```

## Ver en local

Opción A: abrir `index.html` con doble clic en el navegador.

Opción B (recomendada, simula GitHub Pages):

```bash
python -m http.server 8000
# abrir http://localhost:8000
```

## Publicar en GitHub Pages

1. Crear un repositorio en GitHub (por ejemplo `portafolio`) y subir **todo el contenido de esta carpeta** a la rama `main`.
2. En el repositorio: **Settings → Pages**.
3. En *Build and deployment*: **Source = Deploy from a branch**, **Branch = `main`**, carpeta **`/ (root)`** → **Save**.
4. Esperar uno o dos minutos. La URL será `https://quinterogadiel17-droid.github.io/<nombre-del-repo>/`.

Todas las rutas son relativas, así que funcionan bajo la subruta del repositorio.

## Puntos de configuración y datos por confirmar

| Tema | Estado | Dónde cambiarlo |
|---|---|---|
| Nombre | Confirmado: «Gadiel Quintero Herrera» (sin duplicar). | — |
| Fotografía | Placeholder tipográfico «GQH». No se usó ninguna foto de terceros. | Guardar `img/foto.jpg` y seguir el comentario `FOTO` en `index.html`. |
| Institución del tecnólogo | Confirmado: Centro Nacional Colombo Alemán. (IED Los Rosales corresponde al bachillerato y no se muestra.) | `index.html`, sección Formación. |
| Teléfono | Publicación confirmada. Eliminar el `<li>` si luego no se desea. | `index.html`, sección Contacto. |
| Aportación por proyecto | Indicada por el autor: flujo de datos, CRUD, base de datos y seguridad con JWT. Se colocó igual en los cuatro proyectos; si aplica solo a algunos, ajustar. | `index.html`, `<details>` de cada proyecto. |
| Proyecto 4 | Sin repositorio confirmado; etiquetado «En desarrollo». | Añadir el botón «Ver código» cuando exista el enlace. |
| Niveles de habilidad | Solo se indica «entre básico e intermedio»; no hay porcentajes ni barras. | Sección Habilidades. |
| Demo de CineVerse | El enlace está puesto, pero **no pude abrirlo** (el sitio bloquea el acceso automatizado). Ábrelo a mano. Render gratuito puede tardar en «despertar». | Sección Proyectos. |
| Enlaces de LinkedIn y GitHub | Puestos tal como se entregaron; no se probaron. | Contacto y footer. |

### Stacks: lo reportado frente a lo verificado en los repositorios

Se revisó la página principal de cada repositorio público. Solo se muestran las tecnologías con evidencia:

- **CineVerse** (`Proy_CineVerse`): Python, Flask, MySQL, HTML, CSS y JavaScript. El README llama al proyecto «CineCol». **No aparecen Java ni Laravel.** El README no menciona métodos de pago ni servicios complementarios, así que la tarjeta no los afirma. Sí describe selección de asientos, tiquetes con QR, validación de acceso y panel administrativo.
- **Gestión bibliotecaria** (`Gesti-n-Bibliotecaria`): el repositorio contiene un proyecto React + Vite. **Java, Flask y MySQL no se ven** en esa rama (quizá el backend esté en otro repositorio).
- **Gestión académica** (`Gestion_Academica`): proyecto Laravel (PHP) con Vite. **Java, Flask y Oracle no se pudieron comprobar.**
- **Infraestructura educativa**: sin repositorio; se muestra el stack declarado como «previsto».

Si el backend de la biblioteca o la base Oracle viven en otro lugar, indícalo y se actualizan las etiquetas.

## Sobre el CV

`assets/cv/HV-Gadiel-Quintero-Herrera.pdf` es una copia del archivo entregado, **sin modificar ni revisar su contenido**. Una vez publicado, cualquiera puede descargarlo: revisa antes que no incluya datos que no quieras hacer públicos (documentos de identidad, dirección, teléfonos de terceros, etc.).

## Decisiones de diseño

- Portadas de proyecto: ilustraciones propias (CineVerse, biblioteca, académica) y el logo MIE sobre su fondo (infraestructura), todas en `img/`.
- Favicon: logo «GQH» del avatar, en `img/favicon.ico`.
- Paleta y tipografía del sistema definidas como variables en `:root` de `css/styles.css`.
- Composición del hero hecha solo con CSS (formas geométricas y etiquetas de tecnologías).
- «Ver detalles» usa `<details>`/`<summary>` nativo: interacción sin JavaScript.
- Sin formulario de contacto (no hay backend): enlace directo `mailto:`.
- Sin año dinámico en el footer (requeriría JavaScript).
- Accesibilidad: enlace «Saltar al contenido», landmarks, foco visible, enlaces externos con `rel="noopener noreferrer"` y aviso para lectores de pantalla, y respeto de `prefers-reduced-motion`.
- Sin analítica ni trackers; sin URL canónica porque aún no hay dominio propio.
