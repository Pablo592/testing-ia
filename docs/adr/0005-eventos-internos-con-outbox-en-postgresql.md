# Eventos internos con outbox en PostgreSQL desde el tramo 1

Recetas/Inventario y Finanzas reaccionan al paso a Entregado (y su reversión) y a los Cobros, sin que el tramo 1 sepa que existen (ADR 0002). Por eso el tramo 1 escribe sus eventos (Pedido entregado, entrega revertida, Cobro registrado, Cobro anulado) en una tabla outbox, dentro de la misma transacción que el cambio. Un despachador en el mismo proceso los entrega a los suscriptores. Se hace aunque en el tramo 1 nadie los escuche: así los mapas futuros se enchufan sin tocar el tramo 1 y sin perder eventos.

## Considered Options

- **Bus en memoria** que publica después del commit: más simple, pero si el proceso se cae entre el commit y el suscriptor, el evento se pierde y el Inventario o las Finanzas quedan desfasados para siempre.
