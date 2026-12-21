---
title: "Ejercicio 6 - Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisar el trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir el filtrado en el cliente y el servidor, el servidor Playwright MCP para probar manualmente esa funcionalidad en un navegador y un agente personalizado para implementar mejoras de accesibilidad: controles de alto contraste y modo claro. También has guiado la sesión en curso para ampliar el trabajo. Ahora toca publicar esos cambios locales y revisarlos como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al incorporar la IA generativa. Sigue siendo necesario revisar el trabajo que produce Copilot. En este ejercicio enviarás los cambios de accesibilidad desde tu Codespace, abrirás una pull request y revisarás las diferencias antes de involucrar al resto del equipo.

## Publicar las funciones de accesibilidad

Los controles de alto contraste y modo claro que has implementado con el agente personalizado de accesibilidad en el [Ejercicio 4][exercise-4] y el [Ejercicio 5][exercise-5] están confirmados en tu Codespace. Enviarás los cambios en una rama y abrirás una pull request para que el resto del equipo pueda revisarlos.

1. Vuelve a tu Codespace.
2. Abre la vista **Source Control** en VS Code.
3. Comprueba que los cambios de accesibilidad están confirmados. Si todavía tienes cambios sin confirmar del Ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code te ofrecerá abrir la nueva rama en github.com. Acepta la propuesta o ve manualmente al repositorio y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro, por ejemplo, `Add high-contrast and light-mode toggles`, y una descripción breve que resuma qué has hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona la pestaña **Files changed** para revisar todos los cambios. Presta especial atención a:
   - los componentes de interfaz para cambiar de modo;
   - el uso del almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o de estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación por teclado, etc.);
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre los cambios de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele, por ejemplo, que revise si hay otros problemas de WCAG o que sugiera mejoras para la navegación con teclado. Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: seguir explorando en local

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se desarrolla con la práctica. Puedes probar estas ideas en otras sesiones desde VS Code:

- añadir un formulario de interés de patrocinadores en la página de detalles del juego;
- implementar la paginación en la página de lista de juegos;
- añadir validación de entradas y gestión de errores a los helpers de acceso a datos de `src/lib/`;
- ampliar el alcance del agente de accesibilidad; por ejemplo, auditar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el itinerario de VS Code. En este taller:

- **Has usado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor Playwright MCP y has dejado que Copilot controle un navegador para comprobar el filtrado antes de abrir una pull request.
- **Has usado el modo de agente para coordinar cambios en varias capas.** En una sesión has añadido una funcionalidad de filtrado que afecta al cliente, al servidor y a las pruebas.
- **Has usado un agente personalizado.** Has seleccionado en el selector de agentes el agente centrado en la accesibilidad y has observado cómo implementaba el modo de alto contraste en el repositorio.
- **Has gestionado y guiado una sesión de agente.** Has revisado los cambios propuestos en línea, aceptado los que querías y ampliado la sesión con una petición de seguimiento para añadir el modo claro.
- **Has completado el flujo con una pull request.** Has publicado el trabajo local y lo has revisado de principio a fin como lo haría tu equipo.

## Repaso y siguientes pasos

Has terminado el itinerario obligatorio de VS Code. Puedes detenerte aquí; has completado el taller.

Si quieres conocer otras capacidades de los agentes de Copilot, los demás itinerarios incluyen situaciones relacionadas en otras interfaces:

- 💻 **[Itinerario de CLI](../../cli/)**: realiza dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y traspasos que tienen en cuenta el contexto.
- ☁️ **[Itinerario del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones desde la página de agentes e iterar de forma asíncrona sobre las pull requests.

También puedes seguir desarrollando lo que has empezado aquí. [awesome-copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: Incorporar Foundry][exercise-7] usa VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
