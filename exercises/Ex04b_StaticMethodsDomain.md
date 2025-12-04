# Ex04b_StaticMethodsDomain

## 🎯 Objetivo

Practicar el uso de **métodos estáticos de utilidad** trabajando con la clase `Money` del dominio comercial para realizar operaciones entre importes monetarios.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex04b_StaticMethodsDomain` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

En este ejercicio trabajarás con **métodos estáticos de utilidad** de la clase `Money` del dominio comercial. Estos métodos permiten realizar operaciones entre objetos `Money` sin necesidad de llamarlos desde una instancia específica.

Debes comparar dos precios, convertir monedas, calcular descuentos y determinar el mayor precio.

### Pasos a realizar:
1. **Definir las variables:** `decimal precio1`, `decimal precio2`, `decimal tasaUSD`, `decimal descuento` (puedes usar los valores sugeridos o experimentar con otros)
2. **Crear dos importes**: Usa el método estático `Money.Euros(precio1)` y `Money.Euros(precio2)` para crear dos objetos Money en euros.
3. **Comparar importes**: Usa el método estático `Money.Compare(importe1, importe2)` para obtener la diferencia entre ambos precios.
4. **Obtener el mayor**: Usa el método estático `Money.Max(importe1, importe2)` para determinar cuál es el precio más alto.
5. **Convertir moneda**: Usa el método estático `Money.Convert(importe1, "USD", tasaUSD)` para convertir el primer importe a dólares usando la tasa de cambio.
6. **Calcular descuento**: Usa el método estático `Money.CalculateDiscount(importe1, descuento)` para aplicar un porcentaje de descuento.
7. **Mostrar resultados**: Imprime todos los cálculos de forma clara, mostrando los importes con su moneda.

### Característica importante:
Los métodos estáticos de `Money` actúan como **funciones de utilidad** que operan sobre objetos Money, pero se llaman desde la clase (`Money.Metodo()`) en lugar de desde una instancia.

## Salida Esperada

**Ejemplo 1: Con `precio1 = 99.99m`, `precio2 = 149.99m`, `tasaUSD = 1.1m`, `descuento = 15m`:**
```
=== Conversor de Monedas ===

Importe 1: 99.99 EUR
Importe 2: 149.99 EUR

El mayor precio es: 149.99 EUR
Diferencia: 50.00 EUR

Convirtiendo 99.99 EUR a USD con tasa 1.1...
Resultado: 109.989 USD

Aplicando descuento del 15% a 99.99 EUR...
Descuento: 15.00 EUR
Precio final: 84.99 EUR
```

**Ejemplo 2: Si cambias `precio1 = 250m`, `precio2 = 200m`, `tasaUSD = 0.85m`, `descuento = 20m`:**
```
=== Conversor de Monedas ===

Importe 1: 250.00 EUR
Importe 2: 200.00 EUR

El mayor precio es: 250.00 EUR
Diferencia: 50.00 EUR

Convirtiendo 250.00 EUR a USD con tasa 0.85...
Resultado: 212.5 USD

Aplicando descuento del 20% a 250.00 EUR...
Descuento: 50.00 EUR
Precio final: 200.00 EUR
```
