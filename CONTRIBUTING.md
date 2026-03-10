# Contribuir a Claude Code Ultimate Guide

**¡Bienvenido!** Ya sea que estés corrigiendo un error tipográfico o agregando una nueva sección, cada contribución ayuda a desarrolladores de todo el mundo a dominar Claude Code.

## Enlaces Rápidos

- [Reportar un problema](../../issues/new)
- [Iniciar una discusión](../../discussions)
- [Código de conducta](./CODE_OF_CONDUCT.md)

---

## Formas de Contribuir

| Tipo | Ejemplos | Esfuerzo |
|------|----------|----------|
| **Reportar** | Bugs, información desactualizada, enlaces rotos | 2 min |
| **Mejorar** | Corregir errores tipográficos, clarificar explicaciones | 5-15 min |
| **Agregar ejemplos** | Nuevos templates, workflows, hooks | 15-60 min |
| **Traducir** | Ayudar a alcanzar hablantes no angloparlantes | Variable |
| **Compartir** | Tus flujos de trabajo, casos de éxito | 5 min |

**¿No sabes por dónde empezar?** Revisa los [issues etiquetados como `good first issue`](../../issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

---

## Reportar Problemas

¿Encontraste algo incorrecto o tienes una sugerencia?

1. **Busca issues existentes** — Puede que alguien ya lo haya reportado
2. **Abre un nuevo issue** con:
   - Descripción clara
   - Ubicación (archivo, sección, línea)
   - Tu plataforma (macOS/Linux/Windows)
   - Para Windows: versión de PowerShell

---

## Proceso de Pull Request

### 1. Fork & Clone

```bash
git clone https://github.com/YOUR_USERNAME/claude-code-ultimate-guide.git
cd claude-code-ultimate-guide
```

### 2. Crea una rama

```bash
git checkout -b fix/typo-in-section-3
# o
git checkout -b feature/add-debugging-guide
```

### 3. Realiza los cambios

Sigue las [Pautas de contenido](#pautas-de-contenido) a continuación.

### 4. Prueba tus cambios

- Previsualiza el renderizado del markdown
- Prueba los fragmentos de código en tu plataforma
- Verifica que todos los enlaces funcionen

### 5. Envía el PR

Incluye:
- Descripción clara de los cambios
- Por qué el cambio es necesario
- Qué probaste

---

## Pautas de Contenido

### Estilo de Escritura

- **Conciso**: Viñetas > párrafos largos
- **Práctico**: Incluye ejemplos para cada concepto
- **Multiplataforma**: Soporta macOS/Linux Y Windows
- **Preciso**: Prueba todo el código antes de enviar

### Estructura de la Documentación

```markdown
## Título de Sección

Introducción breve (1-2 oraciones).

### Subsección

| Columna 1 | Columna 2 |
|----------|----------|
| Datos    | Datos    |

**Ejemplo:**
```bash
ejemplo de código aquí
```
```

### Código Específico por Plataforma

Siempre proporciona ambos cuando los comandos difieran:

```bash
# macOS/Linux
~/.claude/settings.json

# Windows
%USERPROFILE%\.claude\settings.json
```

---

## Lista de Verificación de Calidad

Antes de enviar:

- [ ] El markdown se renderiza correctamente (previsualiza en GitHub)
- [ ] Todos los enlaces funcionan
- [ ] Los fragmentos de código fueron probados en tu plataforma
- [ ] Se proporcionaron equivalentes para Windows (si aplica)
- [ ] Revisión ortográfica realizada
- [ ] Sigue el estilo existente

---

## Contribuciones de Windows (¡Especialmente Bienvenidas!)

El mantenedor trabaja en macOS. Si eres usuario de Windows:

- Prueba los scripts de PowerShell con PS 5.1+
- Verifica el manejo de rutas
- Reporta problemas específicos de Windows
- Agrega alternativas en archivos batch cuando sea posible

**¡Tus contribuciones son especialmente valiosas!**

---

## Lo Que No Aceptamos

- Lenguaje de marketing o contenido promocional
- Afirmaciones no verificadas o especulativas
- Cambios estructurales grandes sin discusión previa
- Cambios que rompan ejemplos existentes

---

## Reconocimiento

Los contribuidores son reconocidos a través de:

- **Historial de Git** — Tus commits quedan atribuidos permanentemente
- **Contribuidores de GitHub** — Visibles en la página del repositorio

Las contribuciones significativas pueden ser destacadas en las notas de release.

---

## ¿Preguntas?

- **Preguntas generales**: [GitHub Discussions](../../discussions)
- **Reportes de bugs**: [Issues](../../issues)
- **Contacto directo**: [LinkedIn](https://www.linkedin.com/in/florian-bruniaux-43408b83/)

---

**¡Gracias por ayudar a mejorar esta guía!**
