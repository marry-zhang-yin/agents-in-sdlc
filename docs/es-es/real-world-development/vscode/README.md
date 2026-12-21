---
slug: es-es/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat) integra GitHub Copilot en el editor de código que ya usas. En Visual Studio Code y GitHub Codespaces, controlarás Copilot Chat en modo de agente, conectarás herramientas externas mediante MCP y usarás agentes personalizados sin salir del IDE, desde donde Copilot puede acceder a tus archivos, al terminal y a los problemas.

Empezarás por añadir instrucciones personalizadas y comprobar que Copilot las sigue. Después, usarás el modo de agente para crear una funcionalidad de filtrado que afecta a la interfaz, la capa de datos y las pruebas. A continuación, conectarás el servidor Playwright MCP y permitirás que Copilot controle un navegador para probar la funcionalidad antes de abrir una pull request. Por último, revisarás y usarás un agente personalizado para trabajar en la accesibilidad y supervisarás, guiarás e iterarás sobre los cambios de Copilot sin salir del editor.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea el repositorio y el Codespace |
| [1. Instrucciones personalizadas][ex1] | Contexto | Añade y comprueba las instrucciones personalizadas en VS Code |
| [2. Modo de agente][ex2] | Generación de código | Crea una funcionalidad de filtrado con el modo de agente |
| [3. MCP con Playwright][ex3] | Herramientas externas | Prueba la funcionalidad en un navegador con el servidor Playwright MCP |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisa y usa agentes personalizados |
| [5. Gestionar agentes][ex5] | Supervisión | Supervisa y guía las sesiones de los agentes |
| [6. Iterar][ex6] | Revisión | Revisa localmente el trabajo de Copilot y elige los siguientes pasos |
| [Opcional: integrar Foundry][foundry-toolkit] | Agentes de IA | Prepara un modelo, implementa un agente y conéctalo al sitio en tres módulos con VS Code y Foundry Toolkit |

## Requisitos previos

Antes de participar en este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Acceso a GitHub Codespaces

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes con una cuenta verificada pueden conseguir GitHub Copilot gratis mediante [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y las funciones de Copilot CLI que se usan en este taller, por lo que podrás completar todos sus ejercicios.

[callout-student-plan-education]: https://github.com/education/students

## Empezar

**[Empieza por el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
