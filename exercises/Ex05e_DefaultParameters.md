# Ex05e_DefaultParameters

## 🎯 Objetivo

Practicar el concepto de **parámetros por defecto** simulado mediante sobrecarga de métodos, trabajando con la clase `Order` del dominio comercial.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex05e_DefaultParameters` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

En este ejercicio trabajarás con el concepto de **parámetros por defecto** simulado mediante sobrecarga de métodos. C# no tiene parámetros opcionales en el sentido tradicional, pero se puede simular con sobrecarga.

La clase `Order` tiene dos versiones del método `ApplyPercentageDiscount()`:
- Una que requiere especificar la razón del descuento
- Otra que usa una razón por defecto automáticamente

Debes crear dos pedidos idénticos y aplicar el mismo descuento de dos formas diferentes para comprobar que el resultado es el mismo.

### Pasos a realizar:
1. **Definir las variables:** `string skuProducto`, `decimal precioProducto`, `int cantidad`, `decimal porcentajeDescuento`, `string razonPersonalizada` (puedes usar los valores sugeridos o experimentar con otros)
2. **Crear primer pedido**: Crea cliente, producto y pedido. Agrega una línea con cierta cantidad.
3. **Aplicar descuento con razón explícita**: Usa `order1.ApplyPercentageDiscount(porcentaje, "Descuento promocional")` especificando la razón.
4. **Obtener total del primer pedido**: Guarda el total en una variable.
5. **Crear segundo pedido idéntico**: Repite el proceso de creación con los mismos datos.
6. **Aplicar descuento sin razón**: Usa `order2.ApplyPercentageDiscount(porcentaje)` sin especificar razón - el método usará una razón por defecto.
7. **Verificar igualdad**: Comprueba que ambos totales son iguales y muéstralo en consola.

### Concepto clave:
Mediante **sobrecarga**, se puede simular parámetros por defecto: una versión del método con todos los parámetros, y otra que llama a la primera con valores predeterminados.

## 🛠️ Herramientas Disponibles

### Clase `Order`

```csharp
// Factory method
Order Order.Create(OrderNumber orderNumber, Customer customer)

// Añadir línea con precio del producto
void AddLine(Product product, int quantity)

// Aplicar descuento con razón personalizada
void ApplyPercentageDiscount(decimal percentage, string reason)

// Aplicar descuento con razón por defecto
void ApplyPercentageDiscount(decimal percentage)

// Propiedad calculada (incluye descuento)
Money Total { get; }
```

### Clases Auxiliares

```csharp
// Product
Product product = new Product(string sku, string description, Money price);

// OrderNumber
OrderNumber OrderNumber.New(); // Genera número único

// Customer
Customer customer = new Customer(string name, string email);

// Money
Money.Euros(decimal amount)
```

## 💡 Pista de Implementación

```csharp
using Domain;

Console.WriteLine("=== Sistema de Pedidos con Parámetros por Defecto ===");

string skuProducto = "MONITOR-001";
string skuProducto = "MONITOR-001";
decimal precioProducto = 299.99m;
int cantidad = 3;
decimal porcentajeDescuento = 10m;
string razonPersonalizada = "Cliente VIP";

// ... tu código aquí ...
```

## Salida Esperada

**Ejemplo 1: Con valores por defecto:**
```
=== Sistema de Pedidos con Parámetros por Defecto ===

Pedido 1 (con razón personalizada):
- Producto: MONITOR-001
- Cantidad: 3 @ 299.99 EUR = 899.97 EUR
- Descuento: 10% (Cliente VIP) = -89.997 EUR
- Total: 809.973 EUR

Pedido 2 (con razón por defecto):
- Producto: MONITOR-001
- Cantidad: 3 @ 299.99 EUR = 899.97 EUR
- Descuento: 10% (Descuento aplicado) = -89.997 EUR
- Total: 809.973 EUR

Verificación: Los totales son iguales ✓
```

**Ejemplo 2: Si cambias `cantidad = 2`, `porcentajeDescuento = 15m`, `razonPersonalizada = "Promoción especial"`:**
```
=== Sistema de Pedidos con Parámetros por Defecto ===

Pedido 1 (con razón personalizada):
- Producto: MONITOR-001
- Cantidad: 2 @ 299.99 EUR = 599.98 EUR
- Descuento: 15% (Promoción especial) = -89.997 EUR
- Total: 509.983 EUR

Pedido 2 (con razón por defecto):
- Producto: MONITOR-001
- Cantidad: 2 @ 299.99 EUR = 599.98 EUR
- Descuento: 15% (Descuento aplicado) = -89.997 EUR
- Total: 509.983 EUR

Verificación: Los totales son iguales ✓
```
