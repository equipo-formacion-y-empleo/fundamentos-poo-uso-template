# 🛠️ Guía Rápida: Crear Proyectos C#

Recordatorio de cómo crear proyectos de consola en C# para completar los ejercicios.

---

## 📋 Requisitos

- **.NET 8 SDK o superior** instalado ([descargar](https://dotnet.microsoft.com/download))
- **Editor/IDE:** Visual Studio Code + Extensión C# **O** Visual Studio **O** cualquier editor de texto

---

## 🖥️ Terminal / Consola (dotnet CLI)

**Funciona con cualquier editor (VS Code, Visual Studio, Notepad++, etc.)**

### Crear Proyecto

```powershell
# Crear proyecto de consola
dotnet new console -n Ex01a_PropertiesSystem

# Navegar al proyecto
cd Ex01a_PropertiesSystem
```

### Ejecutar Proyecto

```powershell
# Ejecutar directamente
dotnet run

# Compilar primero (opcional)
dotnet build
dotnet run
```

### Agregar Paquetes NuGet

```powershell
# Agregar paquete
dotnet add package Domain --version 1.0.0
dotnet add package Healthcare --version 1.0.0
dotnet add package Logistics --version 1.0.0
```

**O editar .csproj manualmente:**

```xml
<ItemGroup>
  <PackageReference Include="Domain" Version="1.0.0" />
</ItemGroup>
```

**Nota:** Puedes usar esta opción con cualquier editor de texto y luego ejecutar desde terminal.

---

## 🚀 Visual Studio Code

### Opción A: Comando .NET de la Extensión C#

1. Abre VS Code en la carpeta de trabajo
2. **Paleta de comandos** (`Ctrl + Shift + P`)
3. Escribe: `.NET: New Project`
4. Selecciona: `Console App`
5. Nombre: `Ex01a_PropertiesSystem`
6. Selecciona la carpeta destino

**Ejecutar:**
- `F5` → Con depurador
- `Ctrl + F5` → Sin depurador
- Terminal integrado: `dotnet run`

### Opción A2: Crear Proyecto desde Solution Explorer

1. Abre VS Code en la carpeta de trabajo
2. En el **EXPLORER** lateral, localiza **SOLUTION EXPLORER** (parte de la extensión C#)
3. Haz clic derecho en la solución o carpeta
4. Selecciona: **Create New Project**
5. Elige: `Console App`
6. Nombre: `Ex01a_PropertiesSystem`
7. El proyecto se crea automáticamente

**Ejecutar:**
- `F5` → Con depurador
- `Ctrl + F5` → Sin depurador
- O haz clic derecho en el proyecto → **Run Project**

### Opción B: Gestión de Paquetes con Extensión C#

**Agregar paquetes NuGet visualmente (Método 1 - Paleta de comandos):**

1. Abre el archivo `.csproj` en VS Code
2. **Paleta de comandos** (`Ctrl + Shift + P`)
3. Escribe: `NuGet: Add Package` o `NuGet: Open NuGet Gallery`
4. Busca el paquete (ej: `Domain`)
5. Selecciona la versión y confirma

Guarda y ejecuta `dotnet restore` en el terminal.

**Método 2 - Solution Explorer (Recomendado):**

1. Abre la carpeta de trabajo en VS Code
2. En el **EXPLORER** lateral, localiza **SOLUTION EXPLORER** (parte de la extensión C#)
3. Haz clic derecho en tu proyecto
4. Selecciona: **Add Package**
5. Busca: `Domain`, `Healthcare` o `Logistics`
6. Selecciona la versión `1.0.0` e instala

**Nota:** La extensión C# de VS Code muestra paquetes instalados en el explorador lateral

---

## 🎨 Visual Studio

### Crear Proyecto

1. **File** → **New** → **Project**
2. Buscar: `Console App`
3. Seleccionar: **Console App (.NET)**
4. **Next**
5. Nombre: `Ex01a_PropertiesSystem`
6. Ubicación: Seleccionar carpeta
7. **Next**
8. Framework: `.NET 8` o superior
9. **Create**

**Ejecutar:**
- `F5` → Con depurador
- `Ctrl + F5` → Sin depurador
- Botón verde ▶️

---

## 🤝 Trabajar con Soluciones (Múltiples Proyectos)

### Terminal / Consola (Cualquier Editor)

```powershell
# Crear carpeta y solución
mkdir MisEjercicios
cd MisEjercicios
dotnet new sln -n Ejercicios

# Crear proyectos
dotnet new console -n Ex01_Propiedades
dotnet new console -n Ex02_Constructores

# Agregar proyectos a la solución
dotnet sln add Ex01_Propiedades/Ex01_Propiedades.csproj
dotnet sln add Ex02_Constructores/Ex02_Constructores.csproj

# Ejecutar proyecto específico
cd Ex01_Propiedades
dotnet run
```

**Funciona con cualquier editor:** Abre la carpeta en tu editor preferido y usa el terminal para ejecutar comandos.

### Visual Studio

**Crear solución:**
1. Al crear el primer proyecto, marca: `Create solution directory`

**Agregar más proyectos:**
1. **File** → **Add** → **New Project**
2. Selecciona plantilla y configura
3. El proyecto se agrega automáticamente a la solución

**Ejecutar proyecto específico:**
1. **Solution Explorer** → Click derecho en el proyecto
2. **Set as Startup Project**
3. `F5`

---

## 📦 Usar Paquetes NuGet Locales

Los proyectos Domain, Healthcare y Logistics están disponibles como **paquetes NuGet locales** en la carpeta `packages/`.

### Agregar Paquetes a tu Proyecto

**Método 1: Terminal (funciona con cualquier editor)**

```powershell
# Agregar paquete Domain
dotnet add package Domain --version 1.0.0

# Agregar paquete Healthcare
dotnet add package Healthcare --version 1.0.0

# Agregar paquete Logistics
dotnet add package Logistics --version 1.0.0
```

El archivo `nuget.config` en el repositorio configura automáticamente la fuente local.

**Método 2: VS Code con Extensión C#**

1. Abre el `.csproj` en VS Code
2. **Paleta de comandos** (`Ctrl + Shift + P`) → `NuGet: Add Package`
3. Busca: `Domain`, `Healthcare`, o `Logistics`
4. Selecciona la versión `1.0.0`
5. Confirma la instalación

**Método 3: Visual Studio**

1. **Solution Explorer** → Click derecho en el proyecto
2. **Manage NuGet Packages...**
3. Busca: `Domain`, `Healthcare`, o `Logistics`
4. Click **Install**

### Verificar Paquetes Instalados

Los paquetes aparecerán en tu `.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Domain" Version="1.0.0" />
  <PackageReference Include="Healthcare" Version="1.0.0" />
</ItemGroup>
```

---

## 💻 Comandos Útiles (dotnet CLI)

| Comando | Descripción |
|---------|-------------|
| `dotnet new console -n Nombre` | Crear proyecto de consola |
| `dotnet new sln -n Nombre` | Crear solución |
| `dotnet sln add Proyecto.csproj` | Agregar proyecto a solución |
| `dotnet add package NombrePaquete` | Agregar paquete NuGet |
| `dotnet run` | Ejecutar proyecto |
| `dotnet build` | Compilar |

---

## 🎓 Flujo de Trabajo para Ejercicios

1. **Leer** la descripción del ejercicio en `exercises/ExXXx_Nombre.md`
2. **Crear** el proyecto usando cualquiera de los métodos anteriores
3. **Agregar paquetes NuGet** si el ejercicio usa Domain/Healthcare/Logistics
4. **Escribir** tu código en `Program.cs`
5. **Ejecutar** con `F5` o `dotnet run`
6. **Verificar** resultados contra los ejemplos del ejercicio

---

## 📦 Estructura Sugerida

```
MisEjercicios/
├── Ejercicios.sln
├── Ex01a_PropertiesSystem/
│   ├── Program.cs
│   └── Ex01a_PropertiesSystem.csproj
├── Ex01b_PropertiesDomain/
│   ├── Program.cs
│   └── Ex01b_PropertiesDomain.csproj
└── ...
```

**Nota:** Los paquetes Domain, Healthcare y Logistics contienen las clases necesarias para los ejercicios.

---

## 🔧 Para Instructores: Crear Paquetes NuGet

Si necesitas recrear los paquetes locales:

```powershell
# Empaquetar Domain
cd Domain
dotnet pack -c Release -o ../packages

# Empaquetar Healthcare
cd ../Healthcare
dotnet pack -c Release -o ../packages

# Empaquetar Logistics
cd ../Logistics
dotnet pack -c Release -o ../packages
```

Los paquetes se guardarán en la carpeta `packages/` del repositorio.

---

## ✅ Checklist

- [ ] .NET 8 SDK instalado (`dotnet --version`)
- [ ] VS Code con extensión C# **O** Visual Studio
- [ ] Fuente NuGet local configurada (`dotnet nuget list source`)
- [ ] Paquetes disponibles en `C:\LocalNuGet`
- [ ] Puedo crear un proyecto: `dotnet new console -n Prueba`
- [ ] Puedo agregar paquete: `dotnet add package Domain`
- [ ] Puedo ejecutar: `dotnet run`
