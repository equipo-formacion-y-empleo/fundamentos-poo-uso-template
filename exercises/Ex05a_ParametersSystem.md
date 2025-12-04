# Ex05a_ParametersSystem

## 🎯 Objetivo

Practicar el uso de **parámetros especiales** (`out` y `params`) trabajando con métodos del framework .NET.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex05a_ParametersSystem`

## 🎓 Problema

En este ejercicio practicarás dos tipos especiales de parámetros en C#: `out` y `params`.

El parámetro `out` permite que un método devuelva múltiples valores. Lo usarás con `int.TryParse()` para intentar convertir un texto a número y obtener tanto el resultado (si tuvo éxito) como el valor convertido.

El parámetro `params` permite pasar una cantidad variable de argumentos a un método. Lo usarás con `String.Format()` para formatear mensajes con múltiples valores.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string input = "42";
   string nombre = "Juan";
   string edad = "25";
   ```
2. Intentar parsear `input` a número usando: `int.TryParse(input, out int numero)` - esto devuelve `true/false` y coloca el valor en `numero`
3. Mostrar si el parseo fue exitoso o falló, y el valor obtenido (si exitoso)
4. Formatear un mensaje usando: `String.Format("Hola {0}, tienes {1} años", nombre, edad)` (es un ejemplo de `params`)
5. Demostrar el uso de `params` con un método que acepte múltiples argumentos

**Nota:** Cambiar los valores de `input`, `nombre` o `edad` hará que el resultado del parseo, el mensaje y los valores mostrados varíen.

## Salida Esperada

**Ejemplo 1: Con `input = "42"`, `nombre = "Juan"`, `edad = "25"` (parseo exitoso):**
```
=== Sistema de Validación y Formato ===

Intentando parsear: "42"
Resultado: ✓ Parseo exitoso
Valor parseado: 42

Formateando mensaje con params:
Hola Juan, tienes 25 años

Procesando múltiples valores:
Valor 1: Hola
Valor 2: Juan
Valor 3: tienes
Valor 4: 25
Valor 5: años
```

**Ejemplo 2: Si cambias `input = "abc"`, `nombre = "María"`, `edad = "30"` (parseo fallido):**
```
=== Sistema de Validación y Formato ===

Intentando parsear: "abc"
Resultado: ✗ Parseo fallido
Valor parseado: N/A

Formateando mensaje con params:
Hola María, tienes 30 años

Procesando múltiples valores:
Valor 1: Hola
Valor 2: María
Valor 3: tienes
Valor 4: 30
Valor 5: años
```
