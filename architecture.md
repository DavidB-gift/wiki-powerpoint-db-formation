# Architecture PowerPoint

## Vue d'ensemble

Microsoft PowerPoint est une **application de création de présentations** construite autour de trois concepts fondamentaux:

1. **Diapositives** — conteneurs de contenu
2. **Objets** — éléments visuels (texte, formes, images, etc.)
3. **Animations & Transitions** — dynamique temporelle

L'architecture suit un modèle **document-centric** où chaque présentation (.pptx) est un conteneur XML structuré.

## Composants Principaux

```mermaid
flowchart TD
    User([Utilisateur]) -->|Crée/Édite| UI["Interface Ribbon<br/>(Onglets, Boutons)"]
    UI -->|Manipule| Document["Document PowerPoint<br/>(.pptx = ZIP XML)"]
    
    Document -->|Contient| Slides["Diapositives<br/>(Slide1, Slide2, ...)"]
    Slides -->|Contiennent| Objects["Objets<br/>(Texte, Shapes, Images)"]
    
    Objects -->|Appliquent| Animations["Animations<br/>(Entrée, Accent, Sortie)"]
    Slides -->|Utilisent| Transitions["Transitions<br/>(Fondu, Poussée, etc.)"]
    
    Slides -->|Héritent de| Masters["Masques<br/>(Master, Layouts)"]
    Masters -->|Définissent| Theme["Thème<br/>(Couleurs, Fonts, Fond)"]
    
    User -->|Lance| Slideshow["Diaporama<br/>(Affichage plein écran)"]
    Slideshow -->|Affiche| Slides
    Slideshow -->|Exécute| Animations
    Slideshow -->|Affiche| Transitions
```

## Flux de Travail Typique

```mermaid
sequenceDiagram
    participant User as Utilisateur
    participant UI as Interface PowerPoint
    participant Doc as Document (.pptx)
    participant Render as Moteur de Rendu
    participant Export as Export

    User->>UI: Ouvre/Crée présentation
    UI->>Doc: Charge la structure XML
    Doc->>UI: Affiche diapositives
    
    User->>UI: Ajoute objet (texte/image)
    UI->>Doc: Sauvegarde changement
    Doc->>Render: Met à jour affichage
    Render->>UI: Rendu actualisé
    
    User->>UI: Ajoute animation
    UI->>Doc: Enregistre sequence anim
    
    User->>UI: Lance diaporama
    Render->>UI: Boucle diapositives + anim
    
    User->>UI: Exporte en PDF
    Export->>Export: Convertit objets
    Export-->>User: Fichier PDF
```

## Structure du Fichier .PPTX

Un fichier PowerPoint (.pptx) est une **archive ZIP** contenant:

```
presentation.pptx
├── [Content_Types].xml          # Types de contenu
├── _rels/                       # Relations entre fichiers
├── ppt/
│   ├── presentation.xml         # Propriétés principales
│   ├── slides/
│   │   ├── slide1.xml
│   │   ├── slide2.xml
│   │   └── ...
│   ├── slideMasters/            # Masques de diapositives
│   ├── slideLayouts/            # Mises en page
│   ├── media/
│   │   ├── image1.png
│   │   ├── video1.mp4
│   │   └── ...
│   ├── charts/                  # Graphiques embarqués
│   └── theme/
│       └── theme1.xml           # Thème de couleurs/fonts
└── docProps/
    ├── core.xml                 # Métadonnées (auteur, titre, etc.)
    └── app.xml                  # Propriétés app
```

## Couches Fonctionnelles

### 1. Couche Présentation (UI)
- **Ribbon** (onglets: Accueil, Insertion, Conception, etc.)
- **Panneaux latéraux** (Diapositives, Animations, Transitions)
- **Zones de contenu** (Diapositives, Notes, Aperçu)

### 2. Couche Document
- **Structure XML** des diapositives
- **Relations** entre objets
- **Métadonnées** et propriétés
- **Historique des versions** (OneDrive)

### 3. Couche Rendu
- **Engine de dessin** — convertit XML → pixels
- **Moteur d'animation** — exécute sequences temporelles
- **Gestion de transitions** — effets inter-diapositives

### 4. Couche Export
- **PDF** (perte d'interactivité)
- **Vidéo** (MP4, WMV)
- **Images** (JPG, PNG)
- **Formats hérités** (.ppt, ODP)

## Paradigmes de Conception

| Paradigme | Description |
|---|---|
| **Maître/Détail** | Les masques (maître) définissent la structure; les slides (détails) héritent |
| **Composable** | Les diapositives se composent d'objets indépendants |
| **Temporel** | Animations et transitions ajoutent une dimension temps |
| **Thématique** | Un thème global contrôle apparence (couleurs, fonts, fond) |

## Étendue du Système

### Intégré
- Texte riche (formatage, listes, colonnes)
- Formes et SmartArt
- Graphiques (intégrés à Excel)
- Tableaux
- Images et vidéos
- Sons et musique

### Extensions (via Plugin)
- Macros VBA
- Add-ins Office (JavaScript)
- Intégrations cloud (Sway, Forms)

### Limites
- Pas de multi-threading natif (VBA limité)
- Pas de base de données embarquée
- Export limité sans extensions

---

Voir aussi:
- [Création & Structure](modules/creation.md)
- [Objets & Contenu](modules/objets.md)
- [Animations](modules/animations.md)
