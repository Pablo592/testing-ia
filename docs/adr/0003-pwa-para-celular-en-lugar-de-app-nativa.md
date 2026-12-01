# PWA para el celular en lugar de app nativa

Cada Usuario (Administrador, Empleado y Repartidor) usa el sistema desde su propio celular Android, siempre con conexión. No hay PC ni tablet compartida en el local. El sistema es una aplicación web progresiva (PWA), instalable desde el navegador y pensada primero para el celular: es "una app móvil" para quien la usa, pero no es una app nativa. Se eligió porque el tramo 1 no necesita funciones propias del teléfono: alcanza con enlaces a llamada, WhatsApp y Google Maps. Además, una PWA se actualiza sin reinstalar nada, no pasa por Play Store y no impide usarla después en PC o iOS.

## Considered Options

- **App multiplataforma** (Flutter, React Native) o **nativa Android** (Kotlin): instalable por APK o Play Store, con una API aparte. Se descartó porque obliga a distribuir cada versión y a mantener dos piezas (app y API) sin ganar nada que el tramo 1 use: sin notificaciones push, GPS, cámara ni impresora Bluetooth.

## Consequences

- No hay modo sin conexión. Si el Repartidor se queda sin señal, vuelve a marcar la entrega cuando la recupera, y el sistema no tiene que resolver conflictos de sincronización entre los estados del Pedido.
- Hay una sola interfaz, pensada para el celular, incluso para las tareas de oficina del Administrador (Lista de precios, Abonos, Zonas de reparto).
- Si más adelante hacen falta notificaciones push, impresión de comandas o etiquetas, o trabajar sin conexión, primero hay que revisar si una PWA alcanza.
