# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Landing page de ventas (una sola página) de **mercaTCAM**, iniciativa que conecta asociaciones de productores del campo con compradores, con precio justo y sin intermediarios. Todo el contenido visible va en español.

## Stack y estructura

Sitio estático sin framework ni paso de build: `index.html` (todo el contenido, una sección por bloque del brief) y `styles.css` (tokens en `:root` y estilos). No hay JS, lint ni tests.

- Vista previa local: `npx serve .` (o abrir `index.html` directamente en el navegador).

En `styles.css`, los tokens que no vienen de `DESIGN.md` están agrupados bajo comentarios "Extensión": la escala de títulos, el espaciado de secciones, el verde de WhatsApp y la paleta `--tc-*`.

La sección "Detrás de cámaras" recrea en HTML la pantalla 5 ("Detrás de cámaras (QR)") del prototipo, un canvas de diseño en claude.ai: https://claude.ai/artifact/3dozcdoKniWCenSdJS94mq (archivo `project/Trazabilidad.dc.html`). Dentro del marco del teléfono conserva a propósito la paleta verde/crema del prototipo (tokens `--tc-*`), porque muestra la pantalla real del producto. El resto de la página usa el estilo de `DESIGN.md`. El prototipo escribe la marca como "MercaTECAM"; el nombre correcto, confirmado por el usuario, es "mercaTCAM".

## Contenido obligatorio de la página (brief del usuario)

1. **Encabezado (hero):** "Del campo a tu mesa, con precio justo y sin intermediarios", con dos botones: **Soy productor** y **Quiero comprar**.
2. **Cómo funciona, en 3 pasos:** nota de voz → pedido por WhatsApp → canasta con QR.
3. **Video incrustado** del paso 2 (pedido por WhatsApp).
4. **Dos bloques de beneficios:**
   - Asociaciones: no necesitan app y cobran precio justo.
   - Compradores: saben de dónde viene lo que comen.
5. **Ejemplo del QR "Detrás de cámaras":** usar la pantalla 5 del prototipo.
6. **Llamados a la acción y contacto:** botón de WhatsApp (enlace `https://wa.me/<número>`), correo y botones de redes sociales (Instagram, Facebook y TikTok).

### Datos pendientes del usuario (no inventarlos)

Están como marcadores en `index.html`; búscalos con `TODO`, `PENDIENTE` o `57XXXXXXXXXX`:
- Número de WhatsApp: `57XXXXXXXXXX` en todos los enlaces `wa.me` (hay 3).
- Correo: `CORREO@PENDIENTE.COM`.
- URLs de Instagram, Facebook y TikTok: `#PENDIENTE-*`. Al reemplazarlas, quitar también "(enlace pendiente)" de sus `aria-label`.
- Video del paso 2: el comentario dentro de `.video-frame` trae el código listo para YouTube o para un archivo local.
- Datos de la pantalla 5 que venían del prototipo: `[VEREDA, MUNICIPIO]`, `[FECHA]`, `[% DE REFERENCIA]` y la foto de la familia productora.

## Sistema de diseño

`DESIGN.md` es la fuente de verdad del estilo. `.claude/skills/design-system/SKILL.md` contiene los mismos tokens como skill; el bloque entre los comentarios `TYPEUI_SH_MANAGED_START/END` lo genera la herramienta typeui.sh, así que no debe editarse a mano.

- Definir los tokens de `DESIGN.md` como custom properties de CSS en `:root` y usar solo esos tokens en los componentes, nunca valores hex sueltos.
- Fuente: Plus Jakarta Sans (Google Fonts), base 16px / 25.6px de interlineado.
- Azul de acción `color.surface.raised` (#0067ee), texto principal `color.text.primary` (#052451), fondos de sección `color.surface.strong` (#f2f7fe), sombras `shadow.1`–`shadow.3`, botones tipo píldora (`radius.2xl`).
- Los tokens se extrajeron de una página de Clientify. Se replica solo el **estilo visual**; la marca, los textos, los logos y las imágenes de Clientify no deben aparecer en mercaTCAM.

Peculiaridades de los tokens:
- La escala tipográfica de `DESIGN.md` solo cubre tamaños de cuerpo (12–16px). Los títulos (hero, secciones) requieren una escala mayor que hay que definir como tokens nuevos y documentar, no como excepciones sueltas.
- `color.surface.base` es `#000000`; no debe usarse como fondo general de la página.
- La escala de espaciado (5–14px) es muy fina; el espaciado entre secciones necesita tokens adicionales definidos de la misma manera.

Reglas no negociables de `DESIGN.md`: WCAG 2.2 AA, foco visible en todo elemento interactivo, navegación completa por teclado, estados definidos (default, hover, focus-visible, active, disabled) en botones y enlaces, y etiquetas descriptivas (nada de "Clic aquí").

## Herramientas del proyecto

`.claude/settings.json` activa el plugin `ui-ux-pro-max@ui-ux-pro-max-skill`, que sirve para decisiones de diseño y UI.
