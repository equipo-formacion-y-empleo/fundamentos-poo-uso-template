# Ex03c_InstanceMethodsLogistics

## 🎯 Objetivo

Practicar el uso de **métodos de instancia** del dominio de logística para gestionar un envío completo: agregar paquetes, calcular peso total y cambiar estados.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex03c_InstanceMethodsLogistics` y agrega paquete: `dotnet add package Logistics`

## 🎓 Problema

En este ejercicio trabajarás con las clases `Shipment` y `Package` del dominio de logística para gestionar un envío completo. Practicarás el uso de **métodos de instancia** que agregan elementos y cambian el estado de un objeto.

Debes crear un envío, agregarle paquetes, calcular el peso total y cambiar su estado a medida que progresa la entrega.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string tracking1 = "PKG-001";
   double peso1 = 5.5;
   string tracking2 = "PKG-002";
   double peso2 = 3.2;
   ```
2. Crear un envío usando: `new Shipment()` (el ID se genera automáticamente)
3. Crear y agregar primer paquete: Crea `Package` con `tracking1` y `peso1`, luego usa `shipment.AddPackage(paquete1)`
4. Crear y agregar segundo paquete: Crea otro `Package` con `tracking2` y `peso2`, agrégalo
5. Calcular peso total usando: `shipment.GetTotalWeight()` y mostrar `Packages.Count`
6. Cambiar estados: Usa `Ship()` para estado en tránsito, luego `Deliver()` para entregado
7. Mostrar resultados después de cada fase

**Nota:** Cambiar los valores de `tracking1`, `peso1`, `tracking2` o `peso2` hará que los datos y totales mostrados varíen.

## Salida Esperada

**Ejemplo 1: Con `tracking1 = "PKG-001"`, `peso1 = 5.5`, `tracking2 = "PKG-002"`, `peso2 = 3.2`:**
```
=== Sistema de Gestión de Envíos ===
Creando envío ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
Estado inicial: Pending

Agregando paquetes...
Paquete agregado: PKG-001 (5.5 kg)
Paquete agregado: PKG-002 (3.2 kg)

Peso total del envío: 8.7 kg
Total de paquetes: 2

Enviando...
Estado: Shipped

Entregando...
Estado: Delivered
```

**Ejemplo 2: Si cambias `tracking1 = "INT-001"`, `peso1 = 12.8`, `tracking2 = "INT-002"`, `peso2 = 6.5`:**
```
=== Sistema de Gestión de Envíos ===
Creando envío ID: b2c3d4e5-f6a7-8901-bcde-f12345678901
Estado inicial: Pending

Agregando paquetes...
Paquete agregado: INT-001 (12.8 kg)
Paquete agregado: INT-002 (6.5 kg)

Peso total del envío: 19.3 kg
Total de paquetes: 2

Enviando...
Estado: Shipped

Entregando...
Estado: Delivered
```
