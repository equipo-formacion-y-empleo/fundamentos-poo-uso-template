# Ex01b_PropertiesDomain

## 🎯 Objetivo

Practicar el uso de **propiedades** para asignar y modificar el estado de objetos del dominio comercial, trabajando con la clase `Product`.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex01b_PropertiesDomain` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

En este ejercicio trabajarás con la clase `Product` del dominio comercial para gestionar productos. El objetivo es practicar el uso de propiedades para asignar y modificar el estado de un objeto.

Debes crear un producto vacío y luego asignar sus datos (SKU, descripción y precio) usando únicamente las propiedades de la clase, sin usar constructores con parámetros.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string sku = "LAPTOP-001";
   string nombre = "Laptop HP 15\"";
   decimal precio = 799.99m;
   ```
2. Crear un objeto `Product` usando el constructor sin parámetros: `new Product()`
3. Asignar valores a las propiedades usando las variables:
   - `product.Sku = sku;`
   - `product.Description = nombre;`
   - `product.Price = new Money(precio, "USD");`
4. Mostrar en consola el estado inicial del producto (SKU, descripción y precio)
5. Modificar la propiedad `Description` agregando ` (Reacondicionado)` al final
6. Mostrar en consola el estado final

**Nota:** Cambiar los valores de `sku`, `nombre` o `precio` en el código hará que la salida varíe.

### Restricción importante:
Todo debe hacerse mediante propiedades. No uses constructores con parámetros ni métodos auxiliares para esta tarea.

## Herramientas Disponibles

**Clase:** `Product` (Domain)
- **Constructor sin parámetros:** `new Product()`
- **Propiedad `Sku`:** Código único del producto (lectura/escritura)
- **Propiedad `Description`:** Descripción del producto (lectura/escritura)
- **Propiedad `Price`:** Precio como objeto `Money` (lectura/escritura)

**Clase:** `Money` (Domain)
- **Constructor:** `new Money(decimal amount, string currency)` - Crea un objeto Money con cantidad y moneda

**Tarea:** Mostrar el producto inicial, modificar la descripción, y mostrar el resultado actualizado.

## Salida Esperada

**Ejemplo 1: Con `sku = "LAPTOP-001"`, `nombre = "Laptop HP 15\""`, `precio = 799.99m`:**
```
=== Gestión de Productos ===
Producto creado:
  SKU: LAPTOP-001
  Descripción: Laptop HP 15"
  Precio: 799.99

Modificando descripción a: Laptop HP 15" (Reacondicionado)

Producto actualizado:
  SKU: LAPTOP-001
  Descripción: Laptop HP 15" (Reacondicionado)
  Precio: 799.99
```

**Ejemplo 2: Si cambias `sku = "MOUSE-002"`, `nombre = "Mouse Logitech"`, `precio = 29.99m`:**
```
=== Gestión de Productos ===
Producto creado:
  SKU: MOUSE-002
  Descripción: Mouse Logitech
  Precio: 29.99

Modificando descripción a: Mouse Logitech (Reacondicionado)

Producto actualizado:
  SKU: MOUSE-002
  Descripción: Mouse Logitech (Reacondicionado)
  Precio: 29.99
```
