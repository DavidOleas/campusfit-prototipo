# CampusFit · Prototipo interactivo UI/UX

Prototipo funcional del flujo **«el estudiante busca un taller y reserva su cupo»** para el sistema CampusFit (gestión de bienestar universitario), elaborado como parte de la **Actividad Autónoma 5** de Ingeniería de Software (UNACH Online).

## Demo en línea

- **Prototipo:** https://davidoelas.github.io/campusfit-prototipo/
- Se abre directamente en el navegador (escritorio o móvil); no requiere instalación ni servidor.
- Los datos de la demostración se guardan en el `localStorage` del navegador. El botón **«Reiniciar demo»** (al pie del menú lateral) restaura las 4 actividades, los cupos y las reservas de ejemplo.

## Flujo que se puede probar

1. **Buscar** un taller por nombre, tipo de actividad o instructor.
2. **Filtrar** por fecha, disponibilidad o «Con cupo», y revisar el estado vacío.
3. **Elegir un horario** en el panel de detalle y pulsar **«Reservar cupo»**.
4. **Confirmar** la reserva en el modal (o unirse a la **lista de espera** si el cupo está lleno).
5. Revisar **«Mis reservas»**: estado, posición en la lista de espera y cancelación con confirmación.
6. Recibir **notificaciones** cuando se confirma una reserva o se libera un cupo.

## Archivos

| Archivo | Descripción |
| --- | --- |
| `index.html` | Prototipo completo en un solo archivo (HTML + CSS + JavaScript incrustados). |
| `README.md` | Esta ficha. |

## Datos de la demostración

- Usuaria: María Valentina Ríos.
- Actividades (abril de 2026): Yoga para el bienestar, Crossfit funcional, Gimnasio guiado y Cita nutricional.
- Estado inicial: una reserva confirmada, una reserva en lista de espera y dos notificaciones.

## Stack

HTML5 semántico, CSS3 (tokens de diseño, responsive, `prefers-reduced-motion`) y JavaScript sin dependencias (ES2020), con persistencia en `localStorage`.
