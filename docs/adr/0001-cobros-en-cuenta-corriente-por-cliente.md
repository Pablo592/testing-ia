# Cobros en cuenta corriente por Cliente, no por Pedido

Los **Cobros** se registran a nombre del **Cliente** y no se imputan a ningún **Pedido**. Lo que el Cliente debe es su **Saldo**: la suma de los Importes de sus Pedidos Entregados menos sus Cobros no anulados. El Saldo se calcula, no se guarda, y todos los Clientes arrancan en cero. Así, un solo modelo cubre todas las formas de cobro de una pyme de viandas: contado al entregar, seña, la Empresa que paga varios Pedidos a fin de mes con una transferencia y el Abono pagado por adelantado.

## Considered Options

- **Marca "pagado / no pagado" en el Pedido**: no sirve para la seña, el pago parcial ni un pago que cubre varios Pedidos.
- **Cobros asociados a un Pedido**: cubre seña y pago parcial, pero una transferencia que paga veinte Pedidos de una Empresa hay que repartirla a mano, y el Abono pagado por adelantado necesitaría un caso especial.

## Consequences

- El sistema no puede decir si un Pedido puntual está pago, solo cuánto debe el Cliente en total.
- No hay descuento automático por Medio de pago, porque el Cobro no toca el Importe de ningún Pedido. Un descuento por pagar en efectivo se carga como el Descuento manual del Pedido.
- Revertir un Pedido Entregado corrige el Saldo solo, sin tocar los Cobros.
