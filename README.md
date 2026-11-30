# EPS Salvando Vidas

Aplicación de escritorio en C# (Windows Forms) para registrar y gestionar pacientes de una EPS usando pilas, colas y listas, con cálculo automático de copagos y exportación de reportes a Excel.

![C#](https://img.shields.io/badge/C%23-12-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-Desktop-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![EPPlus](https://img.shields.io/badge/EPPlus-8.1.0-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![SOLID](https://img.shields.io/badge/Principios-SOLID-444444?style=for-the-badge)

## Descripción

Proyecto académico (Fase 3) que modela el registro de usuarios de una EPS. Cada paciente se guarda en una de tres estructuras de datos que el usuario elige al registrarlo: pila (Stack), cola (Queue) o lista (List). Según el estrato y el tipo de atención se calcula el copago, y cada estructura tiene su propio reporte.

## Funcionalidades principales

- Ingreso protegido por una pantalla de acceso con contraseña.
- Registro de pacientes con tipo y número de identificación (CC, CE, NUIP, PAS), nombre, edad, estrato (1 a 6) y tipo de atención (medicina general o examen de laboratorio).
- Elección de la estructura de almacenamiento: pila, cola o lista, cada una en su propia pestaña con su tabla.
- Cálculo automático del copago según estrato y tipo de atención.
- Validación de campos: solo dígitos en identificación y edad, solo letras en el nombre, y campos obligatorios antes de registrar.
- Eliminación con confirmación: último de la pila, primero de la cola y último de la lista.
- Reportes por estructura: total de copagos en la pila, cantidad de registros en la cola y edad promedio en la lista.
- Exportación de los tres reportes a un único archivo `.xlsx` con una hoja por estructura.

### Reglas de copago

| Estrato | Medicina general | Examen de laboratorio |
|---|---|---|
| 1 y 2 | $0 | $0 |
| 3 | $10.000 | $0 |
| 4 | $15.000 | $5.000 |
| 5 | $20.000 | $10.000 |
| 6 | $30.000 | $20.000 |

## Capturas

<img width="1259" height="471" alt="Pantalla de acceso de EPS Salvando Vidas" src="https://github.com/user-attachments/assets/70a338b0-a092-4394-afd7-38ce742a63be" />
<img width="1340" height="904" alt="Pantalla principal de registro y reportes" src="https://github.com/user-attachments/assets/28eaa842-e61b-49e7-9973-15646558bcc1" />

## Tecnologías

- C# con .NET 8 (`net8.0-windows`) y Windows Forms.
- EPPlus 8.1.0 para generar archivos de Excel.
- Colecciones genéricas de .NET: `Stack<T>`, `Queue<T>` y `List<T>`.
- Patrones y principios: SOLID (interfaz `ICopagoCalculator` con dos implementaciones), fábrica de mensajes y separación en servicios, gestores y generadores.

## Estructura del proyecto

```text
EPS_Salvando_Vidas/
├── Form1.cs                      pantalla de acceso
├── Form2.cs                      pantalla principal (registro, tablas y reportes)
├── EstructuraDatosUsuario.cs     modelo del paciente
├── Services/
│   ├── ICopagoCalculator.cs      contrato del cálculo de copago
│   ├── GeneralMedicineCopagoCalculator.cs
│   ├── LaboratoryCopagoCalculator.cs
│   ├── UserDataService.cs        validaciones de campos
│   └── AuthService.cs            autenticación de acceso
├── Managers/
│   ├── UserDataManager.cs        pila, cola y lista de usuarios
│   └── DataGridViewManager.cs    actualiza las tablas de la interfaz
├── Generators/ReportGenerator.cs reportes y exportación a Excel
├── Factories/AboutMessageFactory.cs
└── Fase3JavierGarcia.csproj
```

## Cómo ejecutarlo

Requisitos: Windows, .NET SDK 8.0 y Visual Studio 2022 o Rider (opcional).

```bash
git clone https://github.com/AlexanderGarciaJAV/EPS_Salvando_Vidas.git
cd EPS_Salvando_Vidas
dotnet restore
dotnet run --project Fase3JavierGarcia.csproj
```

EPPlus se restaura automáticamente con NuGet. Tenga en cuenta que EPPlus 8 exige configurar una licencia para uso comercial; en este proyecto se usa con fines académicos.

## Lo que aprendí

- Comparar el comportamiento de pila (LIFO), cola (FIFO) y lista con un caso de uso concreto.
- Aplicar el principio abierto/cerrado con `ICopagoCalculator`: agregar un nuevo tipo de atención solo requiere una nueva clase.
- Separar la lógica (servicios, gestores, generadores) de los formularios de Windows Forms.
- Validar entradas en tiempo real y confirmar acciones destructivas.
- Generar reportes de Excel con varias hojas a partir de colecciones.

## Autor

**Javier Alexander García Mariño**, desarrollador full-stack.

- Portafolio: https://alexandergarciajav.github.io/CVJavierGarcia/
- LinkedIn: https://www.linkedin.com/in/javieralexandergarcia
- GitHub: https://github.com/AlexanderGarciaJAV
- Correo: javiergarcia200418@gmail.com
