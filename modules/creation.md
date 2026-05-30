# Module: Création & Structure

**Crée et organise vos présentations du zéro jusqu'à la publication.**

## Responsabilités

- Créer une nouvelle présentation
- Ajouter, dupliquer, supprimer des diapositives
- Organiser les diapositives (réordonnancer, grouper)
- Configurer les propriétés de la présentation (titre, auteur, sujet)
- Gérer les sections pour les présentations complexes
- Enregistrer et gérer les versions

## Fichiers Clés

- **File > New** — Crée une présentation vierge ou à partir d'un modèle
- **File > Open** — Ouvre un fichier existant
- **Home tab** — Nouvelles diapositives, dispositions
- **File > Save / Save As** — Sauvegarde locale ou cloud

## API Publique (Actions Utilisateur)

### Créer une présentation
```
File → New → Blank Presentation
  ou
File → New → Modèles suggérés
  ou  
File → New → Rechercher un modèle online
```

### Ajouter une diapositive
```
Home → New Slide
  ou
Right-click Slide Panel → New Slide
  ou
Ctrl + M (clavier)
```

### Changer la disposition
```
Home → Layout → Choisir disposition
```
**Dispositions courantes:**
- Titre et contenu
- Deux contenus
- Titre seul
- Vierge
- Titre et sous-titre

### Organiser les diapositives
```
Slide Sorter View → Drag/Drop
  ou
Right-click diapositive → Déplacer
```

### Créer des sections
```
Home → Section → New Section
  ou
Right-click → Add Section
```
Utile pour: organiser les grandes présentations (chapitre 1, chapitre 2, etc.)

## Structure Interne

Une présentation est composée de:

| Élément | Rôle |
|---|---|
| **Presentation.xml** | Propriétés et ordre des diapositives |
| **Slides/** | Dossier contenant chaque diapositive (slide1.xml, slide2.xml, ...) |
| **SlideMasters/** | Gabarits de conception |
| **Rels** | Relations entre fichiers |

## Dépendances

- **Utilisé par:** Module Conception, Animations, Export
- **Utilise:** Masques, Thèmes

## Patterns Courants

### Pattern 1: Utiliser des modèles
**Problème:** Commencer de zéro à chaque fois.
**Solution:** 
- Créer un modèle PowerPoint (.potx)
- Fichier → Enregistrer sous → Format: Modèle Office PowerPoint (.potx)
- Ré-utiliser: Fichier → Nouveau → Mes modèles

### Pattern 2: Sections pour maîtriser la complexité
**Problème:** Présentation avec 50+ diapositives devient innavigable.
**Solution:**
```
Section "Introduction"
  - Diapo 1: Titre
  - Diapo 2: Agenda
  
Section "Contenu - Partie 1"
  - Diapo 3-10: Détails
  
Section "Questions"
  - Diapo 11: Q&A
```

## Gotchas

- **Sauvegarder souvent** — PowerPoint peut crasher; Ctrl+S régulièrement
- **Format .pptx vs .ppt** — .pptx est plus nouveau, recommandé; .ppt est Legacy
- **OneDrive Auto-Save** — Active par défaut; peut créer confusion si versions
- **Layouts héritent du Master** — Changer le Master affecte toutes les slides

## Ressources

- [Getting Started](../getting-started.md)
- [Module Design & Mise en page](design.md)
- [Module Animations](animations.md)
