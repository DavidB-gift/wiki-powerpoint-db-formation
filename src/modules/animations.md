# Module: Animations & Transitions

**Ajouter des effets visuels et de la dynamique temporelle aux présentations.**

## Responsabilités

- Ajouter animations aux objets (entrée, accent, sortie)
- Configurer l'ordre et le timing des animations
- Appliquer des transitions entre diapositives
- Contrôler la vitesse et les délais
- Créer des sequences complexes

## Fichiers Clés

- **Animations tab** — Tous les outils d'animation
- **Transitions tab** — Effets inter-diapositives
- **slides/slide1.xml** — Définitions XML des animations

## Types d'Animations

### Animations d'Entrée
```
Apparition, Fondu, Wipe, Zoom, Bounce, etc.
```
Usage: Faire apparaître du contenu progressivement

### Animations d'Accent
```
Surligner, Agrandir, Couleur de remplissage, Rotation, etc.
```
Usage: Mettre l'accent sur un élément déjà visible

### Animations de Sortie
```
Disparition, Fondu, Wipe, Zoom arrière, Bounce arrière, etc.
```
Usage: Faire disparaître du contenu

## API Publique (Actions Utilisateur)

### Ajouter une animation
```
Sélectionner objet
  → Onglet Animations → Choisir type (Entrance, Emphasis, Exit)
```

### Configurer le timing
```
Onglet Animations → Duration: Slow/Medium/Fast
  → Delay: X secondes avant démarrage
  → Trigger: On Cliquer / With Previous / After Previous
```

### Visualiser l'ordre
```
Onglet Animations → Volet Animation (panneau latéral)
  Affiche: Numéro, nom animation, timing
```

### Ajouter transition entre diapositives
```
Onglet Transitions → Choisir effet (Fade, Push, Wipe, etc.)
  → Duration
  → Apply to All (ou diapositive courante)
```

### Créer une séquence complexe
```
1. Ajouter objet 1 → Animation entrée
2. Ajouter objet 2 → Animation entrée (Trigger: After Previous, Delay 0.5s)
3. Ajouter objet 1 → Animation d'accent (Trigger: With Previous)
4. Ajouter objet 1 → Animation sortie (Trigger: On Click)
```

## Structure Interne

Les animations sont stockées dans le XML de la diapositive:

```xml
<p:timing>
  <p:tnLst>  <!-- Timeline list -->
    <p:par>  <!-- Animation parallel (groupe) -->
      <p:cTn>
        <p:stEffect/>  <!-- Animation entrée/accent/sortie -->
      </p:cTn>
      
      <p:animLst>
        <p:animEffect>
          <p:cBhvr>
            <p:cTn dur="500"/>  <!-- Duration: 500ms -->
            <p:spTgt spid="3"/>  <!-- Target: shape avec id=3 -->
            <p:attrNameLst>
              <p:attrName>ppt_x</p:attrName>  <!-- Animate X position -->
            </p:attrNameLst>
          </p:cBhvr>
        </p:animEffect>
      </p:animLst>
    </p:par>
  </p:tnLst>
</p:timing>
```

## Dépendances

- **Utilisé par:** Module Interactivité (actions au clic)
- **Utilise:** Module Objets (les éléments à animer)

## Patterns Courants

### Pattern 1: Révéler contenu progressivement
```
Diapo "Agenda" avec 4 points:
  1. Ajouter 4 bullets
  2. Chaque bullet → Animation d'entrée (Wipe Left, After Previous, 0.3s)
     → Les bullets apparaissent une après l'autre
```

### Pattern 2: Présentation interactive (clic contrôlé)
```
Diapo avec 3 réponses possibles:
  → Cacher tous les élé (Animation sortie) au démarrage
  → Chaque réponse: Animation d'entrée (Trigger: On Click)
  → Presenter clique pour révéler progressivement
```

### Pattern 3: Transition cohérente
```
Onglet Transitions → Push Right
  → Apply to All
  → Toutes les diapositives utilisent le même effet
```

### Pattern 4: Animation d'objet complexe (SmartArt)
```
Onglet Insertion → SmartArt (organigramme)
  → Onglet Animations → Choisir "Wipe" ou "Fade"
  → Option: Animate shape level (1st level, 2nd level, etc.)
     → Les éléments apparaissent hiérarchiquement
```

## Gotchas

- **Trop d'animations ralentit** — Chaque animation a un coût CPU; limiter à <10 par slide
- **Animations distraites** — Bounce/Spin sont flashy mais peu professionnels
- **Timing compliqué difficile à maintenir** — Utiliser Volet Animation pour visualiser
- **Transitions non compatibles** — Certains effets ne fonctionnent pas sur tous les lecteurs
- **Animation vidéo/audio** — Les sons peuvent jouer à côté des animations; tester
- **Présentation vs Exporter** — Les animations disparaissent en PDF/vidéo exportée

## Bonnes Pratiques

- ✅ Utiliser animations **subtiles** (Fade, Wipe) plutôt que flashy (Bounce, Spin)
- ✅ **Limiter** à <5 animations par slide
- ✅ **Grouperer** animations liées avec "With Previous"
- ✅ **Tester** en diaporama complet (F5) avant présentation
- ❌ Éviter sons de transition (distrayant)
- ❌ Éviter clignotement constant (migraine)

## Ressources

- [Module Objets](objets.md) — Éléments à animer
- [Module Interactivité](interactivite.md) — Actions au clic
- [Productivité](productivite.md) — Raccourcis
