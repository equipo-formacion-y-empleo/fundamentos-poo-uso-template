# Ex02a_ConstructorsSystem

## 🎯 Objetivo

Practicar el uso de **constructores parametrizados** y **sobrecarga de constructores** trabajando con las clases `DateTime` y `TimeSpan` del framework .NET.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex02a_ConstructorsSystem`

## 🎓 Problema

Construir una cita y calcular información temporal asociada.

### Pasos a realizar:

1. Define cinco variables que puedas cambiar:
   ```csharp
   int year = 2024;
   int month = 12;
   int day = 25;
   int hour = 14;
   int durationHours = 2;
   ```
2. Crear un `DateTime` que represente la cita usando el constructor: `new DateTime(year, month, day, hour, 0, 0)`
3. Crear un `TimeSpan` con la duración en horas: `new TimeSpan(durationHours, 0, 0)`
4. Calcular la hora de finalización sumando: `appointmentTime + duration`
5. Calcular los días entre la fecha actual y la cita: `(appointmentTime - DateTime.Now).Days`
6. Mostrar todos los resultados formateados

**Nota:** Cambiar los valores de `year`, `month`, `day`, `hour` o `durationHours` hará que la salida varíe.

## Herramientas Disponibles

**Clase:** `DateTime` (System)
- **Constructor:** `new DateTime(year, month, day)` - Fecha específica
- **Constructor:** `new DateTime(year, month, day, hour, minute, second)` - Fecha y hora
- **Operador:** `DateTime + TimeSpan` - Suma duraciones
- **Operador:** `DateTime - DateTime` - Diferencia entre fechas (devuelve `TimeSpan`)

**Clase:** `TimeSpan` (System)
- **Constructor:** `new TimeSpan(hours, minutes, seconds)` - Duración
- **Propiedad:** `.Days` - Obtener días de un TimeSpan

## Salida Esperada

**Ejemplo 1: Con `year = 2024`, `month = 12`, `day = 25`, `hour = 14`, `durationHours = 2`:**
```
=== Sistema de Citas Médicas ===
Fecha actual: 25/11/2025
Cita programada: 25/12/2024 14:00
Duración: 2 horas
Hora de finalización: 16:00
Días hasta la cita: -336
```

**Ejemplo 2: Si cambias `year = 2025`, `month = 12`, `day = 1`, `hour = 9`, `durationHours = 3`:**
```
=== Sistema de Citas Médicas ===
Fecha actual: 25/11/2025
Cita programada: 01/12/2025 09:00
Duración: 3 horas
Hora de finalización: 12:00
Días hasta la cita: 6
```
