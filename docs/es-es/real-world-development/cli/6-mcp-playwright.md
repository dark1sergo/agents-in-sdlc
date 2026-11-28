---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código no es suficiente: también hay que trabajar con datos, servicios externos y herramientas adicionales. Los servidores MCP permiten a Copilot acceder a capacidades externas.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI;
- añadirás el servidor MCP de Playwright si aún no está disponible;
- pedirás al agente que controle un navegador y explore la funcionalidad.

## Qué es Model Context Protocol

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Un servidor MCP actúa como puente entre el agente y esas herramientas.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de usarlos, revisa el código fuente, verifica el editor y considera las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si Playwright MCP aún no está disponible, agrégalo con `/mcp add`.

1. Para el nombre, introduce `playwright`.
2. Selecciona el tipo de servidor **STDIO**.
3. En **Command**, introduce:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. Guarda con <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).

## Pide a Copilot que explore la funcionalidad

Usa el siguiente aviso:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Observa cómo Copilot usa el navegador para confirmar la funcionalidad y lee el informe sin asumir que todas las comprobaciones son correctas.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, lo detendrá y te proporcionará un informe.

## Resumen y próximos pasos

Has utilizado el servidor MCP de Playwright para explorar la funcionalidad en un navegador real desde Copilot CLI.

A continuación, [crearás un agente personalizado de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
