---
title: "Lección 8 - Crear y combinar la solicitud de funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de habilidades, el perfil de control de calidad y las pruebas; después crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección reunirás los cambios de la funcionalidad y su proceso de calidad antes de abrir una solicitud de incorporación de cambios.

## Revisar el conjunto de cambios

Antes de crear la solicitud:

1. Revisa el diff completo del filtrado.
2. Comprueba que las instrucciones personalizadas se aplican correctamente.
3. Revisa las pruebas nuevas y modificadas.
4. Confirma los resultados de lint, las pruebas unitarias, las pruebas E2E y la comprobación de tipos.
5. Conserva el informe de control de calidad y las observaciones del navegador.

No ignores los fallos ni los informes incompletos. Corrige primero los defectos reales y vuelve a ejecutar las comprobaciones afectadas.

## Crear la solicitud

Pide a Copilot CLI que cree la solicitud de incorporación de cambios y que describa claramente el cambio, las pruebas y los riesgos. Comprueba el título, el cuerpo y las referencias a la incidencia antes de enviarla.

## Revisar y combinar

Usa Agent Merge solo después de revisar el diff y comprobar que han superado las comprobaciones requeridas. Confirma que la solicitud se combina únicamente después de pasar esas comprobaciones.
