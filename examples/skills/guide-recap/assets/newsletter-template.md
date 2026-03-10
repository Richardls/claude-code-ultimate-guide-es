# Plantilla de Newsletter

Objetivo: ~500 palabras. Secciones estructuradas con profundidad.

## Plantilla FR

```markdown
# {title_fr}

{intro_paragraph_fr}

## Ce qui a change

{highlights_section_fr}

## En detail

{detail_section_fr}

## A retenir

{takeaway_fr}

---

[Guide complet]({landing_url}) | [GitHub]({github_url})
```

## Plantilla EN

```markdown
# {title_en}

{intro_paragraph_en}

## What changed

{highlights_section_en}

## In detail

{detail_section_en}

## Key takeaway

{takeaway_en}

---

[Full guide]({landing_url}) | [GitHub]({github_url})
```

## Reglas de campos

### title (máx 80 caracteres)

Enmarcado por versión o semana, descriptivo.

```
FR: "Guide v3.20.5 : Reference visuelle enrichie"
EN: "Guide v3.20.5: Enhanced Visual Reference"

FR: "Semaine du 27 janvier : 4 releases, 9 patterns avances"
EN: "Week of January 27: 4 releases, 9 advanced patterns"
```

### intro_paragraph (2-3 oraciones, máx 150 palabras)

Qué pasó y por qué importa. Sin exageraciones.

```
FR: "La version 3.20.5 du Claude Code Ultimate Guide ajoute 4 nouveaux
diagrammes ASCII a la reference visuelle. Le guide contient maintenant
20 diagrammes couvrant TDD, securite et workflows d'apprentissage."

EN: "Version 3.20.5 of the Claude Code Ultimate Guide adds 4 new ASCII
diagrams to the visual reference. The guide now contains 20 diagrams
covering TDD, security, and learning workflows."
```

### highlights_section (lista con viñetas, 3-5 elementos)

Entradas con mayor puntuación, transformadas. Cada viñeta: 1-2 oraciones máximo.

```
FR:
- **Cycle TDD Red-Green-Refactor** : Diagramme du flux iteratif test-code-refactor
- **Protocole UVAL** : Visualisation du framework Comprendre-Verifier-Appliquer-Apprendre
- **Defense securite 3 couches** : Prevention, detection, reponse avec guide d'adoption
- **Timeline d'exposition de secrets** : Actions d'urgence par fenetre temporelle (15min/1h/24h)

EN:
- **TDD Red-Green-Refactor Cycle**: Diagram of the iterative test-code-refactor flow
- **UVAL Protocol Flow**: Visualization of the Understand-Verify-Apply-Learn framework
- **Security 3-Layer Defense**: Prevention, detection, response with adoption guide
- **Secret Exposure Timeline**: Emergency actions by time window (15min/1h/24h)
```

### detail_section (1-2 párrafos, máx 200 palabras)

Expandir sobre el destacado más interesante. Proporcionar contexto, explicar qué gana el usuario.
Acreditar fuentes si corresponde.

### takeaway (1-2 oraciones)

Una sola conclusión accionable o resumen.

```
FR: "Si vous apprenez mieux en visuel, les 20 diagrammes du guide couvrent
maintenant les workflows les plus frequents, de TDD a la gestion d'incidents."

EN: "If you're a visual learner, the guide's 20 diagrams now cover the most
common workflows, from TDD to incident management."
```

## Restricciones

- Total: 400-600 palabras
- Presupuesto de emojis: 2-3 (solo en encabezados de sección)
- Sin palabras exageradas
- FR: vouvoiement
- EN: American English
- Ambos enlaces (landing + GitHub) en el pie
- Acreditar todas las fuentes nombradas
