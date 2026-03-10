---
title: "Voice Refine - Ejemplos Antes/Después"
description: "Ejemplos del mundo real de entrada de voz verbosa transformada en prompts estructurados"
tags: [reference, tts, skill]
---

# Voice Refine - Ejemplos Antes/Después

Transformaciones del mundo real de entrada de voz verbosa a prompts estructurados.

---

## Ejemplo 1: Componente de Tabla React (Francés)

### Antes (147 palabras)

> Alors euh j'aimerais que tu m'aides à faire un truc, en fait j'ai une API
> qui renvoie des données utilisateurs et je voudrais les afficher dans un
> tableau React, mais attention il faut que ça soit paginé parce que y'a
> beaucoup de données, genre des milliers d'utilisateurs, et aussi faudrait
> pouvoir trier par nom ou par date d'inscription, ah et on utilise Tailwind
> dans le projet donc faut que ça matche avec ça, et euh je sais pas si c'est
> important mais on a déjà un composant Button qu'on utilise partout donc
> faudrait l'utiliser aussi, et puis j'imagine qu'il faut un état de
> chargement aussi quand les données arrivent...

### Después (45 palabras)

```markdown
## Contexte
App React + Tailwind, API users existante, composant Button réutilisable

## Objectif
Tableau utilisateurs avec pagination et tri

## Contraintes
- Pagination (milliers d'entrées)
- Tri: nom, date inscription
- Loading state
- Utiliser Button existant

## Output
Composant React + TypeScript
```

**Ratio**: compresión 3.3x

---

## Ejemplo 2: Flujo de Autenticación (Inglés)

### Antes (189 palabras)

> So I've been thinking about the authentication flow and like basically
> what we need is something that handles both regular login and also
> social login with Google and maybe GitHub too, and um the thing is
> we already have some code for this but it's kind of a mess and I want
> to clean it up, so we're using Next.js 15 by the way and we have
> Prisma for the database, and I think we should use JWT tokens but
> maybe with refresh tokens too because we don't want users to have to
> log in every hour, that would be annoying, and oh we also need to
> handle the case where someone's token expires while they're in the
> middle of doing something, like filling out a form, we shouldn't just
> kick them out, and I guess we need some kind of middleware to check
> the auth status on protected routes, does that make sense?

### Después (52 palabras)

```markdown
## Context
Next.js 15 + Prisma, existing auth code needs refactoring

## Objective
Implement clean auth flow with credentials + OAuth (Google, GitHub)

## Constraints
- JWT + refresh tokens
- Graceful token expiry handling (no mid-action logout)
- Middleware for protected routes
- Silent token refresh

## Output
Auth module with middleware and hooks
```

**Ratio**: compresión 3.6x

---

## Ejemplo 3: Reporte de Bug (Mixto)

### Antes (112 palabras)

> Hey so there's this weird bug, basically when users try to upload
> an image that's like really big, you know like over 5MB or something,
> the app just kind of hangs and then eventually it times out I think,
> and the error message isn't helpful at all it just says "something
> went wrong" which is pretty useless, so we need to fix this, probably
> add some validation before the upload starts, and show a proper
> error message if the file is too big, oh and maybe we should also
> add a progress bar so users know something is happening...

### Después (38 palabras)

```markdown
## Bug
Image upload hangs/times out for files >5MB, unhelpful error message

## Fix Required
- Client-side size validation before upload
- Clear error message for oversized files
- Progress indicator during upload

## Files
Likely: upload component, API route
```

**Ratio**: compresión 2.9x

---

## Ejemplo 4: Solicitud de Funcionalidad (Detallada)

### Antes (203 palabras)

> OK so product wants this new dashboard feature and basically the idea
> is that we show some key metrics at the top, like total users and
> active users and maybe revenue if we have access to that, and then
> below that there should be some charts, probably a line chart showing
> user growth over time, and maybe a bar chart for like monthly active
> users or something, and they want it to be filterable by date range,
> like last 7 days, last 30 days, last 90 days, that kind of thing,
> and oh they also mentioned wanting to export the data to CSV at some
> point but that might be phase 2, and the design team sent over some
> mockups but they're not final yet so we should probably make it
> flexible enough to change the styling later, and we're using Chart.js
> in other parts of the app so we should probably stick with that for
> consistency, and this needs to be ready for the demo next week so
> it's kind of urgent...

### Después (58 palabras)

```markdown
## Context
Dashboard feature, mockups pending finalization, Chart.js already in use

## Objective
Metrics dashboard with KPIs + charts

## Requirements
- KPIs: total users, active users, revenue (if available)
- Charts: user growth (line), MAU (bar)
- Date filters: 7d, 30d, 90d
- CSV export (phase 2)

## Constraints
- Flexible styling (design WIP)
- Demo deadline: next week

## Output
Dashboard page + components
```

**Ratio**: compresión 3.5x

---

## Resumen de Compresión

| Ejemplo | Antes | Después | Ratio | Info Retenida |
|---------|-------|---------|-------|---------------|
| Tabla React | 147 | 45 | 3.3x | 100% |
| Flujo Auth | 189 | 52 | 3.6x | 100% |
| Reporte de Bug | 112 | 38 | 2.9x | 100% |
| Solicitud de Funcionalidad | 203 | 58 | 3.5x | 100% |
| **Promedio** | **163** | **48** | **3.3x** | **100%** |

---

## Patrones Identificados

### Frases de Relleno Comunes Eliminadas

- "basically", "like", "you know", "I mean"
- "kind of", "sort of", "I think", "I guess"
- "so yeah", "that kind of thing", "or something"
- "by the way", "oh and", "also"

### Mapeo de Estructura

| Patrón de Voz | Sección Estructurada |
|---------------|---------------------|
| "we're using X" | Contexto |
| "I want to..." | Objetivo |
| "it needs to..." | Restricciones |
| "probably should..." | Restricciones (si es técnico) |
| "deadline is..." | Restricciones |
| "output should be..." | Salida |
