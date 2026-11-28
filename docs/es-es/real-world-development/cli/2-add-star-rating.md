---
title: "Lección 2 - Añade calificaciones por estrellas: una victoria rápida"
description: "Usa Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has instalado Copilot CLI y probado una conversación. Ahora realizarás tu primer cambio en el proyecto: las tarjetas de juegos no muestran la calificación existente en sus datos.

En esta lección:

- iniciarás una conversación centrada de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación y comprobarás el resultado en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace.
2. Inicia Copilot con el siguiente comando:

   ```bash
   copilot --yolo
   ```

3. Inicia una sesión nueva con `/new`.
4. Usa este aviso:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisa el diff

Todas las modificaciones generadas por IA merecen una revisión antes de combinarse.

1. Introduce `/diff` e inspecciona cada archivo cambiado.
2. Confirma que la tarjeta muestra la calificación numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones y pide a Copilot que corrija los errores.

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilístico y no determinista. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces informe que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las calificaciones sobre cinco.
4. Pide a Copilot que detenga el servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y combina tu primera solicitud de incorporación de cambios

1. Pide al agente que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`.
3. Abre la PR, revisa los archivos cambiados y las comprobaciones.
4. Selecciona **Merge pull request** y confirma la combinación.
5. Vuelve a tu Codespace y actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

Has creado tu primer cambio con GitHub Copilot CLI, revisado el diff y combinado tu primera PR.

A continuación, [comenzarás desde la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson].

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
