---
title: "Lección 5 - Personaliza y usa una habilidad quality-checks"
description: "Explora la habilidad quality-checks existente, personaliza el formato del informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo. Ya hemos validado manualmente el código y usado archivos de instrucciones para garantizar que siga nuestras normas. ¿Qué pasa con las pruebas, el lint y el resto de la integración continua (CI)?

Para este tipo de tareas, las **habilidades de agente** son la opción adecuada. Una habilidad ayuda a Copilot a entender cómo ejecutar estas operaciones.

En esta lección:

- explorarás la habilidad `quality-checks` existente;
- personalizarás el formato de sus resultados;
- volverás a cargar y ejecutar la habilidad.

## Escenario

Tailspin Toys usa la habilidad `quality-checks` para las pruebas unitarias, el lint y las comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente reúnen instrucciones reutilizables, scripts ejecutables y recursos de apoyo que el agente carga según sea necesario. Su núcleo es una carpeta con un archivo `SKILL.md`.

El archivo Markdown contiene frontmatter con `name` y `description`, una descripción general y instrucciones sobre cuándo debe invocarse. La carpeta también puede incluir subcarpetas con scripts y recursos.

> [!NOTE]
> No se requieren carpetas o archivos adicionales para una habilidad. La habilidad `quality-checks` de Tailspin Toys contiene solo `SKILL.md` porque utiliza los comandos existentes del proyecto.

Las habilidades pueden residir en `.github/skills` del proyecto para compartirlas con el equipo o en la carpeta de habilidades del usuario `~/.copilot/skills`.

## Explora la habilidad

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md` en el editor.
2. Lee `name` y `description`. La descripción ayuda a Copilot a decidir cuándo usarla.
3. Lee las instrucciones y observa cómo guían las pruebas y el lint.
4. Comprueba que la habilidad aún no contiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de cambiarla

1. Vuelve a la conversación de filtrado en modo Interactive.
2. Usa el siguiente aviso:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe final.

## Personaliza el informe

Actualizaremos la habilidad para que indique qué se ejecutó, si tuvo éxito y qué informaron las herramientas.

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Añade al final esta sección:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

## Ejecuta la habilidad actualizada

1. Introduce:

   ```plaintext
   /skills reload
   ```

2. Usa exactamente el mismo aviso anterior:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Compara el nuevo informe con el anterior.

## Resumen y próximos pasos

Has personalizado y usado una habilidad de agente reutilizable:

- exploraste la habilidad `quality-checks`;
- personalizaste el formato de sus resultados;
- recargaste y ejecutaste la habilidad.

A continuación, permitirás que Copilot interactúe directamente con el sitio mediante [el servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación: `drawio`][drawio-example]
- [Pruebas de navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
