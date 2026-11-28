---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave al trabajar con IA generativa. Las instrucciones permiten indicar a Copilot cómo debe estructurarse una tarea, no solo qué debe crear.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones específicas por ruta;
- actualizarás el archivo de instrucciones para aplicar los estándares de código;
- comprobarás el efecto de las instrucciones en el código generado.

El proyecto puede incluir instrucciones globales en `.github/copilot-instructions.md` y instrucciones específicas en `.github/instructions/*.instructions.md`. Las primeras se envían a Copilot para todas las solicitudes del repositorio; las segundas usan el campo `applyTo` para determinar a qué archivos se aplican.

> [!NOTE]
> Los formatos de instrucciones varían según el entorno. Consulta la documentación de compatibilidad antes de depender de un formato concreto.

## Explora las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md` y revisa la descripción del proyecto y sus normas de programación.
2. Abre `.github/instructions` y explora los archivos destinados a Astro, Drizzle, pruebas y otros tipos de contenido.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.

## Actualiza las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting guidance**.
3. Añade al final la siguiente regla:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## Aplica la orientación actualizada

1. Sal de Copilot CLI con `/exit`.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, reanuda la conversación:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique la orientación nueva:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados.

## Resumen y próximos pasos

Has visto cómo las instrucciones del repositorio llegan al agente y has aplicado un nuevo estándar a la funcionalidad.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson].

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
