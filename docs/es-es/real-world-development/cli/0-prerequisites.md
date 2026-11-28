---
title: "Lección 0 - Requisitos previos"
description: "Crea tu copia de Tailspin Toys y prepara un GitHub Codespace para el taller de Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Antes de empezar las lecciones de Copilot CLI, necesitas prepararlo todo. Crearás tu propia copia del repositorio Tailspin Toys y abrirás un [Codespace][codespaces] cuyo terminal integrado utilizarás para instalar y ejecutar Copilot CLI en la siguiente lección.

En esta lección:

- crearás tu propia copia del proyecto Tailspin Toys a partir de la plantilla;
- crearás un Codespace y confirmarás que el proyecto está listo.

## Configura el repositorio del taller

Trabajarás sobre tu propia copia del proyecto Tailspin Toys. Créala ahora a partir del [repositorio de plantilla][tailspin-template]. El nuevo repositorio contiene todos los archivos necesarios.

1. Abre una nueva ventana del navegador y ve a la [plantilla Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y después **Create a new repository**.
3. Si completas el taller como parte de un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.
4. Anota la ruta del repositorio creado (`organization-or-user-name/repository-name`), porque la utilizarás más adelante.

> [!NOTE]
> Al crear el repositorio a partir de la plantilla, se crea automáticamente una lista de incidencias de GitHub. Trabajarás con ellas durante todo el taller; no tienes que crear una tú.

Utiliza una copia nueva de la plantilla. Incluye instrucciones del repositorio, código de aplicación, pruebas, una habilidad `quality-checks` y la lista de incidencias que utilizarás.

## Crea un Codespace

Usarás un Codespace para completar el taller.

[GitHub Codespaces][codespaces] es un entorno de desarrollo en la nube que permite escribir, ejecutar y depurar código directamente desde el navegador.

1. Ve al repositorio recién creado.
2. Selecciona **Code**.
3. Selecciona la pestaña **Codespaces** y después **Create codespace on main**.
4. Espera a que termine la configuración.
5. Si se solicita confirmar confianza en los archivos, selecciona **Trust Folder & Continue**.
6. Abre un terminal en la raíz del repositorio e inicia la aplicación:

   ```bash
   npm run dev
   ```

7. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser** y confirma que el sitio Tailspin Toys se carga.
8. Vuelve al terminal y detén el servidor con <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Resumen y próximos pasos

En esta lección has creado tu copia de Tailspin Toys y confirmado que el proyecto está listo.

A continuación, [instalarás GitHub Copilot CLI][next-lesson] en tu Codespace y te autenticarás con tu cuenta de GitHub.

## Recursos

- [Información general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces