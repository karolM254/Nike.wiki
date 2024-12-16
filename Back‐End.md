# Desarrollo del Código

Este código fue desarrollado por el equipo de trabajo conformado por los siguientes integrantes. A continuación, se especifican las partes del código realizadas por cada uno:

## Participantes
- **Juan Esteban Soto**
- **Johan Sebastian Mina**
- **Juan Sebastian Duque**
- **Edwin Andres Rangel**
- **Juan David Villamil**
- **Carlos Eduardo Arias**

## Responsabilidades

### Juan Esteban Soto
- Implementación de los estados `cantidades` y su integración con `localStorage`.
- Funciones para incrementar y disminuir cantidades (`incrementarCantidad` y `disminuirCantidad`).
- Lógica para calcular subtotales (`calcularSubtotal`) y el total de la compra (`calcularTotal`).

### Johan Sebastian Mina
- Diseño y funcionalidad del componente `EntregaCarrito`.
- Navegación y estilización del botón "Realizar Compra".
- Integración del cálculo total y verificación del carrito vacío.

### Juan Sebastian Duque
- Desarrollo del componente `GridCarrito`.
- Mapeo de productos en el carrito y creación de las filas correspondientes.
- Estructura y diseño de la tabla de productos en el carrito.

### Edwin Andres Rangel
- Implementación del componente `CantidadProducto`.
- Lógica para mostrar y manejar los controles de cantidad por producto.
- Creación de botones para aumentar y disminuir cantidades.

### Juan David Villamil
- Creación del componente `SubtotalEliminar`.
- Manejo de la funcionalidad para calcular subtotales y eliminar productos del carrito.
- Integración de iconos y manejo de estilos asociados.

### Carlos Eduardo Arias
- Desarrollo del componente `Compras1`.
- Implementación de formularios para datos personales.
- Integración con la API de WooCommerce para procesar órdenes y generación de `paymentUrl`.
- Manejo de modales para confirmación de compra y factura electrónica.

## Código Original
El código se puede consultar en los archivos correspondientes:
- `Carrito.json`
- `Compras1.js`
