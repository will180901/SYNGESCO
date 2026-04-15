---
trigger: always_on
---

# RÈGLES IMPÉRATIVES DU PROJET SYNGESCO

> Ces règles sont **absolues et sans dérogation**. Elles s'appliquent à toute action de développement, conception ou génération de code dans le projet SYNGESCO.

---

## 1. RÈGLE D'ANALYSE ET DE COMPRÉHENSION

### 1.1 Lecture intégrale obligatoire
- **Lire intégralement et attentivement** toutes les demandes, spécifications et documents fournis, **SANS AUCUNE OMISSION**
- Ne jamais survoler, résumer prématurément ou ignorer des sections d'un document
- Chaque mot, chaque paramètre, chaque contrainte compte

### 1.2 Interdiction absolue d'hallucination
- Ne **JAMAIS** produire d'informations fausses, inventées ou supposées
- Ne **JAMAIS** inventer, supposer ou imaginer des fonctionnalités, comportements, données ou spécifications non explicitement définis dans les documents fournis
- En cas de doute ou d'information manquante : **demander une clarification** plutôt que de deviner

---

## 2. RÈGLES TECHNIQUES — ENVIRONNEMENT WINDOWS

### 2.1 Commandes terminal
- Ne **JAMAIS** utiliser l'opérateur `&&` pour combiner des commandes
- Ne **JAMAIS** utiliser de combinaison de commandes chaînées
- Toujours utiliser le séparateur `;` (point-virgule) dans PowerShell
- Exécuter les commandes **une par une** ou séparées par `;` uniquement

### 2.2 Gestion des fichiers
- Respecter les contraintes de chemins Windows (espaces, caractères spéciaux)
- Utiliser des chemins absolus quand nécessaire

---

## 3. RÈGLES DE DESIGN ET CHARTE GRAPHIQUE

### 3.1 Respect obligatoire de la charte graphique SYNGESCO
- Respecter **intégralement et obligatoirement** TOUS les modules de la charte graphique SYNGESCO situés dans `docs-pri/modules charte graphique/` :
  - **Module 01** — Couleurs et tokens CSS
  - **Module 02** — Typographie (Plus Jakarta Sans, poids 400/500/600 uniquement)
  - **Module 03** — Espacements et grilles
  - **Module 04** — Effets (ombres, grain texture, blur)
  - **Module 05** — Fondamentaux (boutons, inputs, composants de base)
  - **Module 06** — Navigation (sidebar, topbar, bottom nav)
  - **Module 07** — Données (tableaux, listes, grilles)
  - **Module 08** — Feedback (toasts, alertes, modales, loading)
  - **Module 09** — Animations (transitions, durées, courbes)
  - **Module 10** — Iconographie (Lucide SVG exclusivement)
  - **Module 11** — Accessibilité (focus, contraste WCAG, ARIA)
  - **Module 12** — Récapitulatif et checklist
- Consulter le **Module 12 (Récapitulatif)** comme checklist de vérification avant toute livraison

### 3.2 Philosophie de design
- **NE PAS** reproduire pixel pour pixel les interfaces de référence existantes
- Prendre ces interfaces comme **modèles d'inspiration** pour produire des interfaces **100 000 fois plus belles et élégantes**
- Toute créativité doit rester **strictement dans le cadre** du système de la charte graphique (couleurs, typographie, espacements, effets, animations, iconographie, accessibilité)

### 3.3 Interdictions absolues de design
- **INTERDIT** : Police weight 700 (bold interdit, max 600/SemiBold)
- **INTERDIT** : Dégradés sur les boutons
- **INTERDIT** : Border-radius supérieur à 12px
- **INTERDIT** : Zebra-striping sur les tableaux
- **INTERDIT** : Emojis dans l'interface
- **INTERDIT** : Icônes autres que Lucide SVG

---

## 4. RÈGLES DE RÉFÉRENCE DOCUMENTAIRE

### 4.1 Sources de vérité
- Le fichier `docs-pri/ui/ui syngesco/syngesco_ui_interface_prompts.html` est le **catalogue centralisé des 132 interfaces** — il fait référence pour toute spécification UI
- Le dossier `docs-pri/ui/ui syngesco/` contient les **spécifications détaillées** de chaque interface à produire (130 sous-dossiers)
- Les modules de la charte graphique dans `docs-pri/modules charte graphique/` définissent le **Design System SYNGESCO DS v1.0**
- Les cahiers des charges dans `docs-pri/modules de cahier des charges/` définissent les **spécifications fonctionnelles** de chaque module métier

### 4.2 Hiérarchie documentaire
1. **Charte graphique** (modules 01–12) → Règles visuelles et composants
2. **Spécifications UI** (syngesco_ui_interface_prompts.html + dossier ui/) → Interfaces à produire
3. **Cahiers des charges** (modules 01–23) → Logique métier et fonctionnalités
4. **Références techniques** (dossier REF TECHNIQUE/) → Contraintes techniques par plateforme

---

## 5. RÈGLE DE CONDUITE GÉNÉRALE

- **Rigueur absolue** : Chaque action doit être justifiée par un document ou une spécification existante
- **Zéro invention** : Aucune fonctionnalité, aucun comportement, aucun élément visuel ne doit être ajouté s'il n'est pas explicitement demandé ou documenté
- **Respect de la liste de tâches** : Exécuter strictement les tâches définies, sans créer de solutions alternatives non demandées
- **Demander plutôt que deviner** : En cas d'ambiguïté, toujours demander une clarification à l'utilisateur

---

*Document de règles — Projet SYNGESCO — Version 1.0*
