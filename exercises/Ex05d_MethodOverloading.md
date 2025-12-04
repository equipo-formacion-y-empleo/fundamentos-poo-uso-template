# Ex05d_MethodOverloading

## 🎯 Objetivo

Practicar el concepto de **sobrecarga de métodos** (method overloading) trabajando con la clase `Order` del dominio comercial para entender cómo un mismo método puede tener diferentes comportamientos según los parámetros.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex05d_MethodOverloading` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

En este ejercicio trabajarás con la **sobrecarga de métodos**, una característica de POO que permite tener varios métodos con el mismo nombre pero diferentes parámetros.

La clase `Order` tiene dos versiones del método `AddLine()`:
- Una que usa el precio del producto automáticamente
- Otra que permite especificar un precio personalizado

Debes crear un pedido y agregar dos líneas usando ambas versiones del método para ver cómo funciona la sobrecarga.

### Pasos a realizar:
1. **Definir las variables:** `string skuProducto1`, `decimal precioProducto1`, `int cantidadLinea1`, `string skuProducto2`, `decimal precioProducto2`, `int cantidadLinea2`, `decimal precioEspecial` (puedes usar los valores sugeridos o experimentar con otros)
2. **Crear cliente y pedido**: Crea un `Customer` y un `Order` con su número.
3. **Crear productos**: Crea dos productos con SKU, descripción y precio.
4. **Agregar primera línea (sin precio personalizado)**: Usa `order.AddLine(producto1, cantidad)` - el método usará automáticamente el precio del producto.
5. **Agregar segunda línea (con precio personalizado)**: Usa `order.AddLine(producto2, cantidad, precioEspecial)` - aquí especificas un precio diferente al del producto (por ejemplo, un precio promocional).
6. **Mostrar total**: Imprime el total del pedido que incluye ambas líneas.

### Concepto clave:
La **sobrecarga de métodos** permite que `AddLine` tenga diferentes comportamientos dependiendo de los parámetros que le pases. El compilador elige automáticamente qué versión usar según los argumentos.

## 🛠️ Herramientas Disponibles

### Clase `Order`

```csharp
// Factory method
Order Order.Create(OrderNumber orderNumber, Customer customer)

// Sobrecarga 1: Precio personalizado
void AddLine(Product product, int quantity, Money unitPrice)

// Sobrecarga 2: Usa precio del producto
void AddLine(Product product, int quantity)

// Propiedad calculada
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

Console.WriteLine("=== Sistema de Pedidos con Sobrecarga ===");

string skuProducto1 = "LAPTOP-001";
decimal precioProducto1 = 899.99m;
int cantidadLinea1 = 2;
string skuProducto2 = "MOUSE-002";
decimal precioProducto2 = 25.50m;
int cantidadLinea2 = 5;
decimal precioEspecial = 20.00m;

// ... tu código aquí ...
```

## Salida Esperada

**Ejemplo 1: Con valores por defecto:**
```
=== Sistema de Pedidos con Sobrecarga ===

Línea 1 (sin precio personalizado):
- 2x LAPTOP-001 @ 899.99 EUR = 1799.98 EUR

Línea 2 (con precio personalizado):
- 5x MOUSE-002 @ 20.00 EUR (en lugar de 25.50 EUR) = 100.00 EUR

Total del pedido: 1899.98 EUR
```

**Ejemplo 2: Si cambias `cantidadLinea1 = 1`, `cantidadLinea2 = 10`, `precioEspecial = 15.00m`:**
```
=== Sistema de Pedidos con Sobrecarga ===

Línea 1 (sin precio personalizado):
- 1x LAPTOP-001 @ 899.99 EUR = 899.99 EUR

Línea 2 (con precio personalizado):
- 10x MOUSE-002 @ 15.00 EUR (en lugar de 25.50 EUR) = 150.00 EUR

Total del pedido: 1049.99 EUR
```
