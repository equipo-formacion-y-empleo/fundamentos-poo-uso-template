# Ex02b_ConstructorsDomain

## 🎯 Objetivo

Practicar **sobrecarga de constructores** trabajando con la clase `Customer` del dominio comercial para entender cómo diferentes constructores inicializan objetos de distintas formas.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex02b_ConstructorsDomain` y agrega paquete: `dotnet add package Domain`

## 🎓 Problema

Implementar tres formas de crear un `Customer` mediante sobrecarga de constructores.

### Pasos a realizar:

1. Define tres variables que puedas cambiar:
   ```csharp
   string nombre = "Juan Pérez";
   string email = "juan@example.com";
   string taxId = "12345678A";
   ```
2. Crear cliente usando constructor solo con nombre: `new Customer(nombre)`
3. Crear cliente usando constructor con nombre y email: `new Customer(nombre, email)`
4. Crear cliente usando constructor con todos los parámetros: `new Customer(nombre, email, taxId)`
5. Mostrar para cada instancia: `Id`, `Name`, `Email`, `TaxId`

**Nota:** Cambiar los valores de `nombre`, `email` o `taxId` hará que los datos mostrados en los clientes 2 y 3 varíen.

## Herramientas Disponibles

**Clase:** `Customer` (Domain)
- **Constructor:** `new Customer(string nombre)` - Solo nombre (email y taxId automáticos)
- **Constructor:** `new Customer(string nombre, string email)` - Nombre y email (taxId automático)
- **Constructor:** `new Customer(string nombre, string email, string taxId)` - Datos completos
- **Propiedades:** `Id`, `Name`, `Email`, `TaxId` (solo lectura para mostrar)

## Salida Esperada

**Ejemplo 1: Con `nombre = "Juan Pérez"`, `email = "juan@example.com"`, `taxId = "12345678A"`:**
```
=== Sistema de Registro de Clientes ===

Cliente 1 (constructor solo con nombre):
  ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  Nombre: Juan Pérez
  Email: N/A
  TaxId: N/A

Cliente 2 (constructor con nombre y email):
  ID: b2c3d4e5-f6a7-8901-bcde-f12345678901
  Nombre: Juan Pérez
  Email: juan@example.com
  TaxId: N/A

Cliente 3 (constructor completo):
  ID: c3d4e5f6-a7b8-9012-cdef-123456789012
  Nombre: Juan Pérez
  Email: juan@example.com
  TaxId: 12345678A
```

**Ejemplo 2: Si cambias `nombre = "María García"`, `email = "maria@example.com"`, `taxId = "87654321B"`:**
```
=== Sistema de Registro de Clientes ===

Cliente 1 (constructor solo con nombre):
  ID: d4e5f6a7-b8c9-0123-def1-234567890123
  Nombre: María García
  Email: N/A
  TaxId: N/A

Cliente 2 (constructor con nombre y email):
  ID: e5f6a7b8-c9d0-1234-ef12-345678901234
  Nombre: María García
  Email: maria@example.com
  TaxId: N/A

Cliente 3 (constructor completo):
  ID: f6a7b8c9-d0e1-2345-f123-456789012345
  Nombre: María García
  Email: maria@example.com
  TaxId: 87654321B
```
