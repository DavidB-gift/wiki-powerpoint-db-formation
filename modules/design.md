# Module: Conception & Mise en page

**Contrôler l'apparence visuelle globale et les mises en page des diapositives.**

## Responsabilités

- Sélectionner et personnaliser les thèmes
- Créer et modifier les masques de diapositives
- Gérer les couleurs, polices et arrière-plans
- Appliquer des mises en page cohérentes
- Maintenir une identité visuelle uniforme

## Fichiers Clés

- **Design tab** — Thèmes, variantes, couleurs, polices
- **Slide Master** (View → Slide Master) — Modèle maître pour toutes les diapositives
- **Theme/theme1.xml** — Définition interne du thème (couleurs, fonts)

## API Publique (Actions Utilisateur)

### Appliquer un thème
```
Design → Thèmes → Cliquer sur thème
```
PowerPoint propose 40+ thèmes intégrés (Office, Design Ideas, etc.)

### Personnaliser les couleurs
```
Design → Variantes → Couleurs → Personnaliser
  ou
Design → Couleurs → Couleurs personnalisées
```

### Modifier les polices du thème
```
Design → Variantes → Polices → Polices personnalisées
```

### Changer l'arrière-plan
```
Design → Variantes → Arrière-plan
  ou
Right-click diapositive → Mettre en forme l'arrière-plan
```

### Éditer le Slide Master
```
View → Slide Master
  |
  Modifie la structure et style global
  |
View → Normal → Retour
```

**Que modifier dans le Master:**
- Logo et en-têtes/pieds de page
- Police et couleur par défaut
- Positions des placeholders
- Arrière-plan et décors

## Structure Interne

Le thème PowerPoint est défini dans `ppt/theme/theme1.xml`:

```xml
<a:theme>
  <a:themeElements>
    <a:clrScheme>  <!-- Palette de couleurs -->
      <a:srgbClr val="FFFFFF"/>  <!-- Couleur RGB -->
    </a:clrScheme>
    <a:fontScheme>  <!-- Polices -->
      <a:majorFont>  <!-- Titres -->
        <a:latin typeface="Calibri"/>
      </a:majorFont>
      <a:minorFont>  <!-- Corps -->
        <a:latin typeface="Calibri"/>
      </a:minorFont>
    </a:fontScheme>
  </a:themeElements>
</a:theme>
```

## Dépendances

- **Utilisé par:** Module Objets, Animations
- **Utilise:** Aucune dépendance forte

## Hiérarchie: Master → Layout → Slide

```
Slide Master (Maître global)
  ├── Title Slide Layout
  │   └── Slide 1 (Instance)
  ├── Title and Content Layout
  │   ├── Slide 2 (Instance)
  │   └── Slide 3 (Instance)
  └── Blank Layout
      └── Slide 4 (Instance)
```

**Modification au Master** → affecte **tous** les layouts et slides qui en héritent.

## Patterns Courants

### Pattern 1: Créer une identité corporative
**Objectif:** Tous les employés utilisent la même apparence.

**Actions:**
1. Créer un thème personnalisé (Design → Couleurs/Polices personnalisées)
2. Ajouter logo au Slide Master (View → Slide Master → Insert → Image)
3. Sauvegarder en tant que modèle (.potx)
4. Partager avec l'équipe

### Pattern 2: Varier l'apparence avec Variantes
```
Design → Variantes
Permet swapper couleurs/polices sans re-designer
```

### Pattern 3: Arrière-plan vidéo ou image
```
Right-click diapositive → Mettre en forme l'arrière-plan
  → Remplissage → Image ou Vidéo
```

## Gotchas

- **Polices non intégrées** — Si partagez le fichier, la police peut ne pas être disponible sur autre PC
  - **Workaround:** Design → Variantes → Polices → Convertir polices non standard
  
- **Logo pixelisé au Slide Master** — Utiliser format vectoriel (SVG, EMF) ou haute résolution

- **Couleurs d'impression** — Les couleurs à l'écran ≠ couleurs imprimées
  - Vérifier en Print Preview

- **Héritage du Master** — Impossible de supprimer layout sans l'enlever du Master d'abord

## Ressources

- [Module Création](creation.md) — Créer présentations
- [Module Objets](objets.md) — Insérer contenu
- [Architecture](../architecture.md) — Comprendre structure XML
