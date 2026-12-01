# Gestión de viandas

Sistema interno de gestión para una pyme que elabora y vende viandas: centraliza pedidos, producción, insumos y finanzas del negocio.

## Language

### Personas

**Cliente**:
Persona u organización que encarga viandas a la empresa, de tipo **Particular** o **Empresa**, activo o inactivo. No usa el sistema: sus pedidos los carga un **Usuario**.
_Avoid_: Comprador, consumidor

**Particular**:
**Cliente** que es una persona y encarga para sí o su hogar.
_Avoid_: Persona física, cliente final

**Empresa**:
**Cliente** que es una organización, como una oficina que encarga para varios empleados en un solo pedido.
_Avoid_: Corporativo, cliente institucional

**Contacto**:
Persona de una **Empresa** que encarga y recibe en su nombre.
_Avoid_: Responsable, referente

**Dirección**:
Lugar de entrega de un **Cliente**; un **Cliente** puede tener varias, una de ellas la habitual.
_Avoid_: Domicilio, ubicación

**Usuario**:
Persona de la empresa que opera el sistema, con un único **Rol**.
_Avoid_: Cuenta, operador

**Rol**:
Nivel de acceso de un **Usuario**: **Administrador** o **Empleado**.

**Administrador**:
**Rol** con acceso a todo el sistema, incluida la información financiera (costos, ingresos, rentabilidad).
_Avoid_: Dueño, admin, gerente

**Empleado**:
**Rol** que opera pedidos y producción, sin acceso a la información financiera.
_Avoid_: Operario, cocinero

### Catálogo

**Producto**:
Todo lo que la empresa vende al **Cliente**: una **Vianda** o un **Producto de reventa**.
_Avoid_: Ítem, artículo

**Vianda**:
**Producto** que elabora la cocina de la empresa: un plato, un postre o una bebida casera. Cada tamaño o versión es una **Vianda** distinta.
_Avoid_: Plato, comida

**Producto de reventa**:
**Producto** que la empresa compra hecho y vende sin transformar, como una bebida de terceros.
_Avoid_: Bebida, mercadería

**Catálogo**:
Conjunto fijo de todos los **Productos** de la empresa, cada uno activo o inactivo; inactivo significa que se dejó de vender.
_Avoid_: Carta, menú

**Categoría**:
Clase a la que pertenece un **Producto** (por ejemplo Principal, Postre, Bebida), definida por el **Administrador**.
_Avoid_: Rubro, tipo

**Conservación**:
Si una **Vianda** se entrega **fresca** o **congelada**.
_Avoid_: Presentación, estado

**Resumen de producción**:
Cantidad de cada **Vianda** fresca a cocinar para una fecha de entrega, según los Pedidos.
_Avoid_: Comanda, orden de producción, plan de producción

**Receta**:
Insumos y cantidad de cada uno necesarios para elaborar una unidad de una **Vianda**; cada **Vianda** tiene una sola. Se define en el mapa de Recetas.
_Avoid_: Ficha técnica, fórmula, escandallo

**Insumo**:
Materia prima que la cocina usa para elaborar **Viandas** y que se descuenta al cocinar, no al entregar.
_Avoid_: Ingrediente, materia prima, mercadería

**Inactivar**:
Dejar de usar un **Producto**, **Cliente**, **Zona de reparto** o **Categoría** sin borrarlo, porque algo ya lo referencia; solo se borra lo que nunca se usó.
_Avoid_: Eliminar, dar de baja, archivar

**Etiqueta dietaria**:
Aptitud alimentaria fija que puede tener una **Vianda**: sin TACC, vegetariana o vegana.
_Avoid_: Alérgeno, tag, apto

### Precios

**Lista de precios**:
Precio vigente de cada **Producto** del **Catálogo**, en pesos enteros, único para todos los **Clientes** y fijado por el **Administrador**.
_Avoid_: Tarifa, precio de lista

**Precio congelado**:
Precio unitario de un **Producto** que queda guardado en un **Pedido** al cargarlo; un cambio posterior de la **Lista de precios** no lo modifica.
_Avoid_: Precio histórico, precio pactado

**Descuento**:
Rebaja opcional y única de un **Pedido**, en porcentaje o en monto fijo, con un motivo; puede venir heredada de su **Abono**.
_Avoid_: Promoción, bonificación, rebaja

