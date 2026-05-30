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

- **Fichier > New** — Crée une présentation vierge ou à partir d'un modèle
- **Fichier > Open** — Ouvre un fichier existant
- **Home tab** — Nouvelles diapositives, dispositions
- **Fichier > Enregistrer / Enregistrer As** — Sauvegarde locale ou cloud

## API Publique (Actions Utilisateur)

### Créer une présentation
```
Fichier → New → Blank Presentation
  ou
Fichier → New → Modèles suggérés
  ou  
Fichier → New → Rechercher un modèle online
```

### Ajouter une diapositive
```
Onglet Accueil → Nouvelle diapositive
  ou
Clic droit Diapositive Panel → Nouvelle diapositive
  ou
Ctrl + M (clavier)
```

### Changer la disposition
```
Onglet Accueil → Disposition → Choisir disposition
```
**Dispositions courantes:**
- Titre et contenu
- Deux contenus
- Titre seul
- Vierge
- Titre et sous-titre

### Organiser les diapositives
```
Diapositive Sorter Onglet Affichage → Drag/Drop
  ou
Clic droit diapositive → Déplacer
```

### Créer des sections
```
Onglet Accueil → Section → New Section
  ou
Clic droit → Add Section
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

- **Utilisé par:** Module Conception, Animations, Exporter
- **Utilise:** Masques, Thèmes

## Patterns Courants

### Pattern 1: Utiliser des modèles
**Problème:** Commencer de zéro à chaque fois.
**Solution:** 
- Créer un modèle PowerPoint (.potx)
- Fichier → Enregistrer sous → Formater: Modèle Office PowerPoint (.potx)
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
- **Formater .pptx vs .ppt** — .pptx est plus nouveau, recommandé; .ppt est Legacy
- **OneDrive Auto-Enregistrer** — Active par défaut; peut créer confusion si versions
- **Dispositions héritent du Master** — Changer le Master affecte toutes les slides

## Ressources

- [Getting Started](../getting-started.md)
- [Module Design & Mise en page](design.md)
- [Module Animations](animations.md)
