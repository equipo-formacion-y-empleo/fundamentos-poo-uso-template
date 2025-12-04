# Ex01c_PropertiesLogistics

## 🎯 Objetivo

Practicar el uso de **propiedades** para asignar y modificar el estado de objetos del dominio de logística, trabajando con la clase `Package`.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex01c_PropertiesLogistics` y agrega paquete: `dotnet add package Logistics`

## 🎓 Problema

En este ejercicio trabajarás con la clase `Package` del dominio de logística para registrar la información de un paquete. Practicarás la asignación y modificación de propiedades de un objeto.

Debes crear un paquete vacío, asignarle sus datos (número de seguimiento, destino y peso), y luego actualizar el destino.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string trackingNumber = "PKG-2024-001";
   string destination = "Madrid, España";
   double weightKg = 2.5;
   ```
2. Crear un objeto `Package` usando el constructor sin parámetros: `new Package()`
3. Asignar valores a las propiedades usando las variables:
   - `package.TrackingNumber = trackingNumber;`
   - `package.Destination = destination;`
   - `package.WeightKg = weightKg;`
4. Mostrar en consola los valores asignados (número de seguimiento, destino y peso)
5. Modificar la propiedad `Destination` agregando ` (Actualizado)` al final
6. Mostrar en consola los valores finales

**Nota:** Cambiar los valores de `trackingNumber`, `destination` o `weightKg` en el código hará que la salida varíe.

### Restricción importante:
Solo usa propiedades para asignar y modificar los datos. No uses métodos ni lógica adicional.

## Herramientas Disponibles

**Clase:** `Package` (Logistics)
- **Constructor sin parámetros:** `new Package()`
- **Propiedad `TrackingNumber`:** Número de seguimiento (lectura/escritura)
- **Propiedad `Destination`:** Destino del paquete (lectura/escritura)
- **Propiedad `WeightKg`:** Peso en kilogramos (lectura/escritura)

**Tarea:** Registrar el paquete con los datos iniciales, actualizar el destino, y mostrar ambos estados.

## Salida Esperada

**Ejemplo 1: Con `trackingNumber = "PKG-2024-001"`, `destination = "Madrid, España"`, `weightKg = 2.5`:**
```
=== Sistema de Seguimiento de Paquetes ===
Paquete creado:
  Tracking: PKG-2024-001
  Destino: Madrid, España
  Peso: 2.5 kg

Modificando destino a: Madrid, España (Actualizado)

Paquete actualizado:
  Tracking: PKG-2024-001
  Destino: Madrid, España (Actualizado)
  Peso: 2.5 kg
```

**Ejemplo 2: Si cambias `trackingNumber = "INT-2024-999"`, `destination = "New York, USA"`, `weightKg = 15.8`:**
```
=== Sistema de Seguimiento de Paquetes ===
Paquete creado:
  Tracking: INT-2024-999
  Destino: New York, USA
  Peso: 15.8 kg

Modificando destino a: New York, USA (Actualizado)

Paquete actualizado:
  Tracking: INT-2024-999
  Destino: New York, USA (Actualizado)
  Peso: 15.8 kg
```