**Importe**:
Lo que el **Cliente** debe por un **Pedido**: la suma de cantidad por **Precio congelado** de cada línea, menos el **Descuento**, más el **Costo de envío** si corresponde.
_Avoid_: Total, monto, precio del pedido

### Cobros

**Cobro**:
Dinero que un **Cliente** le paga a la empresa, registrado a su nombre y no a un **Pedido** en particular.
_Avoid_: Pago, cobranza, ingreso

**Medio de pago**:
Forma en que se hizo un **Cobro**: Efectivo, Transferencia o Mercado Pago.
_Avoid_: Forma de pago, método de pago

**Anular**:
Dejar sin efecto un **Cobro** mal registrado, con un motivo; el **Cobro** anulado no se borra pero deja de contar para el **Saldo**. Solo lo hace el **Administrador**.
_Avoid_: Borrar, revertir, eliminar

**Saldo**:
Lo que un **Cliente** debe a la empresa: la suma de los **Importes** de sus **Pedidos** **Entregados** menos la suma de sus **Cobros**. Si es negativo, el **Cliente** tiene saldo a favor.
_Avoid_: Deuda, cuenta, balance

### Pedidos

**Pedido**:
Encargo de **Productos** de un **Cliente** para una **Fecha de entrega**, cargado por un **Usuario**, que se entrega por **Retiro** o por **Envío**. Nunca se borra: se cancela.
_Avoid_: Orden, venta, comanda

**Pendiente**:
Estado de un **Pedido** cargado que todavía no se entregó ni se canceló; es el único estado en que se puede modificar.
_Avoid_: Abierto, confirmado, en preparación

**Entregado**:
Estado de un **Pedido** que el **Cliente** recibió; es el Pedido cumplido.
_Avoid_: Completado, cerrado, despachado

**No entregado**:
Estado de un **Pedido** cuya entrega se intentó y no se pudo, porque el **Cliente** no estaba o no lo retiró; queda a resolver hasta que se **reprograma** o se **cancela**.
_Avoid_: Fallido, rechazado, ausente

**Cancelado**:
Estado final de un **Pedido** que no se va a entregar, con un motivo.
_Avoid_: Anulado, borrado, eliminado

**Reprogramar**:
Darle una nueva **Fecha de entrega** a un **Pedido** **No entregado**, que vuelve a **Pendiente**.
_Avoid_: Reagendar, posponer

**Atrasado**:
Condición de un **Pedido** **Pendiente** cuya **Fecha de entrega** ya pasó; no es un estado.
_Avoid_: Vencido, demorado

**Abono**:
Acuerdo mensual con un **Cliente** para recibir el mismo contenido en días fijos de la semana, durante un mes calendario, del que salen sus Pedidos.
_Avoid_: Suscripción, plan, pack

### Entrega

**Fecha de entrega**:
Día en que un **Pedido** llega al **Cliente**, por **Retiro** o por **Envío**.
_Avoid_: Fecha de pedido, día de reparto

**Horario de entrega**:
Indicación libre y opcional del momento del día en que el **Cliente** quiere recibir o retirar un **Pedido**, como "antes de las 12".
_Avoid_: Franja, turno

**Retiro**:
Modalidad de entrega en la que el **Cliente** busca el **Pedido** en la cocina de la empresa.
_Avoid_: Take away, retiro en local

**Envío**:
Modalidad de entrega en la que un **Repartidor** lleva el **Pedido** a una **Dirección** del **Cliente**.
_Avoid_: Delivery, despacho, reparto

**Zona de reparto**:
Área definida por el **Administrador** a la que pertenece cada **Dirección**.
_Avoid_: Barrio, zona, área

**Repartidor**:
**Usuario** asignado a un **Envío** para llevarlo; no es un **Rol**.
_Avoid_: Cadete, chofer, delivery

**Costo de envío**:
Monto en pesos enteros que suma un **Envío** al **Importe**, según su **Zona de reparto**; es cero si el **Pedido** alcanza el **Mínimo para envío gratis**.
_Avoid_: Flete, cargo de envío

**Mínimo para envío gratis**:
Monto único, fijado por el **Administrador**, a partir del cual un **Envío** no paga **Costo de envío**, comparado contra las líneas del **Pedido** menos su **Descuento**.
_Avoid_: Umbral, envío bonificado
