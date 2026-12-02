# Guía de Uso: Formularios y Páginas Internas (Sprint 4 - HU15)

Equipo (**Lindsay, Danny y Byron**), esta es la guía oficial para construir las páginas internas (**HU16, HU17 y HU18**) usando los estilos compartidos del sistema de diseño de **Zenit**.

**Regla general:** No escriban CSS nuevo para campos, botones ni contenedores. Todo funciona únicamente con **HTML5 y CSS3** (sin JavaScript) y soporta automáticamente el modo oscuro por defecto y el modo claro (`body.light-mode`).

---

## 1. Configuración Inicial en tu HTML

En el `<head>` de cada página nueva, enlaza `css/forms.css` **después** de `css/responsive.css`:

```html
<link rel="stylesheet" href="css/normalize.css">
<link rel="stylesheet" href="css/styles.css">
<link rel="stylesheet" href="css/responsive.css">
<link rel="stylesheet" href="css/forms.css">
```

---

## 2. Clases Disponibles

| Categoría | Clase CSS | Dónde se aplica | Descripción |
| :--- | :--- | :--- | :--- |
| **Layout** | `.internal-page` | `<body>` | Estructura vertical con footer fijo abajo (`min-height: 100vh`). |
| | `.internal-main` | `<main>` | Centra la tarjeta de formulario y da márgenes seguros en móvil. |
| | `.form-card` | `<section>` o `<div>` | Tarjeta principal del formulario (ancho máximo `480px`). |
| | `.form-card--wide` | Junto a `.form-card` | Variante más ancha (`520px`) para formularios largos (ej. registro). |
| **Estructura** | `.form-stack` | `<form>` | Ordena los campos en columna con espaciado uniforme. |
| | `.form-group` | `<div>` | Contenedor individual de cada `label + input + hint/error`. |
| **Campos** | `.form-label` | `<label>` | Etiqueta del campo (siempre asociada con `for="id"`). |
| | `.form-control` | `<input>`, `<select>`, `<textarea>` | Estilo base de entrada (alto mínimo `46px` táctil). |
| **Selección** | `.form-check` | `<label>` | Contenedor clicable para `checkbox` y `radio`. |
| | `.form-check__input` | `<input type="checkbox/radio">` | Control de selección con el color primario de Zenit. |
| | `.form-check__label` | `<span>` | Texto asociado al checkbox o radio. |
| **Mensajes** | `.form-hint` | `<p>` | Texto de ayuda debajo del campo. |
| | `.form-error` | `<p>` | Mensaje de error automático en rojo con ícono `⚠` (sin JS). |
| **Botones** | `.btn .btn--primary` | `<button>` o `<a>` | Acción principal (azul Zenit). |
| | `.btn .btn--secondary` | `<button>` o `<a>` | Acción secundaria o cancelar. |
| | `.btn--full` | Junto a `.btn` | Hace que el botón ocupe el `100%` del ancho. |
| | `.action-link` | `<a>` | Enlaces secundarios (ej. *"¿Olvidaste tu contraseña?"*). |

---

## 3. Regla Clave para Validación sin JavaScript

Para que los bordes rojos de error y verdes de éxito **no aparezcan apenas se carga la página vacía**, agrega siempre el atributo `placeholder=" "` (un espacio en blanco) a los `<input>` y `<textarea>` que tengan validaciones HTML5 (`required`, `minlength`, `pattern`, `type="email"`).

---

## 4. Ejemplo de Campo Completo (Copiar y Pegar)

```html
<div class="form-group">
    <label for="correo" class="form-label">
        Correo corporativo <span class="form-label__required" aria-hidden="true">*</span>
    </label>
    <input 
        type="email" 
        id="correo" 
        name="correo" 
        class="form-control" 
        placeholder=" " 
        required
    >
    <p class="form-hint">Usa tu correo institucional o empresarial.</p>
    <p class="form-error">Por favor, ingresa un correo electrónico válido.</p>
</div>
```

---

## 5. Ejemplo de Botones y Enlace de Acción

```html
<div class="form-actions">
    <button type="submit" class="btn btn--primary btn--full">Iniciar Sesión</button>
    <a href="index.html" class="btn btn--secondary btn--full">Volver al inicio</a>
</div>

<div class="form-footer-links">
    <a href="#" class="action-link">¿Olvidaste tu contraseña?</a>
</div>
```

---

## 6. Estructura Base de Página Interna

Puedes copiar directamente el archivo `plantilla-interna.html` que ya incluye:
1. `<header class="navbar">` idéntico al de la landing (sin scripts).
2. `<main class="internal-main">` con la tarjeta `.form-card`.
3. `<footer class="footer-main">` idéntico al de la landing.