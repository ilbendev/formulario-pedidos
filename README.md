# Formulario de pedidos por WhatsApp (demo)

Página de un solo archivo (`index.html`), sin dependencias ni servidor. El cliente rellena sus datos y el botón «Enviar por WhatsApp» abre WhatsApp con el mensaje ya escrito.

Es una versión de demostración: el nombre de la tienda es inventado y no lleva ningún número, así que WhatsApp pregunta a quién enviar el mensaje.

## Funciones
- Cuatro idiomas (español, inglés, francés y árabe), con diseño de derecha a izquierda en árabe.
- Validación de teléfono (con prefijo internacional) y código postal; la provincia se rellena sola.
- Acepta cifras árabes (٠-٩) y corrige mayúsculas antes de enviar.
- Se adapta al móvil y al modo oscuro.

## Tecnologías
HTML, CSS y JavaScript, sin librerías.

## Probarlo
Abre `index.html` en el navegador.

## Usarlo en un negocio
En `index.html`, pon el número en `const WHATSAPP = '';` (prefijo del país, sin `+` ni espacios).

Desarrollado con ayuda de herramientas de IA.
