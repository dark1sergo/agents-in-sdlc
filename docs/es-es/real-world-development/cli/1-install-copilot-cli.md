---
title: "Lección 1 - Instalar GitHub Copilot CLI"
description: "Instala y autentica Copilot CLI en tu Codespace, orienta al usuario y encuentra la incidencia de filtrado creada inicialmente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] es un asistente de programación con agentes que se ejecuta en el terminal y permite explorar bases de código, generar código, ejecutar comandos e interactuar con herramientas externas. El primer paso es instalar la herramienta.

En esta lección:

- instalarás GitHub Copilot CLI mediante npm;
- te autenticarás con tu cuenta de GitHub;
- confiarás en el repositorio del taller y probarás una conversación breve;
- encontrarás la incidencia de filtrado mediante el servidor MCP integrado de GitHub.

## Escenario

Tu equipo empieza a usar agentes de IA para gestionar una lista acumulada de incidencias. Copilot CLI lleva esa capacidad al terminal. Esta lección te prepara para instalarlo, autenticarte y dejarlo listo para el resto del taller.

## Instala Copilot CLI

GitHub Codespaces incluye Node.js, así que utilizarás npm.

1. Vuelve a tu Codespace y abre un terminal.
2. Comprueba que Node.js esté instalado y cumpla el requisito de versión:

   ```bash
   node --version
   ```

   Deberías ver la versión 24 o posterior.

3. Instala Copilot CLI globalmente:

   ```bash
   npm install -g @github/copilot
   ```

4. Comprueba la instalación:

   ```bash
   copilot --version
   ```

## Autentícate con GitHub

En el primer inicio, Copilot CLI te pedirá que te autentiques con tu cuenta de GitHub.

1. Inicia Copilot CLI:

   ```bash
   copilot
   ```

2. Si se solicita, sigue las instrucciones del código de dispositivo para autenticarte y autorizar Copilot CLI.
3. Comprueba que la ruta corresponda a tu repositorio Tailspin Toys y responde que sí al solicitar confianza en la carpeta.

> [!NOTE]
> En un Codespace es posible que ya estés autenticado mediante tu sesión de GitHub. Si Copilot CLI inicia sin solicitar autenticación, puedes continuar.

## Familiarízate con el entorno

Los comandos en el prompt normal del shell se ejecutan directamente en el Codespace. Cuando Copilot CLI está activo, el lenguaje natural se envía al agente y los comandos de barra controlan la conversación.

1. Introduce `/model`, usa las flechas para seleccionar **Auto**, pulsa <kbd>Enter</kbd> y confirma con <kbd>Enter</kbd>.
2. Introduce `/help` para consultar los comandos disponibles y pulsa <kbd>Esc</kbd> para cerrar la ayuda.
3. Pregunta a Copilot:

   ```plaintext
   What are the key files in this project?
   ```

4. Introduce `/mcp list` y confirma que el servidor MCP integrado de GitHub está disponible.
5. Pide a Copilot que encuentre la incidencia de filtrado:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

> [!TIP]
> Una sesión normal de Copilot CLI trabaja en la rama que está actualmente activada en el terminal; no crea automáticamente un worktree.

## Usa el acceso directo del taller

1. Sal de Copilot CLI con `/exit`.
2. Inícialo de nuevo desde la raíz del repositorio:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

> [!CAUTION]
> `--yolo` habilita permisos automáticos completos. Úsalo solo en un entorno aislado como un Codespace o una VM, y nunca lo conviertas en tu configuración predeterminada para el desarrollo diario.

## Resumen y próximos pasos

Has instalado GitHub Copilot CLI, te has autenticado y has encontrado la incidencia de filtrado mediante el servidor MCP integrado de GitHub.

A continuación, [comenzarás tu primer cambio centrado][next-lesson] y usarás Copilot CLI para mostrar una calificación por estrellas en las tarjetas de juegos.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
