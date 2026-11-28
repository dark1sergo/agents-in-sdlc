---
title: "Lección 8 - Crea y combina la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas están guardados en una rama. Ahora los revisarás juntos y abrirás una solicitud de incorporación de cambios.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionarás el cambio completo y las evidencias de verificación;
- crearás la PR del filtrado;
- habilitarás Agent Merge solo después de la revisión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para incorporar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot intenta resolver las comprobaciones fallidas de integración continua, responde a comentarios de revisión y reubica cambios cuando es necesario.

## Usa Agent Merge para gestionar la PR

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una nueva PR con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua. Cuando todo finalice correctamente, realizará la combinación.

> [!IMPORTANT]
> Agent Merge no omite aprobaciones obligatorias, protección de ramas, colas de combinación, configuración del repositorio ni permisos ausentes. Si queda bloqueado, lee el motivo indicado y realiza manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has creado la PR del filtrado, inspeccionado las evidencias y confirmado la combinación mediante Agent Merge.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
