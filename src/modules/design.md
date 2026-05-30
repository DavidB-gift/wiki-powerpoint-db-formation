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
- **Diapositive Master** (Onglet Affichage → Diapositive Master) — Modèle maître pour toutes les diapositives
- **Thème/theme1.xml** — Définition interne du thème (couleurs, fonts)

## API Publique (Actions Utilisateur)

### Appliquer un thème
```
Onglet Création → Thèmes → Cliquer sur thème
```
PowerPoint propose 40+ thèmes intégrés (Office, Design Ideas, etc.)

### Personnaliser les couleurs
```
Onglet Création → Variantes → Couleurs → Personnaliser
  ou
Onglet Création → Couleurs → Couleurs personnalisées
```

### Modifier les polices du thème
```
Onglet Création → Variantes → Polices → Polices personnalisées
```

### Changer l'arrière-plan
```
Onglet Création → Variantes → Arrière-plan
  ou
Clic droit diapositive → Mettre en forme l'arrière-plan
```

### Éditer le Diapositive Master
```
Onglet Affichage → Diapositive Master
  |
  Modifie la structure et style global
  |
Onglet Affichage → Normal → Retour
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

## Hiérarchie: Master → Disposition → Slide

```
Diapositive Master (Maître global)
  ├── Title Diapositive Disposition
  │   └── Diapositive 1 (Instance)
  ├── Title and Content Disposition
  │   ├── Diapositive 2 (Instance)
  │   └── Diapositive 3 (Instance)
  └── Blank Disposition
      └── Diapositive 4 (Instance)
```

**Modification au Master** → affecte **tous** les layouts et slides qui en héritent.

## Patterns Courants

### Pattern 1: Créer une identité corporative
**Objectif:** Tous les employés utilisent la même apparence.

**Actions:**
1. Créer un thème personnalisé (Onglet Création → Couleurs/Polices personnalisées)
2. Ajouter logo au Diapositive Master (Onglet Affichage → Diapositive Master → Onglet Insertion → Image)
3. Sauvegarder en tant que modèle (.potx)
4. Partager avec l'équipe

### Pattern 2: Varier l'apparence avec Variantes
```
Onglet Création → Variantes
Permet swapper couleurs/polices sans re-designer
```

### Pattern 3: Arrière-plan vidéo ou image
```
Clic droit diapositive → Mettre en forme l'arrière-plan
  → Remplissage → Image ou Vidéo
```

## Gotchas

- **Polices non intégrées** — Si partagez le fichier, la police peut ne pas être disponible sur autre PC
  - **Workaround:** Onglet Création → Variantes → Polices → Convertir polices non standard
  
- **Logo pixelisé au Diapositive Master** — Utiliser format vectoriel (SVG, EMF) ou haute résolution

- **Couleurs d'impression** — Les couleurs à l'écran ≠ couleurs imprimées
  - Vérifier en Imprimer Preview

- **Héritage du Master** — Impossible de supprimer layout sans l'enlever du Master d'abord

## Ressources

- [Module Création](creation.md) — Créer présentations
- [Module Objets](objets.md) — Insérer contenu
- [Architecture](../architecture.md) — Comprendre structure XML
