# Directrices de tono

Reglas para el contenido social generado a partir de entradas del CHANGELOG. Principio central: **engagement a través de valor, no de exageración**.

## Lista de verificación SÍ / NO

### SÍ

- Usa números concretos del CHANGELOG (`227 -> 257`, `+522 lines`, `4 new diagrams`)
- Indica lo que el usuario puede hacer ahora (`Test your knowledge`, `New visual guide for...`)
- Haz preguntas genuinas (`Visual learner?`, `How do you review PRs?`)
- Acredita fuentes nombradas (`Based on Pat Cullen's workflow`, `From Addy Osmani's research`)
- Usa verbos de acción precisos (`added`, `integrated`, `documented`, `evaluated`)
- Referencia patrones específicos por nombre (`Permutation Frameworks`, `Split-Role Agents`)

### NO

- Usar palabras exageradas: `game-changer`, `revolutionary`, `incredible`, `amazing`, `must-have`
- Usar FOMO: `You're missing out`, `Don't fall behind`, `Everyone is using this`
- Usar urgencia falsa: `Act now`, `Limited time`, `Before it's too late`
- Usar ganchos de clickbait: `This ONE trick`, `You won't believe`, `Hidden feature`
- Inventar métricas: `10x faster`, `saves hours`, `boosts productivity by 300%`
- Usar más de 3-4 emojis por publicación de LinkedIn, 2 por tweet
- Prometer de más: `The only guide you'll ever need`, `Complete mastery`

## Reglas de idioma

### Francés (FR)

| Formato | Registro | Ejemplo |
|---------|----------|---------|
| LinkedIn | Vouvoiement | `Vous utilisez Claude Code au quotidien ?` |
| Newsletter | Vouvoiement | `Vous trouverez dans cette version...` |
| Twitter/X | Tutoiement | `Tu connais les Permutation Frameworks ?` |
| Slack | Tutoiement | `Nouvelle version dispo, check ca` |

### Inglés (EN)

- Dirección directa (`you`) en todos los formatos
- Ortografía en inglés americano (`optimize`, `analyze`, no `optimise`, `analyse`)
- Sin modismos ni ortografía británica

## Presupuesto de emojis

| Formato | Máx emojis | Ubicación |
|---------|-----------|-----------|
| LinkedIn | 3-4 | Línea gancho (0-1), viñetas (1 cada una, máx 3), CTA (0-1) |
| Twitter | 2 | Gancho (1), punto clave (1) |
| Newsletter | 2-3 | Solo en encabezados de sección |
| Slack | 4-6 | Marcadores de estado, énfasis |

Emojis permitidos: `+`, `->`, símbolos técnicos preferidos sobre los decorativos.
Evitar: fuego, cohete, explosión, 100, mente volada (clichés de marketing).

## Reglas de CTA

| Formato | Estilo de CTA | Destino del enlace |
|---------|---------------|-------------------|
| LinkedIn | Pregunta suave o declaración de valor | URL del sitio landing |
| Twitter | Acción corta o enlace | Repo en GitHub |
| Newsletter | Enlace explícito con contexto | URL del sitio landing |
| Slack | Enlace directo | Repo en GitHub |

Sin patrones de `Click here`, `Check this out`, `Link in bio`.

## Lista de verificación de calidad (pre-salida)

Antes de generar cualquier contenido social, verificar:

1. [ ] Cada número proviene de la entrada real del CHANGELOG
2. [ ] Sin palabras exageradas (buscar contra la lista NO)
3. [ ] Conteo de emojis dentro del presupuesto
4. [ ] El registro FR coincide con el formato (vous/tu)
5. [ ] EN usa ortografía americana
6. [ ] CTA enlaza al destino correcto
7. [ ] Fuentes nombradas acreditadas cuando se usan
8. [ ] Sin métricas ni porcentajes inventados
