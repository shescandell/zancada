# Zancada

Agenda de entrenamientos para un club de running ficticio de Elche. La idea es que un corredor pueda ver dónde y cuándo entrena su grupo, comprobar si queda sitio y liberar la plaza si cambia de planes.

## Probar la demo

1. Elige un día entre los próximos siete y una sesión con plazas.
2. Pulsa **Reservar**. El formulario ya incluye un nombre y un correo ficticios.
3. Confirma la reserva y recarga. Verás una plaza menos y la sesión en **Mis reservas**.
4. Cancela desde esa sección y vuelve a los horarios. La plaza vuelve a estar disponible.

La opción **Restablecer demo** borra las reservas de Zancada en ese navegador tras pedir confirmación.

## Desarrollo

El proyecto usa HTML, CSS y JavaScript sin dependencias. Se puede abrir directamente con un doble clic en `index.html`. Para probarlo por HTTP, ejecuta desde la carpeta del proyecto

```sh
python3 -m http.server 8764 --bind 127.0.0.1
```

Abre [la vista local](http://127.0.0.1:8764/). El archivo local, el servidor y la versión de Vercel guardan las reservas por separado.

## Decisiones de diseño

- La agenda muestra tres actividades diarias con hora, ubicación, nivel y plazas disponibles. En móvil, el botón de reserva aparece debajo de la información de la sesión.
- Cada sesión se identifica por fecha y hora. La lista `workouts` define las actividades y su aforo. Las plazas disponibles de partida se simulan según la fecha.
- El navegador guarda una reserva por sesión en `zancada.reservas.v1`. Si otra pestaña ha cambiado las reservas al confirmar, la aplicación pide revisar la disponibilidad.
- Una sesión llena bloquea la reserva. Si alguien ocupó la última plaza, conserva la opción de cancelarla.

## Pruebas manuales

| Prueba | Resultado esperado |
| --- | --- |
| Introducir solo números en el nombre | El formulario pide corregirlo y mantiene los datos. |
| Reservar y recargar | Se conserva la reserva y se descuenta una plaza. |
| Cancelar la reserva | Se recupera la plaza y desaparece de Mis reservas. |
| Consultar una sesión completa | El botón Sin plazas está desactivado. |
| Abrir en una pantalla de 360 px | Las sesiones se pueden consultar sin desplazamiento horizontal. |

## Alcance

Proyecto personal de portfolio con datos de ejemplo. Las reservas se guardan en el dispositivo y no se envían correos. El club y los horarios son ficticios. Una versión para socios reales necesitaría identificación, una agenda administrable y control de aforo compartido entre dispositivos.
