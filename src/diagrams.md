# Diagrammes PowerPoint

## Diagramme de Classes - Objets PowerPoint

```mermaid
classDiagram
    class Presentation {
        -string title
        -string author
        -Slide[] slides
        -Thème theme
        +addSlide()
        +removeSlide()
        +export(format)
    }
    
    class Diapositive {
        -string layout
        -Forme[] objects
        -Animation[] animations
        -Transition transition
        +addObject()
        +removeObject()
        +setDisposition()
    }
    
    class Forme {
        -string type
        -Position position
        -Size size
        -Fill fill
        -TextBody text
        +move()
        +resize()
        +format()
    }
    
    class TextBox {
        -RichText content
        -Font font
        -Alignerment alignment
        +setText()
        +formatText()
    }
    
    class Image {
        -string path
        -Resolution resolution
        +compress()
        +crop()
    }
    
    class Animation {
        -string type
        -int duration
        -int delay
        -Trigger trigger
        +setTiming()
        +setEffect()
    }
    
    class Transition {
        -string effect
        -int duration
        -Sound sound
        +setDuration()
        +setEffect()
    }
    
    class Thème {
        -ColorScheme colors
        -FontScheme fonts
        -Background background
        +applyToPresentation()
    }
    
    Presentation "*" -- "1" Thème
    Presentation "1" -- "*" Slide
    Diapositive "1" -- "*" Forme
    Diapositive "1" -- "0..1" Transition
    Forme <|-- TextBox
    Forme <|-- Image
    TextBox "1" -- "*" Animation
    Image "1" -- "*" Animation
```

## Diagramme de Flux - Cycle de Vie d'une Présentation

```mermaid
sequenceDiagram
    participant User as Utilisateur
    participant UI as Interface PowerPoint
    participant Fichier as Fichier (.pptx)
    participant Render as Moteur Rendu
    participant Exporter as Exporter

    User->>UI: 1. Ouvre/Crée
    UI->>File: Charge/Crée structure XML
    
    loop Édition
        User->>UI: Ajoute/Modifie contenu
        UI->>File: Sauvegarde changement
        File->>Render: Met à jour affichage
        Render->>UI: Rendu actualisé
    end
    
    User->>UI: Ajoute animations
    UI->>File: Enregistre timeline
    
    alt Prévisualiser
        User->>UI: F5 (Slideshow)
        UI->>Render: Lancer boucle
        Render->>UI: Affiche diapositives
        Render->>UI: Exécute animations
    end
    
    alt Exporterer
        User->>UI: Fichier → Exporter
        UI->>Exporter: Demande conversion
        Exporter->>Exporter: PDF / MP4 / Images
        Exporter-->>User: Fichier généré
    end
    
    User->>UI: Fichier → Enregistrer
    UI->>File: Finalise enregistrement
```

## Diagramme Hiérarchique - Structure du Fichier .PPTX

```mermaid
flowchart TD
    Root["presentation.pptx<br/>(ZIP Archive)"]
    
    Root --> Meta["Métadonnées"]
    Root --> Content["Contenu"]
    Root --> Media["Ressources"]
    
    Meta --> Core["docProps/core.xml<br/>(Titre, Auteur, Date)"]
    Meta --> App["docProps/app.xml<br/>(Stats, Version)"]
    
    Content --> Main["ppt/presentation.xml<br/>(Structure globale)"]
    Content --> Slides["ppt/slides/<br/>(Diapositives)"]
    Content --> Masters["ppt/slideMasters/<br/>(Gabarits)"]
    Content --> Dispositions["ppt/slideDispositions/<br/>(Mises en page)"]
    Content --> Rels["_rels/(Relations)"]
    
    Media --> Images["ppt/media/images"]
    Media --> Videos["ppt/media/videos"]
    Media --> Sounds["ppt/media/sounds"]
    
    Diapositives --> Slide1["slide1.xml"]
    Diapositives --> Slide2["slide2.xml"]
    Diapositives --> SlideN["slide...xml"]
    
    Style: fill:#e1f5ff
```

## Diagramme de Dépendances - Modules

```mermaid
graph LR
    A["📝 Création<br/>& Structure"]
    B["🎨 Design<br/>& Mise en page"]
    C["🎯 Objets<br/>& Contenu"]
    D["✨ Animations<br/>& Transitions"]
    E["🔗 Interactivité"]
    F["👥 Collaboration<br/>& Partage"]
    G["⚙️ Outils<br/>Avancés"]
    H["⌨️ Productivité"]
    
    A -->|Utilise| B
    A -->|Utilise| C
    C -->|Applique| B
    C -->|Animer| D
    D -->|Trigger| E
    E -->|Partage| F
    A -->|Exporter| F
    G -->|Macro| A
    G -->|Macro| C
    H -->|Raccourcis| A
    H -->|Raccourcis| B
    H -->|Raccourcis| C
    
    style A fill:#fff9c4
    style B fill:#f3e5f5
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f1f8e9
    style F fill:#ede7f6
    style G fill:#ffe0b2
    style H fill:#e0f2f1
```

---

**Voir aussi:** [Architecture détaillée](../architecture.md)
