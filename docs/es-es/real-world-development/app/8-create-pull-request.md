---
title: "Lección 8 - Crea y combina la solicitud de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la aptitud, el perfil de QA y las pruebas; después, autoriza Agent Merge y confirma que se ha combinado la solicitud."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la aptitud, el perfil de control de calidad (QA) y las pruebas están en una misma rama. Es el momento de revisarlas en conjunto y abrir una solicitud de incorporación de cambios. Tú combinaste la solicitud de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones y de la aptitud y el agente de QA en varias solicitudes. Para simplificar el taller, has mantenido todo el flujo de trabajo de filtrado y calidad en una sesión y una rama, y lo incluirás en esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud.
- inspeccionarás la solicitud completa de la función y las pruebas de verificación.
- autorizarás Agent Merge solo después de revisarla y confirmarás que se ha combinado.

## Escenario

A lo largo del flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo pendiente de la solicitud y mantener bajo el control del desarrollador la autorización para combinarla.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud en la aplicación GitHub Copilot. Cuando lo habilitas, la sesión de la aplicación lee la solicitud y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a basar los cambios cuando es necesario. Después, la combina en cuanto GitHub lo permite. Se ejecuta en segundo plano, sigue funcionando tras reiniciar la aplicación y se desactiva cuando la solicitud se ha combinado.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esta parte, pero su capacidad para editar código y combinar cambios sigue necesitando tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para combinar.

## Usa Agent Merge para administrar la solicitud

Con todo el código creado y revisado, deja que Agent Merge gestione el proceso de la solicitud.

1. Usa el selector de agentes para elegir **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

El proceso de Agent Merge comenzará. Se encargará de:

- crear la solicitud con un título y una descripción.
- mencionar en el cuerpo de la descripción la incidencia relacionada, si iniciaste la sesión desde una incidencia.
- volver a basar los cambios o resolver posibles conflictos con la rama de destino.
- supervisar el proceso de CI para comprobar que se superen todas las comprobaciones.
- supervisar los comentarios de otros desarrolladores o de la revisión de código de Copilot y actualizar los cambios para resolverlos.
- combinar automáticamente la solicitud cuando todo haya terminado correctamente, si lo autorizas.

Deja que Agent Merge combine la solicitud una vez que se superen todas las comprobaciones.

5. Revisa el diff de la solicitud y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** está marcado.
8. Pide explícitamente al agente que combine la solicitud:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el proceso y resuelve los bloqueos que se indiquen. Antes de continuar, confirma que el estado de la solicitud es **Merged**. Tener habilitado el permiso de combinación o un agente en ejecución no confirma que se haya completado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del desarrollo: la generación de código, las pruebas y la validación, y ahora el proceso de solicitud de incorporación de cambios. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud.
- inspeccionaste los cambios completos de la función y las pruebas de verificación.
- autorizaste Agent Merge después de la revisión y confirmaste que se combinaron los cambios.

A continuación, [usarás un lienzo existente y crearás uno de clasificación][next-lesson] para explorar formas más completas de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Administrar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
