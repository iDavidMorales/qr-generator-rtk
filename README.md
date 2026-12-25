# Routicket QR Studio

Primera versión del generador QR de Routicket.

## Incluye
- Generación de QR en el navegador para URL, texto, WhatsApp y correo.
- Tamaños de 128, 256, 512 y 1024 px.
- Colores personalizados para módulos y fondo.
- Niveles de corrección de error.
- Descarga PNG y copia de imagen cuando el navegador lo permite.
- Historial temporal en memoria durante la sesión.
- Interfaz adaptable a móviles.

## Ejecutar
Abre `index.html` en un navegador moderno o despliega el repositorio como sitio estático en Vercel.

## Estado de integración Routicket
Esta versión genera los códigos localmente con QRCode.js. Todavía no envía ni guarda registros en la API de Routicket, no requiere iniciar sesión y no crea QR dinámicos ni estadísticas. Para activar esas funciones hay que integrar el contrato real de la API existente, sin asumir endpoints.

## Dependencia
QRCode.js 1.0.0 desde cdnjs.
