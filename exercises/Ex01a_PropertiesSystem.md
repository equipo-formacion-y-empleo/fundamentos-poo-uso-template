# Ex01a_PropertiesSystem

## 🎯 Objetivo

Practicar el uso de **propiedades e indexadores** trabajando con la clase `StringBuilder` del framework .NET.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex01a_PropertiesSystem`

## 🎓 Problema

Trabajarás con la clase `StringBuilder`, pero con una restricción importante: **solo puedes usar propiedades y el indexador**, sin emplear métodos como `Append()` o `ToString()`.

Debes inicializar un `StringBuilder` vacío y manipularlo directamente a través de sus propiedades para escribir el texto "API-DEMO".

### Pasos a realizar:

1. Define dos variables con valores que puedas cambiar:
   - `int capacity = 100;` (puedes cambiar este valor)
   - `int length = 10;` (puedes cambiar este valor)

2. Crear un `StringBuilder` vacío usando el constructor sin parámetros
3. Mostrar el estado inicial: cuántos caracteres tiene (`Length`) y cuánto espacio tiene reservado (`Capacity`)
4. Establecer la capacidad (`Capacity`) al valor de la variable `capacity`
5. Establecer la longitud (`Length`) al valor de la variable `length` (esto reserva espacio rellenando con caracteres nulos `\0`)
6. Escribir el texto "API-DEMO" carácter por carácter usando el indexador `[i]`
7. Mostrar el estado final (`Length` y `Capacity`) y el contenido

**Nota:** Los valores `capacity` y `length` están definidos como variables. Cambia sus valores en el código para ver cómo la salida varía.

### ⚠️ Restricción importante:
No puedes usar métodos de `StringBuilder` como `Append()`, `ToString()`, `Insert()`, etc. Solo trabaja con las propiedades `Capacity`, `Length` y el indexador `[i]`.

## Herramientas Disponibles

**Clase:** `StringBuilder` (System.Text)
- **Propiedad `Capacity`:** Espacio total reservado (lectura/escritura)
- **Propiedad `Length`:** Tamaño actual del contenido (lectura/escritura - al aumentarla rellena con `\0`)
- **Indexador `[i]`:** Acceso directo a caracteres por posición (lectura/escritura)
- **Constructor sin parámetros:** Crea buffer vacío

**Restricción:** NO usar métodos como `Append()`, `ToString()`, `Insert()`, etc.

## Salida Esperada

**Ejemplo 1: Con `capacity = 100` y `length = 10`:**

```
=== Exploración de StringBuilder ===
Inicial -> Length: 0 | Capacity: 16
Tras ajustes -> Length: 10 | Capacity: 100
Contenido (parcial): API-DEMO  
```

**Ejemplo 2: Si cambias `length = 8` (y mantienes `capacity = 100`):**
```
=== Exploración de StringBuilder ===
Inicial -> Length: 0 | Capacity: 16
Tras ajustes -> Length: 8 | Capacity: 100
Contenido (parcial): API-DEM
```


