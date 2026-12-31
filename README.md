# Generador de Tickets

Clon funcional de un generador de notas de venta en formato ticket, para crear comprobantes cuando entregan tickets a mano y Finanzas pide un ticket formal del gasto o la fianza.

## Uso
Abre la página, captura emisor, cliente y productos; la vista previa se actualiza al instante.

Funciones:
- 12 tipos de documento (nota de venta, vale, cotización, recibo por caja chica, etc.)
- Folio consecutivo persistente, fecha, moneda por país, separador decimal
- IVA incluido o no, con desglose automático y total en letra
- Productos reutilizables guardados en el navegador
- **Código general del ticket irrepetible**: 12 caracteres al azar (ej. `21TXFuT5aQN1`), generado con aleatoriedad segura y sin repetirse en el mismo navegador; botón para generar uno nuevo y código nuevo automático al pasar de folio
- **Marca de agua leve** con el nombre del negocio capturado, en diagonal sobre todo el ticket
- Letra tipo máquina de tickets (monoespaciada) y ancho de papel térmico: 80 mm o 58 mm, además de A4
- **Hora del ticket** junto a la fecha (se precarga con la hora actual y se puede editar)
- **4 versiones de ticket con lenguaje propio** (no solo cambia la forma): 1 Térmica clásica («Vuelva pronto», «Total»), 2 Premium («Gracias por su preferencia», «Total a pagar», «su código es la llave de su compra»), 3 Compacta (cierre breve, «Importe total») y 4 Detallada formal («Total general», política de aclaraciones/cambios con el código en 7 días)
- **El código también va en código de barras (CODE128) y en QR**, a elegir: barras, QR o ambos; ambos leen el mismo código general
- **Sin datos del cliente**: es ticket al público en general, solo salen los datos del negocio
- **Formato de ticket real de tienda** (según ejemplo de ticket de cadena): razón social y régimen fiscal en el encabezado, línea de sucursal (número, nombre y dirección), «Num. Ticket / Caja / Vendedor», código de 13 dígitos automático por producto bajo su nombre, totales con flecha (SUB-TOTAL, DESCUENTO, TOTAL, IVA, EFECTIVO, OTROS, CAMBIO calculado solo), renglón «AHORRASTE $…» con texto del programa, y fecha-hora con segundos al final (AAAA-MM-DD HH:MM:SS)
- **Aleatorios automáticos por ticket** (editables): caja (01–06), vendedor (número de 5 dígitos), segundos de la hora y código de cada producto; se regeneran al pasar al siguiente folio
- **Dirección del local o tienda**: campo marcado como requerido en los datos del emisor y se imprime bajo el nombre del negocio
- Imprimir, descargar PDF y copiar para WhatsApp
- Sin registro; los datos viven solo en el navegador del usuario

## En línea
GitHub Pages: https://akhlay.github.io/generador-tickets/
