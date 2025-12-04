# Ex03b_InstanceMethodsDomain

## 🎯 Objetivo

Practicar el uso de **métodos de instancia** del dominio comercial para simular el flujo completo de un pedido: crear cliente, productos, agregar líneas y aplicar descuentos.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex03b_InstanceMethodsDomain` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

En este ejercicio simularás el flujo completo de un pedido comercial usando las clases del dominio de negocio. El objetivo es practicar el uso de **métodos de instancia** que modifican el estado de los objetos.

Debes crear un pedido, agregarle productos, calcular el subtotal, aplicar un descuento y mostrar el resultado final.

### Pasos a realizar:

1. Define cuatro variables que puedas cambiar:
   ```csharp
   string sku = "LAPTOP-001";
   int cantidad = 2;
   decimal precio = 799.99m;
   decimal descuento = 10m;
   ```
2. Crear un cliente usando: `new Customer("Juan Pérez", "juan@example.com")`
3. Crear un producto usando: `new Product()` y luego asignar propiedades (o usar constructor si existe)
4. Crear un pedido usando: `new Order(new OrderNumber("ORD-001"), cliente)`
5. Agregar una línea al pedido con el producto, cantidad y precio
6. Calcular el subtotal del pedido
7. Aplicar descuento porcentual usando el método correspondiente
8. Mostrar el total final y el número de líneas

**Nota:** Cambiar los valores de `sku`, `cantidad`, `precio` o `descuento` hará que los cálculos y totales mostrados varíen.

## Salida Esperada

**Ejemplo 1: Con `sku = "LAPTOP-001"`, `cantidad = 2`, `precio = 799.99m`, `descuento = 10m`:**
```
=== Sistema de Pedidos ===
Creando pedido ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890

Agregando líneas al pedido...
Línea agregada: 2x LAPTOP-001 @ 799.99 cada uno

Subtotal antes de descuento: 1599.98

Aplicando descuento del 10%...
Descuento aplicado: 159.998

Total final: 1439.982
Total de líneas: 1
```

**Ejemplo 2: Si cambias `sku = "MOUSE-002"`, `cantidad = 5`, `precio = 29.99m`, `descuento = 5m`:**
```
=== Sistema de Pedidos ===
Creando pedido ID: b2c3d4e5-f6a7-8901-bcde-f12345678901

Agregando líneas al pedido...
Línea agregada: 5x MOUSE-002 @ 29.99 cada uno

Subtotal antes de descuento: 149.95

Aplicando descuento del 5%...
Descuento aplicado: 7.4975

Total final: 142.4525
Total de líneas: 1
```
