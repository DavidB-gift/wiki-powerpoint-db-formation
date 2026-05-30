# Module: Objets & Contenu

**Insérer, formater et gérer tous les types de contenu dans les diapositives.**

## Responsabilités

- Insérer texte riche et formaté
- Ajouter formes et SmartArt
- Insérer images et logos
- Créer et intégrer graphiques
- Ajouter tableaux et listes
- Insérer vidéos et audio

## Fichiers Clés

- **Home, Insert tabs** — Outils pour insérer objets
- **slides/slide1.xml** — Définition XML de chaque objet
- **media/** — Images, vidéos, sons embarqués

## Types d'Objets

| Type | Insertion | Usage |
|---|---|---|
| **Texte** | Onglet Accueil → Zone de texte / Onglet Insertion → Text | Contenu principal |
| **Formes** | Onglet Insertion → Formes | Diagrammes, appels, flèches |
| **SmartArt** | Onglet Insertion → SmartArt | Organigrammes, processus |
| **Images** | Onglet Insertion → Pictures | Photos, logos, illustrations |
| **Graphiques** | Onglet Insertion → Graphique | Données, statistiques |
| **Tableauaux** | Onglet Insertion → Tableau | Données structurées |
| **Vidéo** | Onglet Insertion → Video → Ce fichier/En ligne | Contenu multimédia |
| **Audio** | Onglet Insertion → Audio → Ce fichier | Narration, musique |

## API Publique (Actions Utilisateur)

### Insérer texte
```
Onglet Insertion → Zone de texte
  → Cliquer & drag sur slide
  → Type texte
```

### Formaterer le texte
```
Onglet Accueil → Font/Size/Color/Bold/Italic
  ou
Clic droit texte → Formater Texte
```

### Insérer forme
```
Onglet Insertion → Formes → Choisir forme
  → Cliquer & drag sur slide
```

### Ajouter texte à une forme
```
Double-click forme → Type texte
```

### Insérer graphique
```
Onglet Insertion → Graphique
  → Choisir type (Colonne, Ligne, Camembert, etc.)
  → Éditer données dans Excel intégré
```

### Insérer image
```
Onglet Insertion → Pictures → From This Device/Online
  → Sélectionner image
```

### Ajouter tableau
```
Onglet Insertion → Tableau → Spécifier lignes/colonnes
```

## Structure Interne

Chaque objet est défini dans le XML de la diapositive:

```xml
<p:cSld>
  <p:spTree>
    <p:sp>  <!-- Forme (forme ou texte) -->
      <p:nvSpPr>
        <p:cNvPr name="TextBox 1"/>
      </p:nvSpPr>
      <p:spPr>  <!-- Propriétés: position, taille, remplissage -->
        <a:xfrm>
          <a:off x="1000" y="2000"/>
          <a:ext cx="3000" cy="1500"/>
        </a:xfrm>
      </p:spPr>
      <p:txBody>  <!-- Contenu texte -->
        <a:p>
          <a:r>
            <a:t>Mon texte</a:t>
          </a:r>
        </a:p>
      </p:txBody>
    </p:sp>
    
    <p:pic>  <!-- Image -->
      <p:nvPicPr>
        <p:cNvPr name="Image 1"/>
      </p:nvPicPr>
      <p:blipFill>
        <a:blip r:embed="rId4"/>  <!-- Référence au fichier image -->
      </p:blipFill>
    </p:pic>
  </p:spTree>
</p:cSld>
```

## Dépendances

- **Utilisé par:** Module Animations, Interactivité
- **Utilise:** Module Design (thème, couleurs)

## Patterns Courants

### Pattern 1: Créer une infographie
```
1. Onglet Insertion → Formes → Rectangles pour cadres
2. Onglet Insertion → Icons/Images pour logos
3. Onglet Accueil → Aligner pour aligner parfaitement
4. Onglet Accueil → Grouper pour grouper objets liés
```

### Pattern 2: Graphique dynamique lié à Excel
```
Onglet Insertion → Graphique (crée Excel intégré)
  → Edit Data
  → Lier à fichier Excel externe (Data > Edit Links)
```

### Pattern 3: Formaterage conditionnel de tableau
```
Insérer tableau
  → Clic droit → Design (Tableau Design tab)
  → Choisir style + banded rows/columns
```

### Pattern 4: Superposition et ordre Z
```
Clic droit objet → Send to Back / Bring to Front
  Utile pour: images en arrière-plan, superposition
```

## Gotchas

- **Polices disparaissent** — Utiliser polices système (Calibri, Arial, Times) ou intégrer fonts
- **Images non intégrées** — Utiliser Compress Pictures si fichier devient énorme
- **Graphiques Excel externes** — Liens cassent si fichier Excel déplacé
- **SmartArt trop complexe** — Ralentit la présentation; simplifier si possible
- **Vidéos non lues** — Codec dépend du lecteur; tester sur device cible
- **Tableauaux surchargés** — Limiter à max 3-4 colonnes pour lisibilité

## Ressources

- [Module Design](design.md) — Apparence et polices
- [Module Animations](animations.md) — Animer les objets
- [Module Interactivité](interactivite.md) — Actions et boutons
