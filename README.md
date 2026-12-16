# Formulario de pedidos por WhatsApp · Omi Style

Página de un solo archivo (`index.html`), sin dependencias ni servidor. El cliente rellena sus datos y el botón «Enviar por WhatsApp» abre WhatsApp con el mensaje ya escrito.

Los pedidos llegan al WhatsApp Business de Omi Style.

## Funciones
- Cuatro idiomas (español, inglés, francés y árabe), con diseño de derecha a izquierda en árabe.
- Validación de teléfono (con prefijo internacional) y código postal; la provincia se rellena sola.
- Acepta cifras árabes (٠-٩) y corrige mayúsculas antes de enviar.
- Se adapta al móvil y al modo oscuro.

## Tecnologías
HTML, CSS y JavaScript, sin librerías.

## Probarlo
Abre `index.html` en el navegador.

## Cambiar el número
En `index.html`, en `const WHATSAPP` (prefijo del país, sin `+` ni espacios).

Desarrollado con ayuda de herramientas de IA.
