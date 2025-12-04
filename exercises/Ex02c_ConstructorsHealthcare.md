# Ex02c_ConstructorsHealthcare

## 🎯 Objetivo

Practicar **sobrecarga de constructores** trabajando con la clase `Patient` del dominio de salud para entender cómo diferentes constructores manejan escenarios de registro de pacientes.

## 📋 Preparación

Crea un proyecto de consola llamado `Ex02c_ConstructorsHealthcare` y agrega paquete: `dotnet add package Healthcare`

## 🎓 Problema

Implementar tres escenarios de creación de `Patient`.

### Pasos a realizar:

1. Define cuatro variables que puedas cambiar:
   ```csharp
   string nombre = "Carlos Ruiz";
   int edad = 35;
   string patientId = "PAT-001";
   string bloodType = "O+";
   ```
2. Crear paciente de emergencia (sin parámetros): `new Patient()`
3. Crear paciente nuevo (con nombre y edad): `new Patient(nombre, edad)`
4. Crear paciente con ID conocido (completo): `new Patient(patientId, nombre, edad)` (nota: algunos constructores pueden variar)
5. Mostrar para cada uno: `PatientId`, `FullName`, `Age`, `RegistrationDate`

**Nota:** Cambiar los valores de `nombre`, `edad`, `patientId` o `bloodType` hará que los datos mostrados varíen.

## Herramientas Disponibles

**Clase:** `Patient` (Healthcare) - Requiere `using Healthcare;`
- **Constructor:** `new Patient()` - Registro vacío de emergencia
- **Constructor:** `new Patient(string fullName, int age)` - Paciente nuevo con datos básicos
- **Constructor:** `new Patient(string patientId, string fullName, int age)` - Paciente con ID conocido
- **Propiedades:** `PatientId`, `FullName`, `Age`, `RegistrationDate` (lectura)

## Salida Esperada

**Ejemplo 1: Con `nombre = "Carlos Ruiz"`, `edad = 35`, `patientId = "PAT-001"`, `bloodType = "O+"`:**
```
=== Sistema de Registro de Pacientes ===

Paciente 1 (constructor sin parámetros):
  ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  Nombre: Sin asignar
  Edad: 0
  Registro: 25/11/2025 10:30:00 (Read-Only)

Paciente 2 (constructor con nombre y edad):
  ID: b2c3d4e5-f6a7-8901-bcde-f12345678901
  Nombre: Carlos Ruiz
  Edad: 35
  Registro: 25/11/2025 10:30:00 (Read-Only)

Paciente 3 (constructor completo):
  ID: c3d4e5f6-a7b8-9012-cdef-123456789012
  Nombre: Carlos Ruiz
  Edad: 35
  ID Historico: PAT-001
  Tipo Sangre: O+
  Registro: 25/11/2025 10:30:00 (Read-Only)
```

**Ejemplo 2: Si cambias `nombre = "Ana López"`, `edad = 28`, `patientId = "HC-2024-002"`, `bloodType = "A+"`:**
```
=== Sistema de Registro de Pacientes ===

Paciente 1 (constructor sin parámetros):
  ID: d4e5f6a7-b8c9-0123-def1-234567890123
  Nombre: Sin asignar
  Edad: 0
  Registro: 25/11/2025 10:30:00 (Read-Only)

Paciente 2 (constructor con nombre y edad):
  ID: e5f6a7b8-c9d0-1234-ef12-345678901234
  Nombre: Ana López
  Edad: 28
  Registro: 25/11/2025 10:30:00 (Read-Only)

Paciente 3 (constructor completo):
  ID: f6a7b8c9-d0e1-2345-f123-456789012345
  Nombre: Ana López
  Edad: 28
  ID Historico: HC-2024-002
  Tipo Sangre: A+
  Registro: 25/11/2025 10:30:00 (Read-Only)
```
