# El tramo 1 no depende de Recetas, Inventario ni Finanzas

Clientes, Catálogo, Pedidos y Cobros (el tramo 1) no saben que existen Recetas, Inventario ni Finanzas. Los mapas futuros leen los datos del tramo 1 y reaccionan a sus hechos (un **Pedido** pasa a **Entregado** o se revierte, un **Cobro** se registra o se **anula**), nunca al revés. Así, el tramo 1 se construye y se usa sin cambios cuando lleguen esos mapas, y cada uno se suma por su cuenta.

## Considered Options

- **Inventario valida el Pedido**: no dejar cargar ni entregar un Pedido sin stock suficiente. Se descartó porque ata Pedidos a Inventario (el tramo 1 tendría que rehacerse al llegar Inventario) y porque una pyme que cocina por pedido no quiere que el sistema le impida vender por un stock mal cargado.

## Consequences

- El sistema nunca bloquea un Pedido por falta de stock; el stock puede quedar negativo y eso lo muestra Inventario.
- Para que los mapas futuros puedan reconstruir lo que pasó, el Pedido guarda el historial de sus cambios de estado (fecha y hora, Usuario y motivo), y una reversión es un cambio más que no borra el anterior.
- El Pedido guarda precios, nunca costos: el costo por Producto y el reparto del Descuento entre las líneas los calcula Finanzas.
- Lo que el tramo 1 referencia (Productos, Clientes, Zonas de reparto, Categorías) no se borra una vez usado: se inactiva.
