---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has realizado un cambio pequeño. Los cambios más amplios requieren un proceso más sólido. En esta lección partirás de una incidencia de GitHub, acordarás una solución y utilizarás los modos de agente para implementar una funcionalidad de filtrado.

En esta lección:

- iniciarás una conversación desde una incidencia;
- usarás el modo **Plan** para acordar el enfoque;
- usarás **Autopilot** para implementar la funcionalidad;
- revisarás el código y las pruebas;
- comprobarás manualmente el resultado en un navegador.

## Escenario

El catálogo de Tailspin Toys está creciendo y sus visitantes necesitan acotar los juegos por categoría y editor. La incidencia describe la funcionalidad, pero debes acordar detalles como la combinación de filtros antes de programar.

## Modos de sesión

El modo controla el grado de autonomía del agente:

- **Interactive**: el agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan que revisas y apruebas.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas y repite la iteración sin esperar indicaciones.

## Planificar la funcionalidad

Abre la incidencia **Allow users to filter games by category and publisher** y empieza una conversación adjunta a ella. Selecciona el modo **Plan** y pide:

```plaintext
Build this feature.
```

Compara el plan con los criterios de aceptación. Comprueba que incluye el filtrado por categoría y editor, controles accesibles, cambios en el acceso a datos y pruebas.

## Aprobar la implementación

Revisa el plan y solicita correcciones antes de aprobarlo. Cambia a **Autopilot** solo después de confirmar que el enfoque está completo y delimitado. Copilot seguirá el plan, generará código y ejecutará las comprobaciones disponibles.

## Revisar y verificar

Revisa el diff, las pruebas unitarias, lint, las pruebas E2E y la comprobación de tipos. Repite las comprobaciones afectadas después de corregir los fallos. Asegúrate de que el servidor probado pertenece a la misma rama y al mismo worktree que estás utilizando.

## Resumen

Has utilizado los modos Plan, Autopilot e Interactive para desarrollar, revisar y verificar una funcionalidad. A continuación añadirás instrucciones personalizadas al repositorio.
