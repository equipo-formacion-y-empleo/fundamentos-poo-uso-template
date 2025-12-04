# Ex04a_StaticMethodsSystem

## 🎯 Objetivo

Practicar el uso de **métodos estáticos** (utility functions) trabajando con las clases `Math` y `DateTime` del framework .NET.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex04a_StaticMethodsSystem`

## 🎓 Problema

En este ejercicio trabajarás con **métodos estáticos** de las clases `Math` y `DateTime` del framework .NET. Los métodos estáticos son funciones de utilidad que no requieren crear instancias de la clase.

Debes realizar varios cálculos matemáticos y consultas de calendario usando estos métodos estáticos.

### Pasos a realizar:

1. Define cuatro variables que puedas cambiar:
   ```csharp
   double baseValue = 2;
   double exponente = 8;
   double numero = 144;
   int year = 2024;
   ```
2. Calcular potencia usando: `Math.Pow(baseValue, exponente)`
3. Calcular raíz cuadrada usando: `Math.Sqrt(numero)`
4. Redondear Pi usando: `Math.Round(Math.PI, 2)` a 2 decimales
5. Obtener días de febrero usando: `DateTime.DaysInMonth(year, 2)`
6. Verificar si es año bisiesto usando: `DateTime.IsLeapYear(year)`
7. Mostrar todos los resultados de forma clara

**Nota:** Cambiar los valores de `baseValue`, `exponente`, `numero` o `year` hará que los cálculos mostrados varíen.

## Salida Esperada

**Ejemplo 1: Con `baseValue = 2`, `exponente = 8`, `numero = 144`, `year = 2024`:**
```
=== Calculadora Científica ===

Operaciones con Math:
2^8 = 256
√144 = 12
3.14159 redondeado a 2 decimales = 3.14

Operaciones con DateTime:
Días en febrero de 2024: 29
¿Es año bisiesto?: True
```

**Ejemplo 2: Si cambias `baseValue = 3`, `exponente = 4`, `numero = 81`, `year = 2025`:**
```
=== Calculadora Científica ===

Operaciones con Math:
3^4 = 81
√81 = 9
3.14159 redondeado a 2 decimales = 3.14

Operaciones con DateTime:
Días en febrero de 2025: 28
¿Es año bisiesto?: False
```
