---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI puede adaptarse al flujo existente de una organización y ayudarte a crear la solución adecuada.

En esta lección:

- iniciarás una conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en modo Plan;
- implementarás la funcionalidad en modo Autopilot;
- revisarás el código;
- validarás la funcionalidad en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys crece y las personas visitantes necesitan limitar los juegos por categoría y editor. La incidencia describe la funcionalidad, pero decisiones como combinar categorías requieren acuerdo antes de programar.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis juntos.
- **Plan**: el agente crea primero un plan y no puede editar archivos.
- **Autopilot**: el agente trabaja de forma autónoma y completa la tarea.

## Comienza desde la incidencia

1. Vuelve a tu Codespace y confirma que la PR de calificaciones por estrellas está combinada.
2. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

4. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues** y pulsa <kbd>A</kbd> para mostrar todas las incidencias.
5. Selecciona la incidencia **Allow users to filter games by category and publisher** y pulsa <kbd>C</kbd> para añadirla al aviso.

## Planifica la funcionalidad de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para pasar a modo Plan.
2. Introduce el siguiente aviso:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa las decisiones propuestas por Copilot y pide que revise las partes que no coincidan con tus requisitos.

## Autoriza Autopilot

Cuando el plan esté escrito y revisado, selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión instalada.

> [!NOTE]
> La aprobación puede iniciar inmediatamente la implementación, así que revisa primero el plan.

## Revisa y verifica la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en modo Interactive.
2. Introduce `/diff` e inspecciona la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones realizadas durante la planificación.
4. Revisa las comprobaciones del proyecto y pide a Copilot que resuelva cualquier fallo.

## Explora la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces informe que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría y editor, así como las combinaciones acordadas.
4. Confirma que el restablecimiento y el estado sin resultados coinciden con la incidencia.

## Resumen y próximos pasos

Has usado diferentes modos de conversación para crear y revisar una funcionalidad. A continuación, profundizarás en cómo se genera el código con [instrucciones personalizadas][next-lesson].

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
