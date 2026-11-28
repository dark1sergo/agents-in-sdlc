---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente al agente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye muchos comandos de barra para interactuar con él. Ya has usado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás algunos adicionales.

En esta lección:

- usarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- usarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás opciones para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto de Copilot CLI

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio.
2. Introduce `/context`.
3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena. Usa `/compact` si quieres controlar el momento. Usa `/clear` o `/new` al cambiar a una tarea no relacionada.

## Elige tu modelo

1. Introduce `/model`.
2. Explora los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd>.

## Comparte una sesión

El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share`.
2. Para compartir esta sesión, elige el destino adecuado, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo o publicarlo.

No publiques contenido del repositorio o de la conversación que tu equipo no tenga intención de compartir.

## Opcional: amplía o delega

- `/fleet` divide subtareas independientes entre subagentes y las ejecuta en paralelo.
- `/worktree` crea un worktree de Git aislado para una tarea independiente.
- `/delegate` envía una tarea a Copilot cloud agent, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Comienza con una tarea nueva y acotada antes de probar estos comandos y revisa el resultado con tu flujo de trabajo habitual.

## Resumen y próximos pasos

Has usado comandos de barra para configurar Copilot CLI, compartir sesiones y revisar el contexto de trabajo.

Cierra el recorrido [revisando lo aprendido][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
