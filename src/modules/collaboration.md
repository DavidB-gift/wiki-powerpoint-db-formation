# Module: Collaboration & Partage

**Travailler en équipe, partager, exporter et distribuer les présentations.**

## Responsabilités

- Partager et collaborer en temps réel
- Gérer les versions et l'historique
- Exporterer en différents formats
- Protéger et sécuriser les fichiers
- Imprimer et distribuer

## Fichiers Clés

- **Fichier > Partager** — Partage collaboratif
- **Fichier > Exporter** — Conversion de format
- **Fichier > Imprimer** — Impression
- **Review tab** — Commentaires et suivi des modifications

## API Publique (Actions Utilisateur)

### Partager le fichier (OneDrive/PartagerPoint)
```
Fichier → Partager
  → Invite personne (email)
  → Choisir Can Edit / Can View
  → Envoyer lien
```

### Collaboration en temps réel
```
Une fois fichier sur OneDrive:
  → Plusieurs utilisateurs ouvrent le même fichier
  → Modifications visibles en live
  → Curseurs des collaborateurs visibles
```

### Suivi des modifications
```
Onglet Révision → Track Changes
  → Record Changes: active suivi
  → Accept/Reject: valider modifications
```

### Exporterer en PDF
```
Fichier → Exporter → Create PDF
  → Choisir options (Complet, slides sélectionnées)
  → Sauvegarder
```

### Exporterer en vidéo
```
Fichier → Exporter → Create a Video
  → Choisir résolution (1080p, 720p, etc.)
  → Durée par slide
  → Formater: MP4
```

### Exporterer en images (par slide)
```
Fichier → Exporter → Change Fichier Type
  → Image Formater (JPG, PNG)
  → Choisir qualité
```

### Imprimer
```
Fichier → Imprimer
  → Choisir layout (Slides, Handouts, Notes)
  → Copies, pages
  → Imprimerer
```

### Protéger le fichier
```
Fichier → Info → Protect Presentation
  → Mark as Final (lecture seule)
  → Encrypt with Password (protection MDP)
  → Restrict Editing
```

## Formaters d'Exporter

| Formater | Usage | Avantages | Inconvénients |
|---|---|---|---|
| **.pptx** | Natif PowerPoint | Éditable, complet | Nécessite MS Office |
| **.pdf** | Lecture universelle | Compatible partout | Non éditable, animations perdues |
| **.mp4** | Vidéo embarquée | Jouable sur n'importe quel lecteur | Fichier lourd, animations/interactivité perdues |
| **.jpg/.png** | Images par diapositive | Archive, archives | Pas de contexte, animations perdues |
| **.odp** | OpenOffice/LibreOffice | Compatibilité open-source | Peut ne pas préserver tous les formats |
| **.ppt** | Héritage | Compatible anciennes versions | Moins de fonctionnalités |

## Dépendances

- **Utilisé par:** Module Interactivité (partage de liens interactifs)
- **Utilise:** Tous les modules (export englobe tout)

## Patterns Courants

### Pattern 1: Collaboration en équipe
```
1. Créer présentation sur OneDrive/PartagerPoint
2. Fichier → Partager → Inviter collaborateurs
3. Chacun peut éditer en même temps
4. Commentaires: Onglet Insertion → Comment → @mentionner
5. Onglet Révision → Track Changes → Accepter/rejeter changements
```

### Pattern 2: Exporterer pour lecture hors-ligne
```
1. Fichier → Exporter → Create PDF
   → Distribuer PDF (universel, non-éditable)
2. Ou Fichier → Exporter → Create Video
   → Distribuer MP4 (jouable partout, aucun logiciel)
```

### Pattern 3: Sécuriser un document sensible
```
Fichier → Info → Protect Presentation
  → Encrypt with Password
  → Ou Mark as Final (verrouille édition)
```

### Pattern 4: Créer des handouts
```
Fichier → Imprimer
  → Disposition: Handouts (2/3/6 par page)
  → Imprimer to PDF
  → Distribuer aux participants
```

### Pattern 5: Archiver versions
```
Fichier → Info → Version History
  → Voir toutes les versions automatiques
  → Restore Version: revenir à version antérieure
  Ou: Fichier → Enregistrer As → <filename>-v1.0.pptx
```

## Gotchas

- **Partage vs Permission** — Partager ≠ donner accès; vérifier qui a accès
- **Offline mode** — Si pas d'internet, les changements sync en offline; risque conflits
- **PDF perd animations** — Les vidéos/animations/interactivité disparaissent en PDF
- **Vidéo peut être lourde** — MP4 à 1080p peut être 100+ MB; compresser si besoin
- **Formaters propriétaires** — .ppt et .pptx ne sont pas identiques; tester compatibilité
- **Mots de passe faibles** — Ne pas oublier MDP de fichier chiffré!

## Bonnes Pratiques

- ✅ Utiliser **OneDrive/PartagerPoint** pour collaboration (historique, versions)
- ✅ **PDF** pour archivage/distribution (universel)
- ✅ **MP4** pour présentation autonome (vidéo)
- ✅ Documenter les **droits d'accès** (qui peut voir/éditer)
- ✅ **Backup** fichiers importants
- ❌ Pas de versions manuelles (v1, v2, v3) — utiliser Version History
- ❌ Pas de partage public par défaut (sécurité)

## Ressources

- [Module Création](creation.md) — Créer présentations
- [Getting Started](../getting-started.md) — Workflow général
