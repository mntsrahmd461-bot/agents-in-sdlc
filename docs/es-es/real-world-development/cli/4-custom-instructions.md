---
title: "Lección 4 - Guía a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las instrucciones personalizadas ayudan a Copilot a seguir los estándares de tu proyecto. En esta lección comprobarás las instrucciones existentes, añadirás una regla de documentación y pedirás al agente que aplique esa regla al código creado anteriormente.

## Explorar las instrucciones

1. Abre el directorio de instrucciones personalizadas del repositorio.
2. Revisa las reglas que ya existen y su ámbito de aplicación.
3. Añade una instrucción clara y verificable para el estilo de documentación.

No dupliques información que ya esté documentada. Mantén cada instrucción centrada en un resultado concreto y selecciona los archivos o carpetas a los que debe aplicarse.

## Añadir un estándar

Crea o actualiza el archivo de instrucciones para exigir comentarios útiles en el código nuevo, nombres descriptivos y documentación breve de las decisiones que no puedan deducirse del propio código. Evita exigir texto innecesario en el código.

Pide a Copilot que revise el filtrado y aplique el estándar solo donde aporte claridad:

```plaintext
Review the filtering implementation against the repository instructions. Apply the documentation standard where needed, and keep comments concise.
```

Revisa el diff y confirma que los comentarios explican comportamiento, restricciones o decisiones que no resultan evidentes.

## Verificar

Ejecuta las pruebas y las comprobaciones de lint relevantes. Revisa los cambios antes de autorizar una fusión.
