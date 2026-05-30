# Module: Collaboration & Partage

**Travailler en équipe, partager, exporter et distribuer les présentations.**

## Responsabilités

- Partager et collaborer en temps réel
- Gérer les versions et l'historique
- Exporter en différents formats
- Protéger et sécuriser les fichiers
- Imprimer et distribuer

## Fichiers Clés

- **File > Share** — Partage collaboratif
- **File > Export** — Conversion de format
- **File > Print** — Impression
- **Review tab** — Commentaires et suivi des modifications

## API Publique (Actions Utilisateur)

### Partager le fichier (OneDrive/SharePoint)
```
File → Share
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
Review → Track Changes
  → Record Changes: active suivi
  → Accept/Reject: valider modifications
```

### Exporter en PDF
```
File → Export → Create PDF
  → Choisir options (Complet, slides sélectionnées)
  → Sauvegarder
```

### Exporter en vidéo
```
File → Export → Create a Video
  → Choisir résolution (1080p, 720p, etc.)
  → Durée par slide
  → Format: MP4
```

### Exporter en images (par slide)
```
File → Export → Change File Type
  → Image Format (JPG, PNG)
  → Choisir qualité
```

### Imprimer
```
File → Print
  → Choisir layout (Slides, Handouts, Notes)
  → Copies, pages
  → Printer
```

### Protéger le fichier
```
File → Info → Protect Presentation
  → Mark as Final (lecture seule)
  → Encrypt with Password (protection MDP)
  → Restrict Editing
```

## Formats d'Export

| Format | Usage | Avantages | Inconvénients |
|---|---|---|---|
| **.pptx** | Natif PowerPoint | Éditable, complet | Nécessite MS Office |
| **.pdf** | Lecture universelle | Compatible partout | Non éditable, animations perdues |
| **.mp4** | Vidéo embarquée | Jouable sur n'importe quel lecteur | Fichier lourd, animations/interactivité perdues |
| **.jpg/.png** | Images par slide | Archive, archives | Pas de contexte, animations perdues |
| **.odp** | OpenOffice/LibreOffice | Compatibilité open-source | Peut ne pas préserver tous les formats |
| **.ppt** | Héritage | Compatible anciennes versions | Moins de fonctionnalités |

## Dépendances

- **Utilisé par:** Module Interactivité (partage de liens interactifs)
- **Utilise:** Tous les modules (export englobe tout)

## Patterns Courants

### Pattern 1: Collaboration en équipe
```
1. Créer présentation sur OneDrive/SharePoint
2. File → Share → Inviter collaborateurs
3. Chacun peut éditer en même temps
4. Commentaires: Insert → Comment → @mentionner
5. Review → Track Changes → Accepter/rejeter changements
```

### Pattern 2: Exporter pour lecture hors-ligne
```
1. File → Export → Create PDF
   → Distribuer PDF (universel, non-éditable)
2. Ou File → Export → Create Video
   → Distribuer MP4 (jouable partout, aucun logiciel)
```

### Pattern 3: Sécuriser un document sensible
```
File → Info → Protect Presentation
  → Encrypt with Password
  → Ou Mark as Final (verrouille édition)
```

### Pattern 4: Créer des handouts
```
File → Print
  → Layout: Handouts (2/3/6 par page)
  → Print to PDF
  → Distribuer aux participants
```

### Pattern 5: Archiver versions
```
File → Info → Version History
  → Voir toutes les versions automatiques
  → Restore Version: revenir à version antérieure
  Ou: File → Save As → <filename>-v1.0.pptx
```

## Gotchas

- **Partage vs Permission** — Partager ≠ donner accès; vérifier qui a accès
- **Offline mode** — Si pas d'internet, les changements sync en offline; risque conflits
- **PDF perd animations** — Les vidéos/animations/interactivité disparaissent en PDF
- **Vidéo peut être lourde** — MP4 à 1080p peut être 100+ MB; compresser si besoin
- **Formats propriétaires** — .ppt et .pptx ne sont pas identiques; tester compatibilité
- **Mots de passe faibles** — Ne pas oublier MDP de fichier chiffré!

## Bonnes Pratiques

- ✅ Utiliser **OneDrive/SharePoint** pour collaboration (historique, versions)
- ✅ **PDF** pour archivage/distribution (universel)
- ✅ **MP4** pour présentation autonome (vidéo)
- ✅ Documenter les **droits d'accès** (qui peut voir/éditer)
- ✅ **Backup** fichiers importants
- ❌ Pas de versions manuelles (v1, v2, v3) — utiliser Version History
- ❌ Pas de partage public par défaut (sécurité)

## Ressources

- [Module Création](creation.md) — Créer présentations
- [Getting Started](../getting-started.md) — Workflow général
