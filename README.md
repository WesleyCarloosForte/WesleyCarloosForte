<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:DD0031&height=200&section=header&text=Wesley&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Full%20stack%20.NET%20%2B%20Angular%20%7C%20Paraguay&descAlignY=57&descSize=20" alt="Wesley, desarrollador full stack .NET + Angular en Paraguay" width="100%" />
</p>

## 👋 Desarrollador full stack .NET + Angular

**Convierto procesos de negocio en sistemas web:** facturar, vender, liquidar comisiones y controlar inventario.

- 🧾 **Facturación electrónica** para Paraguay (SIFEN)
- 🍽️ **Punto de venta** multi-tenant y en tiempo real
- 📊 **Comisiones, metas y reportes** sobre PostgreSQL y Oracle
- 🤖 **Desarrollo asistido por IA**, con roles y reglas por proyecto

## 🛠️ Tecnologías

<p>
  <img src="https://skillicons.dev/icons?i=dotnet,cs,angular,react,ts,tailwind,postgres,docker,nginx,git,github&perline=11" alt=".NET, C#, Angular, React, TypeScript, Tailwind CSS, PostgreSQL, Docker, Nginx, Git y GitHub" />
</p>

![Oracle](https://img.shields.io/badge/Oracle-C74634?style=for-the-badge)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)

## 🤖 IA que uso

![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT_%2F_Codex-412991?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-1A73E8?style=for-the-badge&logo=google&logoColor=white)

## 🤝 Proyectos en equipo

| Proyecto | Qué hace | Tecnología |
|---|---|---|
| [**POS para gastronomía**](https://tembiu.owlscode.com) 🔗 | Punto de venta multi-tenant con cocina en tiempo real, varias cajas y stock | .NET 10 · SignalR · Angular · PostgreSQL · Traefik |
| **Gestión de comisiones y metas** | Cálculo, distribución y aprobación de comisiones de venta, con sincronización de datos | .NET 10 · Angular · Oracle · PostgreSQL |
| **Comisiones para guías de turismo** | Visitas, pasajeros, compras, metas y reportes en PDF y Excel | .NET · React · PostgreSQL · Oracle |
| **Cartelería digital para TVs** | Reproductor para pantallas en Android TV y Windows, gestionado desde un panel central | .NET 10 · .NET MAUI · SignalR · Android |

### 📺 Cartelería digital para TVs

Aplicación que convierte televisores y PC en pantallas de publicidad e información, administradas en forma remota.

- **Gestión central:** cada pantalla recibe en tiempo real su contenido y respeta la programación por horarios.
- **Funcionamiento continuo:** guarda los archivos en el equipo, administra el espacio en disco y se reinicia sola ante fallas.
- **Modo kiosco:** arranca al encender el equipo y se maneja con el control remoto.
- **Monitoreo:** cada equipo informa su estado al panel.

## 🚀 Proyectos propios

| Proyecto | Qué hace | Tecnología |
|---|---|---|
| **Folio** 🚧 | Gestión documental para empresas y municipalidades: archivos, expedientes, permisos y auditoría | .NET 10 · Angular 22 · PostgreSQL 18 · S3 |
| **Facturación electrónica** | Documentos electrónicos para SIFEN, con firma digital XML y QR | .NET 10 · Angular · PostgreSQL · OpenIddict |
| **Inventario patrimonial municipal** | Bienes con QR, asignaciones, mantenimiento, bajas e informes en PDF y Excel | .NET 10 · Angular · PostgreSQL |
| **Portal de transparencia** | Portal web de información pública | .NET 10 · Angular · PostgreSQL |
| **Lectura de chapas** | API que localiza y lee matrículas a partir de una foto | .NET 10 · ONNX Runtime · YOLOv9 |

### 🗂️ Folio: gestión documental

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/folio-logo-dark.svg" />
  <img src="assets/folio-logo.svg" alt="Logo de Folio" width="200" />
</picture>

Sistema web privado para cargar, encontrar y compartir documentos, y seguir expedientes de principio a fin. En desarrollo.

- **Expedientes con tareas:** plantillas reutilizables, responsables, y evidencia o aprobación cuando la tarea lo exige.
- **Permisos por acción:** cada función se autoriza por separado en la API, y se puede consultar quién tiene acceso a cada documento y por qué.
- **Trabajo entre dependencias:** un área pide un documento o un acceso a otra sin exponer el resto del expediente.
- **Documentos bajo control:** versiones, papelera, categorías, etiquetas, búsqueda global y registro de actividad.
- **Compartir con límite:** enlaces públicos de solo lectura que vencen y se pueden revocar.
- **Uso ágil:** cargas en segundo plano con progreso real, vista previa de PDF e imágenes, y diseño adaptado a móvil.
- **Aislamiento por cliente:** cada uno tiene su propio despliegue y su propia base de datos, con pruebas automáticas que verifican que no se crucen.
- **Base técnica:** CQRS con mediador propio, control de concurrencia e idempotencia en la API, y almacenamiento compatible con S3.

<sub>La mayoría del código de estos proyectos es privado.</sub>

## 📂 Código público

- [**Plantilla empresarial .NET + Angular + PostgreSQL**](https://github.com/WesleyCarloosForte/nterprise-dotnet-angular-template): Clean Architecture, control de licencias y flujo de trabajo con agentes de IA.
  
## ⚙️ Cómo trabajo

- **Arquitectura:** Clean Architecture, DDD y CQRS.
- **Calidad:** pruebas unitarias y de integración con xUnit, y de extremo a extremo con Playwright.
- **Entrega:** contenedores con Docker Compose y versionado semántico.
