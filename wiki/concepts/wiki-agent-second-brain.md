---
type: concept
tags: [obsidian, llm, knowledge-management, second-brain, meta]
sources: [resources-presentation.md]
created: 2026-05-26
updated: 2026-05-26
---

# Wiki Agent / Second Brain

Système de gestion de connaissances persistant combinant un vault Obsidian et un agent LLM (Claude). L'agent maintient une base de connaissances interliée à travers des sessions multiples ; l'humain dirige et curate.

---

## Architecture

```
raw/          ← sources immuables (clippings, docs)
wiki/
  sources/    ← une page de synthèse par source
  entities/   ← personnes, entreprises, produits, lieux
  concepts/   ← idées, frameworks, patterns
  synthesis/  ← analyses transversales
index.md      ← catalogue de contenu (maintenu par l'agent)
log.md        ← journal append-only des sessions
```

---

## Interface utilisateur (4 commandes)

| Commande | Déclencheur | Action |
|----------|-------------|--------|
| `/ingest` | "ingest [source]" | Lit une source, discute, crée/met à jour les pages wiki |
| `/query`  | Question posée | Lit l'index, synthétise, dépose si pertinent |
| `/save`   | "save" | Archive la dernière réponse en page synthesis |
| `/lint`   | "lint" | Détecte contradictions, orphelins, lacunes |

---

## Outils complémentaires

- **Obsidian Clipper** — capture web vers raw/ : https://obsidian.md/clipper
- **GitHub** — versioning du vault : https://github.com/taognt/obsidian-test-agoranov.git

---

## Cas d'usage démontré

Présenté chez [[agoranov]] comme illustration d'un second brain opérationnel pour une startup (contexte : [[adelia]]).
