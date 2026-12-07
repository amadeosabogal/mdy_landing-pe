# Landing MDY Perú

Landing page de MDY para Perú (Contact Center & BPO): diseño oscuro y logo de MDY en 3D en la portada. Teléfonos de contacto: Argentina y Perú.

## Qué se despliega en WordPress

**`index.html`**. Es la página completa en un solo archivo.

Es una plantilla de página (`Template Name: MDY Contact Center Oscura`, primera línea del archivo).

## Cómo hacer cambios

Se edita directamente `index.html`; no hay que compilar nada. Dentro del archivo, en este orden:

1. **Estilos**, en el bloque `<style>` (los colores están al principio, en `:root`).
2. **Contenido**, una sección por cada bloque de la página.
3. **Comportamiento**: menú, formulario, animaciones, videos y certificaciones.
4. **`MDY_ASSETS`**: las fotos de los servicios, incrustadas como texto.
5. **Logo 3D** (WebGL sin librerías), con el contorno del logo oficial incluido.

## Dependencias externas

La página necesita conexión a:

- `mdybpo.com/wp-content/uploads/assets/`: videos, certificaciones, logo de Wimprove e icono.
- Pipedrive (formulario de contacto).
- Google Fonts, Font Awesome (cdnjs) y flagcdn (banderas).

## Antes de probar o publicar

- Las etiquetas de Google (`GTM-TMQCBXQF`, `AW-16896924390`) son reales: abrir la página registra visitas.
- Usa las mismas etiquetas y el mismo formulario de Pipedrive que la landing de México, así que los contactos y visitas de ambas llegan a las mismas cuentas.
- Esta página no envía la conversión de Google Ads. En la landing de México la envía `gracias.html`.
- Después de publicar, hacer un envío de prueba del formulario y confirmar a qué página redirige.
