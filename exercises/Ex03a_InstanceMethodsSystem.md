# Ex03a_InstanceMethodsSystem

## 🎯 Objetivo

Practicar el uso de **métodos de instancia** que modifican el estado de una colección, trabajando con la clase `List<string>` del framework .NET.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex03a_InstanceMethodsSystem`

## 🎓 Problema

En este ejercicio trabajarás con la clase `List<string>` del framework .NET para gestionar una lista de tareas. El objetivo es practicar el uso de **métodos de instancia** que modifican el estado de una colección.

Debes crear una lista de tareas, agregar elementos, insertar una tarea prioritaria al inicio y eliminar una tarea específica.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string tarea1 = "Revisar emails";
   string tarea2 = "Reunión con cliente";
   string tarea3 = "Preparar informe";
   ```
2. Crear una lista vacía: `new List<string>()`
3. Agregar tareas iniciales usando `Add()` con cada variable
4. Insertar tarea prioritaria al inicio usando `Insert(0, "Llamada urgente")`
5. Eliminar la segunda tarea original usando `Remove(tarea2)`
6. Mostrar resultados: después de cada operación, muestra el contenido y al final el total usando `Count`

**Nota:** Cambiar los valores de `tarea1`, `tarea2` o `tarea3` hará que la lista mostrada varíe.

## Herramientas Disponibles

**Clase:** `List<string>` (System.Collections.Generic)
- **Constructor:** `new List<string>()` - Crea lista vacía
- **Método:** `Add(string)` - Agrega elemento al final
- **Método:** `Insert(int index, string)` - Inserta en posición específica
- **Método:** `Remove(string)` - Elimina primera coincidencia del elemento
- **Propiedad:** `Count` - Número de elementos

**Salida esperada:** Mostrar lista inicial, tras inserción urgente, tras cancelación, y total final.

## Salida Esperada

**Ejemplo 1: Con `tarea1 = "Revisar emails"`, `tarea2 = "Reunión con cliente"`, `tarea3 = "Preparar informe"`:**
```
=== Gestor de Tareas ===
Agregando tareas...
Lista actual: Revisar emails, Reunión con cliente, Preparar informe

Insertando tarea prioritaria al inicio...
Lista actual: Llamada urgente, Revisar emails, Reunión con cliente, Preparar informe

Eliminando tarea: Reunión con cliente
Lista actual: Llamada urgente, Revisar emails, Preparar informe

Total de tareas: 3
```

**Ejemplo 2: Si cambias `tarea1 = "Comprar material"`, `tarea2 = "Entregar proyecto"`, `tarea3 = "Hacer backup"`:**
```
=== Gestor de Tareas ===
Agregando tareas...
Lista actual: Comprar material, Entregar proyecto, Hacer backup

Insertando tarea prioritaria al inicio...
Lista actual: Llamada urgente, Comprar material, Entregar proyecto, Hacer backup

Eliminando tarea: Entregar proyecto
Lista actual: Llamada urgente, Comprar material, Hacer backup

Total de tareas: 3
```
