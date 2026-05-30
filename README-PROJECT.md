═══════════════════════════════════════════════════════════════════════════════
# Wiki PowerPoint - Projet MkDocs
═══════════════════════════════════════════════════════════════════════════════

Guide complet et professionnel pour maîtriser Microsoft PowerPoint.

---

## 📁 Structure du Projet

```
wiki_powerpoint/
├── src/                      ← Source Markdown (à éditer)
│   ├── INDEX.md             ← Page d'accueil
│   ├── README.md            ← Informations générales
│   ├── getting-started.md   ← Démarrage rapide
│   ├── architecture.md      ← Concepts techniques
│   ├── diagrams.md          ← Diagrammes Mermaid
│   └── modules/             ← Modules détaillés
│       ├── creation.md      ← Créer & Structure
│       ├── design.md        ← Design & Mise en page
│       ├── objets.md        ← Objets & Contenu
│       ├── animations.md    ← Animations & Transitions
│       └── collaboration.md ← Collaboration & Partage
│
├── site/                    ← Site généré (HTML statique)
│   ├── index.html          ← Page d'accueil compilée
│   ├── assets/             ← CSS, fonts, images
│   ├── search/             ← Index de recherche
│   └── ...                 ← Toutes les pages HTML
│
├── mkdocs.yml              ← Configuration MkDocs
├── .gitignore              ← Fichiers ignorés par Git
├── README.md               ← Ce fichier
└── [autres fichiers]

```

---

## 🚀 Démarrage Rapide

### Prérequis
- Python 3.8+
- MkDocs + Material theme (déjà installés)

### Installation & Développement

```bash
# Aller dans le projet
cd /home/davidb/wiki_powerpoint

# Lancer le serveur local
mkdocs serve

# Ouvrir dans le navigateur
# → http://localhost:8000
```

### Build & Déploiement

```bash
# Regénérer le site (depuis wiki_powerpoint/)
mkdocs build

# Déployer en production (Netlify)
netlify deploy --prod --dir=site
```

---

## 📝 Éditer le Contenu

### Ajouter/Modifier du Contenu
1. Éditer les fichiers `.md` dans le dossier `src/`
2. Consulter `/home/davidb/TERMINOLOGIE_POWERPOINT.md` pour la terminologie
3. Utiliser les termes français OFFICIELS de Microsoft
4. Sauvegarder

### Regénérer le Site
```bash
cd /home/davidb/wiki_powerpoint
mkdocs build
mkdocs serve  # Tester local
```

### Déployer les Changements
```bash
netlify deploy --prod --dir=site
```

---

## 🔤 Terminologie Française

**IMPORTANT:** Consulter systématiquement le dictionnaire de référence:
```
/home/davidb/TERMINOLOGIE_POWERPOINT.md
```

Exemples de termes officiels:
- File → **Fichier**
- Home Tab → **Onglet Accueil**
- Slide → **Diapositive**
- Shape → **Forme**
- Animation → **Animation**
- Theme → **Thème**
- Master Slide → **Masque des diapositives**

**Règle:** Jamais de mélange français/anglais. Toujours utiliser les termes du dictionnaire.

---

## 📚 Guides de Référence

Fichiers de support à consulter:

| Fichier | Contenu |
|---------|---------|
| `/home/davidb/TERMINOLOGIE_POWERPOINT.md` | Dictionnaire complet (80+ termes) |
| `/home/davidb/GUIDE_MAINTENANCE.txt` | Procédures pour mises à jour futures |
| `/home/davidb/TRADUCTION_RESUME.txt` | Résumé complet des traductions |
| `/home/davidb/INDEX_FINAL.txt` | Navigation & structure complète |

---

## 🔄 Flux de Travail Standard

### Pour éditer le wiki:
```
1. cd /home/davidb/wiki_powerpoint
2. Éditer src/*.md
3. mkdocs build
4. mkdocs serve  (vérifier http://localhost:8000)
5. netlify deploy --prod
```

### Pour ajouter un nouveau terme français:
```
1. Consulter TERMINOLOGIE_POWERPOINT.md
2. Si le terme n'existe pas:
   a) Chercher dans PowerPoint français réel
   b) Ajouter au dictionnaire
   c) Utiliser partout dans src/
3. Regénérer & déployer
```

### Pour créer un nouveau wiki:
```
1. Créer un nouveau dossier: /home/davidb/wiki_[nom]/
2. Créer la structure:
   - wiki_[nom]/src/       (Markdown source)
   - wiki_[nom]/site/      (Generated HTML)
   - wiki_[nom]/mkdocs.yml (Configuration)
3. Utiliser mkdocs.yml comme template
4. Ajouter docs_dir: src/ et site_dir: site/
5. Commencer avec: mkdocs serve
```

---

## ✅ Checklist Avant Déploiement

- [ ] Tous les fichiers .md édités
- [ ] Utilisé TERMINOLOGIE_POWERPOINT.md
- [ ] Aucun terme anglais PowerPoint
- [ ] mkdocs build sans erreurs
- [ ] mkdocs serve fonctionne
- [ ] Navigation correcte
- [ ] Recherche fonctionne
- [ ] Dark mode OK
- [ ] Responsive (mobile) OK
- [ ] netlify deploy réussi
- [ ] Site live accessible

---

## 🔗 Ressources

**MkDocs:**
- Documentation: https://www.mkdocs.org/
- Material Theme: https://squidfunk.github.io/mkdocs-material/

**Déploiement:**
- Netlify: https://www.netlify.com/
- GitHub Pages: https://pages.github.com/

---

## 📞 Troubleshooting

| Problème | Solution |
|----------|----------|
| `mkdocs serve` ne démarre pas | Vérifier: `cd /home/davidb/wiki_powerpoint/` |
| Build échoue | Vérifier indentation YAML: `mkdocs build 2>&1` |
| Termes en anglais | Consulter TERMINOLOGIE_POWERPOINT.md |
| Déploiement échoue | `netlify login` puis `netlify status` |
| Recherche ne fonctionne | Regénérer: `mkdocs build` |

---

## 📋 Fichiers Importants

### Configuration
- `mkdocs.yml` - Configuration MkDocs (docs_dir: src/, site_dir: site/)

### Source (à éditer)
- `src/*.md` - Fichiers Markdown source
- `src/modules/*.md` - Modules détaillés

### Généré (à ignorer - régénéré par mkdocs build)
- `site/` - Site HTML statique (à déployer)

### Ignorés par Git
- `site/` - Regénéré à chaque build
- `mkdocs-env/` - Environnement virtuel
- `.cache/` - Cache

---

## 🎯 Objectif

Fournir un guide **complet, professionnel, et cohérent** sur Microsoft PowerPoint en **français officiel Microsoft**, destiné aux formateurs et apprenants de db-formation.tech.

---

## 📝 Notes Importantes

1. **Terminologie cohérente:** Tous les termes doivent suivre le dictionnaire TERMINOLOGIE_POWERPOINT.md
2. **Pas de mélange:** Jamais français + anglais dans une phrase
3. **Structure isolée:** Le projet wiki_powerpoint/ est complètement isolé
4. **Facilité de duplication:** Pour créer un nouveau wiki, copier la structure
5. **Production-ready:** Le site peut être déployé immédiatement après `mkdocs build`

---

## ✨ Status

✅ **Structure optimisée**
✅ **Configuration validée**
✅ **Terminologie française complète**
✅ **Prêt pour production**

---

Generated: 2026-05-30
Version: 1.0
