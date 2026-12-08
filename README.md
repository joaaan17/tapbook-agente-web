# Páginas del asistente de WhatsApp de Tap&Book

Se publican en https://agente.tap-and-book.com.

| Página | Para qué sirve |
|---|---|
| `alta-agente.html` | Formulario de alta de cada negocio. Se abre con un enlace privado (`#t=...`); con `#p=...`, la página «Cómo habla tu asistente». |
| `conectar-whatsapp.html` | Conectar el WhatsApp del negocio con Meta. |
| `privacidad-negocio.html` | Aviso de privacidad de cada negocio, en `/<slug>/privacidad` (lo dirige `vercel.json`). |
| `contrato-encargado.html` | Contrato de encargado del tratamiento que acepta cada negocio en el formulario. Borrador hasta la revisión legal. |

No llevan claves: los identificadores que aparecen (app de Meta, configuración y dirección del servidor) son públicos, porque el navegador los necesita.

Los cambios se hacen en el proyecto del asistente y se copian aquí. No las editéis en este repositorio, porque la próxima copia los borraría.
