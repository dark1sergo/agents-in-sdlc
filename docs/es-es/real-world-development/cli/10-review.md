---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado GitHub Copilot CLI en un flujo de trabajo continuo de Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado;
- añadiste calificaciones por estrellas, revisaste el resultado en un navegador reenviado y combinaste tu primera PR;
- planificaste el filtrado en modo Plan, lo implementaste en modo Autopilot y lo revisaste en modo Interactivo;
- guiaste al agente con instrucciones personalizadas y personalizaste la habilidad `quality-checks`;
- configuraste Playwright MCP y exploraste el filtrado en un navegador real;
- creaste un agente personalizado de QA para evaluar requisitos, cobertura y evidencias;
- revisaste el cambio completo y utilizaste Agent Merge;
- exploraste comandos de barra para el contexto, los modelos, el uso compartido y la delegación a la nube.

## Lo que has creado

El taller tiene dos hitos de PR, cada uno en una rama independiente a partir de `main`:

1. **Calificaciones por estrellas:** muestra el valor existente de `starRating` y un estado explícito sin valorar en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y la habilidad, crea un perfil de QA e incluye las pruebas asociadas.

## Diferentes tipos de verificación

Has comprobado el código mediante pruebas automatizadas, inspección del navegador y exploración del navegador por Copilot a través de MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos. QA reunió los resultados y revisó los requisitos y la cobertura antes de la PR.

Revisa el código y las evidencias antes de autorizar la combinación y vuelve a validar lo afectado después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot condicionan su trabajo. Actualiza las instrucciones, personaliza habilidades, crea perfiles especializados y configura servidores MCP según las necesidades de tu equipo.

Adapta el modo y el modelo a la tarea: usa **Plan** para pensar el enfoque, **Interactive** para mantener el control y **Autopilot** para tareas acotadas.

## Más por explorar

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para conversar sobre un problema y obtener otra perspectiva.
- `/fleet` para orquestar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea separada.
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Próximos pasos

La mejor manera de mejorar con una herramienta es seguir utilizándola en código de producción, proyectos personales o ideas que tengas pendientes. Comparte lo aprendido con tu equipo y aprende de sus experiencias.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de GitHub Copilot en la nube][cloud].

## Recursos

- [About GitHub Copilot CLI][about-cli]
- [Copilot CLI command reference][cli-reference]
- [Customize Copilot CLI][customize-cli]
- [Manage pull requests with Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
