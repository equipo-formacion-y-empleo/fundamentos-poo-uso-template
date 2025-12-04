# Ex04c_StaticMethodsHealthcare

## 🎯 Objetivo

Practicar el uso de **métodos estáticos** del dominio de salud para realizar cálculos médicos comunes usando la clase `HealthMetrics`.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex04c_StaticMethodsHealthcare` y agrega paquete: `dotnet add package Healthcare`

## 🎓 Problema

En este ejercicio trabajarás con **métodos estáticos** de la clase `HealthMetrics` del dominio de salud. Estos métodos permiten realizar cálculos médicos comunes sin necesidad de crear objetos.

Debes calcular el Índice de Masa Corporal (IMC), determinar su categoría, y calcular la frecuencia cardíaca máxima y zona aeróbica para una persona.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   double pesoKg = 75;
   double alturaM = 1.75;
   int edad = 30;
   ```
2. Calcular IMC usando: `HealthMetrics.CalculateBMI(pesoKg, alturaM)`
3. Obtener categoría del IMC usando: `HealthMetrics.GetBMICategory(imc)`
4. Calcular frecuencia cardíaca máxima usando: `HealthMetrics.CalculateMaxHeartRate(edad)`
5. Calcular zona aeróbica: 70% y 85% de la FCM
6. Mostrar un resumen completo con todos los valores calculados

**Nota:** Cambiar los valores de `pesoKg`, `alturaM` o `edad` hará que el IMC, categoría y zona aeróbica mostrados varíen.

## Salida Esperada

**Ejemplo 1: Con `pesoKg = 75`, `alturaM = 1.75`, `edad = 30`:**
```
=== Calculadora de Salud ===

Datos del paciente:
- Peso: 75 kg
- Altura: 1.75 m
- Edad: 30 años

Resultados:
- IMC: 24.49 (Peso Normal)
- Frecuencia cardíaca máxima: 190 bpm
- Zona aeróbica (70-85%): 133-162 bpm
```

**Ejemplo 2: Si cambias `pesoKg = 90`, `alturaM = 1.70`, `edad = 45`:**
```
=== Calculadora de Salud ===

Datos del paciente:
- Peso: 90 kg
- Altura: 1.70 m
- Edad: 45 años

Resultados:
- IMC: 31.14 (Obesidad)
- Frecuencia cardíaca máxima: 175 bpm
- Zona aeróbica (70-85%): 123-149 bpm
```
