---
title: "Divulgación de Asistencia de IA (Plantilla CONTRIBUTING.md)"
description: "Sección de plantilla CONTRIBUTING.md para divulgar el uso de herramientas de IA en pull requests"
tags: [template, config, ai-ecosystem]
---

# Divulgación de Asistencia de IA (Plantilla CONTRIBUTING.md)

> Copia esta sección en el CONTRIBUTING.md de tu proyecto

---

## Divulgación de Asistencia de IA

Si usas alguna herramienta de IA para ayudar con tu contribución, por favor divúlgalo
en la descripción de tu pull request.

### Qué Divulgar

| Uso de IA | Ejemplo de Divulgación |
|-----------|----------------------|
| **Código generado por IA** | "Este PR fue escrito principalmente por Claude Code" |
| **Investigación asistida por IA** | "Consulté ChatGPT para entender el codebase" |
| **Enfoque sugerido por IA** | "Copilot sugirió la estructura del algoritmo" |
| **Documentación redactada por IA** | "La documentación fue redactada con asistencia de Claude" |

### Qué No Necesita Divulgación

- Autocompletado trivial (palabras clave individuales, frases cortas)
- Ayudantes de sintaxis del IDE (formato, auto-imports)
- Corrección gramatical/ortográfica
- Herramientas de formato de código (prettier, black)

### Por Qué lo Pedimos

El código generado por IA a menudo requiere una revisión más cuidadosa:

- Puede usar patrones poco familiares para el codebase
- Podría introducir bugs sutiles que un humano no cometería
- Podría no seguir convenciones específicas del proyecto
- A veces "se ve correcto" pero tiene problemas lógicos

La divulgación ayuda a los mantenedores a:
- Asignar tiempo de revisión apropiadamente
- Saber dónde mirar con más cuidado
- Dar mejor retroalimentación sobre el uso de IA

Esto es una **cortesía hacia los revisores**, no un juicio sobre el uso de IA.

### Formato Sugerido de Divulgación

En la descripción de tu PR:

```markdown
## AI Assistance

This PR was developed with assistance from [Tool Name].
Specifically:
- [What AI helped with]
- [What you did manually]

All code has been reviewed and understood by the author.
```

---

## Atribución

Basado en políticas de:
- [Ghostty](https://github.com/ghostty-org/ghostty/blob/main/CONTRIBUTING.md)
- [LLVM](https://llvm.org/docs/DeveloperPolicy.html)
- [Fedora](https://docs.fedoraproject.org/en-US/project/ai-policy/)

Para más contexto, consulta la [Guía de Trazabilidad de IA](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ai-traceability.md).
