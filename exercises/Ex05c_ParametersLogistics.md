# Ex05c_ParametersLogistics

## 🎯 Objetivo

Practicar el uso de **métodos estáticos con parámetros** trabajando con la clase `ShippingCalculator` del dominio de logística para calcular costos de envío con descuentos acumulativos.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex05c_ParametersLogistics` y agrega paquete: `dotnet add package Logistics`

## 🎓 Problema

En este ejercicio trabajarás con la clase `ShippingCalculator` del dominio de logística para calcular el costo de un envío aplicando descuentos secuenciales.

Debes calcular el costo base de un envío según su peso y distancia, aplicar dos descuentos de forma acumulativa, y mostrar el desglose completo del cálculo.

### Pasos a realizar:

1. Define cuatro variables que puedas cambiar:
   ```csharp
   double peso = 10.0;
   int distancia = 500;
   decimal descuento1 = 10m;
   decimal descuento2 = 5m;
   ```
2. Calcular costo base usando: `ShippingCalculator.CalculateCost(peso, distancia)`
3. Aplicar primer descuento usando: `ShippingCalculator.ApplyDiscount(costoBase, descuento1)`
4. Aplicar segundo descuento usando: `ShippingCalculator.ApplyDiscount(costoConDescuento1, descuento2)` (acumulativo)
5. Calcular ahorro: `costoBase - costoFinal` y el porcentaje: `(ahorro / costoBase) * 100`
6. Mostrar desglose completo con costo base, descuentos, costo final y ahorro

**Nota:** Cambiar los valores de `peso`, `distancia`, `descuento1` o `descuento2` hará que todos los cálculos varíen.

## Herramientas Disponibles

**Clase:** `ShippingCalculator` (Logistics) - Requiere `using Logistics;`
- **Método estático:** `CalculateCost(double weightKg, int distanceKm)`
  - Devuelve: Costo base (decimal)
  - Fórmula interna: tarifa base + (peso × tarifa_peso) + (distancia × tarifa_distancia)
- **Método estático:** `ApplyDiscount(decimal cost, decimal discountPercent)`
  - Devuelve: Costo con descuento aplicado
  - Validación: Porcentaje entre 0-100

**Cálculos:** 
- Descuentos son acumulativos (aplicar uno tras otro)
- Ahorro total = costo_base - costo_final
- Porcentaje de ahorro = (ahorro / costo_base) × 100

## Comportamiento

El programa debe:
1. Calcular el costo base de un envío
2. Aplicar descuentos múltiples usando `ApplyDiscount()` con `params`
3. Usar `out` para obtener el detalle del descuento
4. Mostrar el desglose completo del cálculo

## 💡 Pista de Implementación

```csharp
using Logistics;

Console.WriteLine("=== Calculadora de Envíos ===");

double peso = 10.0;
int distancia = 500;
decimal descuento1 = 10m;
decimal descuento2 = 5m;

// ... tu código aquí ...
```

## Salida

El programa imprime:
```
=== Calculadora de Envíos ===

Parámetros:
- Peso: <peso> kg
- Distancia: <distancia> km

Costo base: <costo_base> €

Aplicando descuentos:
- Descuento 1: <desc1>%
- Descuento 2: <desc2>%

Desglose:
- Descuento total: <descuento_total> €
- Costo final: <costo_final> €

Ahorro: <ahorro> € (<porcentaje>%)
```

## Ejemplo de Salida

### Con valores por defecto:

**Salida:**
```
=== Calculadora de Envíos ===

Parámetros:
- Peso: 10.0 kg
- Distancia: 500 km

Costo base: 75.00 €

Aplicando descuentos:
- Descuento 1: 10%
- Descuento 2: 5%

Desglose:
- Descuento total: 11.25 € (10% + 5% sobre resto)
- Costo final: 63.75 €

Ahorro: 11.25 € (15.0%)
```

### Con peso = 25.5, distancia = 1000, descuento1 = 15m, descuento2 = 10m:

**Salida:**
```
=== Calculadora de Envíos ===

Parámetros:
- Peso: 25.5 kg
- Distancia: 1000 km

Costo base: 165.00 €

Aplicando descuentos:
- Descuento 1: 15%
- Descuento 2: 10%

Desglose:
- Descuento total: 38.78 € (15% + 10% sobre resto)
- Costo final: 126.23 €

Ahorro: 38.78 € (23.5%)
```

### Con peso = 5.0, distancia = 200, descuento1 = 0m, descuento2 = 0m:

**Salida:
```
=== Calculadora de Envíos ===

Parámetros:
- Peso: 5.0 kg
- Distancia: 200 km

Costo base: 30.00 €

Aplicando descuentos:
(Sin descuentos)

Desglose:
- Descuento total: 0.00 €
- Costo final: 30.00 €

Ahorro: 0.00 € (0.0%)
```

## Conceptos Clave

- **Namespace:** Requiere `using Logistics;`
- **Parámetro `out`:** Devuelve el desglose del descuento además del costo final
- **Parámetro `params`:** Permite aplicar cantidad variable de descuentos
- **Descuentos Acumulativos:** Cada descuento se aplica sobre el resultado anterior
- **Cálculos de Negocio:** Fórmulas específicas del dominio de logística
