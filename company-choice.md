# Elección de empresa

## Empresa seleccionada: **TrackFlow**

TrackFlow es una empresa de logística de última milla y almacén (EE. UU. + España). Ver [CONTEXT.es.md](./CONTEXT.es.md).

## Motivo de la elección

Actualmente trabajo en una distribuidora de alimentos, por lo que conozco de primera mano lo complicado que es:

- **Llevar un inventario real y confiable**, sin caer en errores que generan pérdidas o merma de producto.
- **Rastrear la mercancía** desde que sale del almacén hasta su llegada a los distintos puntos de entrega.

Elegir TrackFlow me permite trabajar sobre problemas que vivo en mi día a día y aplicar lo aprendido en el curso a un contexto que entiendo bien.

## Objetivos del proyecto

1. **Inventario preciso:** reducir errores de conteo, pérdidas y merma.
2. **Trazabilidad de envíos:** conocer en todo momento el estado y la ubicación de la mercancía antes de llegar a cada punto de entrega.
3. **Automatizar el flujo de entrada y salida del inventario:** que los movimientos de recepción y despacho se registren y actualicen de forma automática, minimizando la intervención manual y los errores asociados.

## Mi idea de Agente de IA

**Agente de Inventario de Almacén** (Operaciones de Almacén de TrackFlow, a cargo de Ana Whitfield).

### Qué haría

Sería como un encargado de inventario que nunca duerme y que vigila los dos almacenes (Los Ángeles y Zaragoza) a la vez. Su trabajo:

- **Registrar entradas y salidas solo.** Cuando llega mercancía o sale un pedido, el agente actualiza el inventario sin que nadie tenga que transcribirlo a mano. Esto incluye leer los pedidos que hoy llegan por correo en formatos distintos.
- **Responder "¿cuánto hay de este producto?"** para cualquier SKU, en cualquiera de los dos almacenes, con datos al momento.
- **Detectar errores y mermas a tiempo.** Si lo que dice el sistema no cuadra con lo que se movió (por ejemplo, salieron 100 unidades pero solo se descontaron 90), avisa enseguida en lugar de descubrirlo semanas después.
- **Avisar cuando el stock está bajo** al equipo de compras y a las marcas cliente.
- **Seguir la mercancía hasta su entrega**, para saber en qué punto del camino está cada envío.

### Qué información necesitaría

- **Inventario actual** de cada almacén: el sistema comercial de Los Ángeles y la hoja de cálculo de Zaragoza.
- **Pedidos entrantes**, que hoy llegan por correo.
- **Movimientos de mercancía:** recepciones, picking (preparación de pedidos) y despachos a los transportistas.
- **Estado de los envíos**, según informan los transportistas (UPS, FedEx, MRW, SEUR, etc.).
- **Reglas del negocio:** el nivel mínimo de stock por producto, qué diferencia se considera un error y a quién avisar en cada caso.

### Qué produciría

- Un **inventario unificado y actualizado**, con el stock real de cada SKU en ambos almacenes.
- **Alertas claras**: stock bajo, diferencias de inventario y posibles pérdidas o mermas, indicando qué producto, dónde y cuánto.
- **Registros automáticos** de cada entrada y salida, para saber qué pasó con cada unidad.
- **Respuestas en lenguaje natural** a preguntas del equipo, como "¿cuántas unidades del SKU X quedan en Zaragoza?".
- Un **resumen diario** para Operaciones con lo que entró, lo que salió y lo que requiere atención.
