# Portafolio — Estructura y despliegue

Este repositorio contiene una página de portafolio con estructura semántica, formulario de contacto validado con atributos HTML5 (sin JavaScript), sección de blog, multimedia (audio/video), y una sección de productos con un formulario de pedidos HTML-only (envío vía `mailto`).

Estructura principal
- `index.html`: Página principal con las secciones:
  - `header` y navegación interna (anclas)
  - `main` con: `hero`, `proyectos`, `habilidades`, `experiencia`, `blog`, `multimedia`, `productos`, `contacto`
  - `footer`

Características implementadas
- HTML semántico: `header`, `main`, `nav`, `section`, `article`, `aside`, `figure`, `figcaption`, `footer`.
-- Formulario de contacto con validación nativa HTML5 (atributos `required`, `minlength`, `pattern`).
- Sección `blog` con `article` y `figure` + `aside` para entradas relacionadas.
- Ejemplos de `audio` y `video` con controles.
-- Sección `productos` con `table` semántica y formulario de pedido (entrada de cantidades). El envío se realiza vía `mailto` configurado en el `action` del formulario.
-- Sin JavaScript: no hay carrito interactivo ni persistencia en `localStorage`.
- Meta tags básicos para SEO y Open Graph/Twitter Card.

Probar localmente
1. Abre `index.html` en tu navegador. En PowerShell:

```powershell
Invoke-Item 'd:\SENA\instructor_John_Barrera\JS\HTML_examen\Portafolio\index.html'
```

2. Rellena las cantidades en la tabla de `Productos`, completa tu nombre y correo y pulsa "Enviar pedido por correo". Esto abrirá tu cliente de correo (si está configurado) con los datos del pedido.
3. Prueba el formulario de contacto: la validación usa los atributos HTML5 (`required`, `minlength`, `type=email`).
4. Revisa la sección `Blog` y las etiquetas `audio` / `video`.

Publicar en GitHub (pasos resumidos)
1. Inicializa git (si no está):

```powershell
git init
git add .
git commit -m "Portafolio: estructura semántica, blog, multimedia y carrito"
```

2. Crea un repositorio en GitHub y añade el remoto:

```powershell
git remote add origin https://github.com/tu-usuario/tu-repo.git
git branch -M main
git push -u origin main
```

3. Activar GitHub Pages:
- Ve a la configuración del repositorio → Pages → selecciona la rama `main` y la carpeta `/` → Guardar.
- Tras unos minutos tu página estará disponible en `https://tu-usuario.github.io/tu-repo`.

Siguientes mejoras recomendadas
- Agregar imágenes reales y descripciones en `proyectos`.
-- Conectar el formulario de pedidos a un backend o servicio de mail para procesamiento automático.
-- Agregar estilos y UX para impresión del pedido.
- Ejecutar validación automática HTML (W3C) y auditoría con Lighthouse.

Si quieres, puedo:
- Ejecutar una validación HTML y listar advertencias/errores.
- Preparar el commit/push y darte los comandos listos para ejecutar.
- Añadir estilos responsivos más detallados o mejorar la UI del carrito.

---

Si quieres que haga el `git commit` / `push` por ti desde aquí, dime los detalles del repositorio remoto (URL). Si prefieres hacerlo tú mismo, te doy los comandos exactos y te guío en cada paso.