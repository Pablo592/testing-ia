# Cómo trabajan hoy las empresas de viandas en Argentina y qué software usan

Investigación para el ticket [#11](https://github.com/Pablo592/testing-ia/issues/11) del mapa [#1](https://github.com/Pablo592/testing-ia/issues/1). Insumo para los tickets de Cliente (#4), Pedidos recurrentes (#5), Entrega (#6) y Cobro (#9).

Fecha de consulta: 2026-11-30. Precios en ARS tal como figuraban ese día; cambian seguido y solo sirven como orden de magnitud.

## Método y límites

- Fuentes primarias: los sitios web propios de pymes de viandas (sus páginas de menú, planes y preguntas frecuentes) y las páginas de producto de los proveedores de software. Las notas de prensa solo se usan para contexto y se marcan como secundarias.
- Muestra chica y sesgada hacia el AMBA y Mar del Plata, y hacia negocios con sitio web propio. Los emprendimientos que operan solo por Instagram y WhatsApp quedan subrepresentados; no se pudieron leer perfiles de Instagram.
- Lo que cada negocio *no* publica (por ejemplo, qué pasa con los feriados) queda marcado como desconocido. No se infiere.

## Negocios relevados

| Negocio | Zona | Producto | Fuente |
|---|---|---|---|
| Caserito Viandas | CABA | Refrigeradas, menú que cambia cada viernes, packs de 5/10/14 | https://www.caseritoviandas.com/ |
| Las Viandas de Teresa | CABA | Menú semanal más platos fijos y línea de congelados | https://viandasdeteresa.com.ar/menu-semanal-viandas/ |
| feelEAT | CABA y parte del GBA | Congeladas, combos de 12 a 56 | https://feeleat.com.ar/ |
| Healthy & Gourmet | CABA y Zona Norte | 10 opciones por semana armadas por nutricionista, 5 combos | https://viandashyg.com.ar/ |
| Semana Light | CABA y GBA | Viandas saludables con reparto semanal | https://semanalight.com/ |
| Almacén de Viandas (tienda PXW) | Morón (zona oeste) | Freezadas, se encargan con una semana de anticipación | https://www.pedidosporwhatsapp.com.ar/Almacendeviandas |
| Viandas Mar del Plata | Mar del Plata | Plan diario de lunes a viernes o sábado, más de 12 menús | https://viandasmardelplata.com/planes y https://viandasmardelplata.com/preguntas |

## 1. Canales de pedido (insumo para #4 y #5)

- **Tienda web con carrito + WhatsApp en paralelo** es el patrón dominante. Caserito ofrece la web y "Si preferís, lo armamos por WhatsApp". feelEAT tiene tienda online más un número de WhatsApp. Viandas Mar del Plata dice: "Todos los pedidos se realizan mediante la web o Wsp".
- **WhatsApp como canal de consulta y excepciones**: en Teresa y Caserito, WhatsApp sirve para consultar barrios no listados. En Healthy & Gourmet, si no se puede validar la dirección de forma automática, "te contactan por WhatsApp" y solo se acepta efectivo.
- **Catálogo que termina en un mensaje de WhatsApp**: Almacén de Viandas usa PXW ("Sistema PXW - Pedidos Por WhatsApp", "Tu Tienda OnLine Gratis"). El cliente elige cantidades en un catálogo y el pedido llega al negocio como mensaje de WhatsApp.
- **Registro del cliente**: varía. Viandas Mar del Plata exige una cuenta validada por email. Healthy & Gourmet pide nombre, email, dirección, barrio, teléfono y "cómo nos conociste" en el checkout. Viandita (software, ver §6) destaca que los clientes piden "con su nombre y teléfono, sin crear cuenta".
- **Retiro en local** como alternativa gratuita al envío: Caserito (Sarmiento 985), Teresa (Villa Crespo) y feelEAT (Caseros).
- **Plataforma**: feelEAT y Teresa muestran rutas `wp-content` y `add-to-cart`, señales de WordPress con WooCommerce. Es una inferencia a partir de las URLs, no algo que los sitios declaren.

**Implicancia para #4 (Cliente):** el dato mínimo que todos piden es nombre, teléfono (WhatsApp), dirección y barrio. El barrio importa porque define el día de reparto y si hay cobertura. El email es opcional en varios casos. Conviene guardar restricciones alimentarias (Viandita: "sin sal, celíaco") y el canal de origen.

## 2. Packs, abonos y recurrencia (insumo para #5)

- **Packs por cantidad con precio unitario decreciente**, sin suscripción automática. Caserito vende packs de 5, 10 o 14 ("Cuantas más, menos pagás cada una"). feelEAT vende combos de 12 a 56 viandas. Healthy & Gourmet vende 5 combos y gift cards de 5/10/14/20 viandas.
- **Plan semanal o mensual de entrega diaria**: Viandas Mar del Plata vende packs semanales de 5 (lunes a viernes) y 6 (lunes a sábado), y mensuales de 20, 24, 40, 48 y 60 viandas, con 7 a 10% de descuento "por pago en efectivo o transferencia por adelantado". Funciona como un abono, pero se contrata y paga como un pack, no como un débito automático.
- **Menú rotativo semanal**: Caserito "cambia completo cada viernes". Teresa: "Renovamos el menú cada semana", con platos fijos siempre disponibles. Healthy & Gourmet tiene 10 opciones "Actualizado semanalmente". El abono es de *cantidad*, y los platos se eligen de la carta de esa semana.
- **Abono como plantilla que genera pedidos**: Viandita (software) define los abonos "para clientes que piden siempre lo mismo, con días y cantidad fijos". Al publicar el menú de la semana se generan esos pedidos, que se pueden editar. Es el modelo más directo para #5.
- **Suscripción con cobro automático**: no encontré ninguna pyme de viandas relevada que la use. Mercado Pago ofrece "Suscripciones" con frecuencia "semanal, quincenal, mensual…", cobro automático después del primer pago y reintentos si el pago es rechazado. Se puede compartir como link por WhatsApp sin tener sitio web (https://www.mercadopago.com.ar/herramientas-para-vender/suscripciones).
- **Desconocido**: ninguna fuente pública explica qué pasa con los feriados, las pausas por vacaciones o las viandas no consumidas de un plan.

**Implicancia para #5:** modelar el abono como *cantidad por día y días fijos* (por ejemplo, 1 vianda de lunes a viernes) que genera pedidos concretos cuando se publica el menú semanal, editables uno por uno. El cobro del abono puede ir por adelantado (semanal o mensual) o por cuenta corriente. Las políticas de feriado y pausa las tiene que decidir el proyecto, porque el mercado no las publica.

## 3. Cierre de pedidos y planificación diaria (insumo para #5 y #6)

- **Siempre hay un horario de corte**, que depende del tipo de producto:
  - Fresco con entrega diaria: Mar del Plata cierra "hasta las 11:00 del día anterior". Los pedidos del lunes cierran el sábado a las 11. Después de eso, "quedan sujetos a disponibilidad".
  - Caserito: "Pedí antes de las 17".
  - Congelado con reparto en días fijos: feelEAT cierra 48 h antes (lunes 12 h para el miércoles, martes 12 h para el jueves, jueves 12 h para el sábado). Healthy & Gourmet: "Confirmá tu pedido con 48hs de anticipación".
  - Producción semanal: Almacén de Viandas toma pedidos "hasta los viernes 19hs de cada semana para ser entregados a la semana siguiente".
- **Cancelación**: Mar del Plata cobra los pedidos cancelados el mismo día. feelEAT acepta cancelar o reprogramar "hasta 24 horas antes".
- **Planificación de cocina**: los softwares del rubro calculan porciones y compras a partir de los pedidos cerrados. Viandita "calcula cuánto cocinar" y arma la lista de compras sumada por ingrediente. Punto Viandas ofrece un "plan de producción con cálculo de materias primas" y "planilla de cocina".
- **Cupos**: Viandita fija precio y cupo por plato y día. Punto Viandas permite un "tope diario de pedidos" y bloquear días o franjas.

**Implicancia:** el sistema necesita un *corte* configurable por día de entrega. Después del corte, los pedidos de ese día quedan cerrados y alimentan la producción (porciones por receta) y la lista de compras para inventario. También conviene que cada plato tenga un cupo diario opcional.

## 4. Entrega (insumo para #6)

- **Días de reparto fijos por zona o barrio** (lo más común en CABA). Caserito reparte los martes en Villa Urquiza, Chacarita y Devoto, los miércoles en Palermo y Retiro, los jueves en Belgrano y los viernes en Caballito, Flores y Parque Chacabuco. feelEAT reparte en CABA miércoles, jueves y sábado, y en el resto de la cobertura jueves y sábado. Semana Light reparte "todos los jueves entre 9-14hs".
- **Reparto diario en una franja**: Mar del Plata entrega "todos los dias en el transcurso de la mañana" dentro de un polígono delimitado por calles. Teresa entrega de lunes a viernes de 12 a 17 h, al día hábil siguiente del pago.
- **Costo de envío**: hay tres modelos. Tarifa fija por pedido (Teresa $4.000, Caserito $6.500), gratis por umbral o promoción (feelEAT "ENVÍO GRATIS", Semana Light) o incluido en el plan (Mar del Plata, Almacén de Viandas en zona oeste). El retiro en local es gratis.
- **Aviso al cliente**: feelEAT manda el día anterior un mail con el horario aproximado.
- **Entrega fallida**: feelEAT cobra $10.000 por la nueva entrega. En Mar del Plata, la vianda "vuelve a la empresa y queda un día más en cámara de frío" y, si no se retira, se da de baja.
- **Etiquetado**: Caserito etiqueta cada vianda con nombre del plato, fecha y forma de conservación. Punto Viandas automatiza la "impresión de etiquetas autoadhesivas".
- **Quién reparte**: ninguno de los sitios lo dice. Una nota de prensa menciona que Cook Fit envía "a través de un tercero" (fuente secundaria: https://caras.perfil.com/noticias/caras-like/cook-fit-comidas-saludables-y-deliciosas.phtml). Fudo ofrece "repartidores a demanda" (ver §6).

**Implicancia para #6:** modelar *zona* (barrio o polígono), con días de reparto, costo de envío (fijo, gratis desde un umbral o incluido) y franja horaria. Cada pedido se entrega a domicilio o se retira en el local. La hoja de reparto del día se agrupa por zona. Hay que tener un estado de entrega fallida y decidir si se recobra.

## 5. Formas de cobro (insumo para #9)

- **Combinación habitual**: efectivo, transferencia, Mercado Pago y tarjetas. feelEAT acepta "tarjetas de crédito y débito, transferencia, efectivo y Mercado Pago". Almacén de Viandas: "efectivo, transferencia bancaria, Mercado Pago!". Teresa acepta débito, crédito, Mercado Pago y transferencia.
- **Descuento por pagar con transferencia o efectivo**, con precio de lista más alto para tarjeta y Mercado Pago. Caserito: "10% OFF con transferencia". feelEAT: 5% por transferencia y 10% en efectivo. Mar del Plata: 7 a 10% en los planes mensuales pagados por adelantado en efectivo o transferencia.
- **Transferencia con comprobante por WhatsApp**: Healthy & Gourmet ("se envía el comprobante por WhatsApp") y Mar del Plata. La conciliación es manual.
- **Efectivo contra entrega**: Healthy & Gourmet ("Pagas al recibir tu pedido") y Almacén de Viandas.
- **Cobro por adelantado y semanal**: Mar del Plata: "El cobro es semanal y los platos de la semana se pagan por adelantado".
- **Cuenta corriente y saldo**: Viandita lleva una "cuenta corriente por cliente, con saldo calculado automáticamente". Ahí se registran pagos en efectivo o transferencia, y se puede conectar Mercado Pago. Punto Viandas (corporativo) usa prepago con saldo en cuenta y débito directo bancario vía TERTIUM ("Transforma cada pedido de vianda en un pago asegurado").
- **Costo de Mercado Pago**: en Suscripciones, la comisión depende del plazo de acreditación. Es 6,99% + IVA si se cobra al instante y baja a 1,49% + IVA a 35 días. Esto explica el descuento por transferencia que dan los negocios.

**Implicancia para #9:** registrar cada pago con su *medio* (efectivo, transferencia, Mercado Pago o tarjeta) y con un estado (pendiente, informado con comprobante, conciliado). Modelar el saldo del cliente como cuenta corriente, para soportar el prepago semanal o mensual, el pago contra entrega y las deudas. El precio puede depender del medio de pago (descuento por transferencia o efectivo).

## 6. Software que usan o se les ofrece

| Producto | Tipo | Qué cubre según su página | Precio publicado | Fuente |
|---|---|---|---|---|
| **Viandita** | Vertical para viandas de barrio, pensado para quien cocina solo | Menú semanal con cupos, pedidos por día, porciones, recetas y costo por porción, lista de compras, clientes con restricciones, cuenta corriente, cobros (efectivo, transferencia, Mercado Pago), abonos que generan pedidos al publicar el menú, tienda en subdominio. No menciona reparto, stock ni facturación | Gratis hasta 200 viandas por mes. Por encima, $18.000 por mes | https://viandita.com.ar/ |
| **Punto Viandas** | Vertical para viandas y catering corporativo (B2B) | Pedidos de comensales desde el celular, menús por empresa o área, topes y bloqueos, cancelaciones con aprobación, plan de producción con materias primas, planilla de cocina, reparto semanal y etiquetas, calificaciones, prepago con débito directo (TERTIUM), recomendaciones con IA | Desde $46.900 por mes (hasta 2.000 viandas) hasta $121.200 (hasta 10.000), sin IVA. Prueba gratis de 30 días | https://www.puntoviandas.com.ar/ |
| **Viandaz** (Movizen) | Vertical para viandas corporativas | Según su ficha en la App Store: toma de pedidos, planificación de compras, producción y raciones. Perfiles de proveedor, empresa cliente y empleado. Corte de pedidos por empresa con recordatorios | No publicado | Ficha de App Store "Marshall Catering", hoy devuelve 404: https://apps.apple.com/vc/app/marshall-catering/id6444410763. La información sale del resumen del buscador y no se pudo verificar en la página |
| **Fudo** | Gestión gastronómica general (restaurantes) | Tienda online, pedidos por WhatsApp con agentes de IA, repartidores a demanda, stock y caja | No verificado | Ficha de la empresa (secundaria): https://mx.computrabajo.com/fudo, https://www.capterra.es/software/1023879/fudo |
| **PXW (Pedidos por WhatsApp)** | Catálogo gratuito que arma el pedido y lo envía por WhatsApp | Catálogo, carrito y mensaje de WhatsApp. Sin gestión interna | Gratis ("Tu Tienda OnLine Gratis") | https://www.pedidosporwhatsapp.com.ar/Almacendeviandas |
| **WooCommerce/WordPress** | Tienda online genérica | Catálogo, carrito y checkout | — | Inferido de las URLs de feeleat.com.ar y viandasdeteresa.com.ar |
| **Mercado Pago Suscripciones** | Cobro recurrente | Planes de semanal a anual, link por WhatsApp, reintentos | 1,49% a 6,99% + IVA según plazo | https://www.mercadopago.com.ar/herramientas-para-vender/suscripciones |

Lectura: el mercado se divide en dos segmentos. (a) **Particulares (B2C)**: viandas de barrio o saludables que venden por web o WhatsApp, cobran por transferencia o Mercado Pago y operan sobre todo con tienda genérica más WhatsApp y planillas. Viandita es el producto vertical que apunta a este segmento. (b) **Corporativo (B2B)**: la empresa cliente tiene empleados que piden cada día, y requiere cortes por empresa, menús por cliente y cobro por prepago o débito. Punto Viandas y Viandaz apuntan acá. Según notas de prensa, los proveedores corporativos exigen mínimos diarios, por ejemplo más de 25 comidas por día en Social Lunch (fuente secundaria: https://www.sociallunch.com.ar/category/preguntas-frecuentes, no verificada en la página).

## 7. Resumen para los tickets

- **#4 Cliente**: nombre, teléfono o WhatsApp (obligatorio), dirección y barrio (definen la zona), email opcional, restricciones alimentarias y canal de origen. Opcional: tipo de cliente (particular o empresa) si se quiere dejar abierto el B2B.
- **#5 Pedidos recurrentes**: el abono es una plantilla de días y cantidad que genera pedidos cuando se publica el menú semanal rotativo, y esos pedidos se pueden editar. Hay un corte configurable (día anterior a una hora fija, o 48 h). Feriados, pausas y viandas no consumidas son políticas propias que hay que definir.
- **#6 Entrega**: zona con días de reparto, franja y costo de envío (fijo, gratis desde un umbral o incluido). Alternativa de retiro en local. Hoja de reparto por zona y día. Estado de entrega fallida.
- **#9 Cobro**: efectivo, transferencia (con comprobante y conciliación manual), Mercado Pago y tarjeta. Descuento según el medio de pago. Cuenta corriente por cliente para prepago semanal o mensual, pago contra entrega y deudas.
