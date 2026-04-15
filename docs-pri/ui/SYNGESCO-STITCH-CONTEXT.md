# SYNGESCO — CONTEXTE MAÎTRE STITCH
> Colle ce document intégralement au début de chaque session Stitch avant tout prompt d'interface.
> Version 1.0 — Basé sur les cahiers des charges et la charte graphique officiels du projet.

---

## 1. PRÉSENTATION DU PROJET

SYNGESCO (Système National de Gestion Scolaire du Congo) est un ERP institutionnel de gestion scolaire pour la République du Congo — Ministère de l'Enseignement. Il couvre l'ensemble du cycle de vie scolaire : inscription, classes, emplois du temps, notes, absences, bulletins, paiements, inspections et supervision nationale.

Architecture hybride : application **desktop offline-first (Tauri 2)** dans chaque établissement + application **web de supervision (Next.js)** pour le Ministère et les inspecteurs + application **mobile (React Native)** pour les parents et les inspecteurs terrain. Les trois plateformes se synchronisent vers un serveur national centralisé (NestJS + PostgreSQL).

---

## 2. PLATEFORMES ET RÔLES

### Plateformes
| Plateforme | Technologie | Utilisateurs cibles | Mode |
|---|---|---|---|
| Desktop | Tauri 2 + Next.js SSG | Personnel d'établissement | Offline-first |
| Web | Next.js 14+ | Superviseurs nationaux | En ligne |
| Mobile | React Native | Parents, inspecteurs terrain | Offline partiel |

### 8 rôles du système
| Rôle | Plateforme | Description |
|---|---|---|
| SuperAdmin | Web | Équipe technique — administration système globale |
| AdminMinistère | Web | Cadres du Ministère — supervision et configuration nationale |
| InspecteurRégional | Web + Mobile | Inspecteurs — évaluation et rapports terrain |
| DirecteurÉcole | Desktop | Directeur d'établissement — gestion complète locale |
| Secrétaire | Desktop | Secrétariat — inscriptions, paiements, documents |
| Enseignant | Desktop | Corps enseignant — notes, présences, bulletins |
| Parent | Mobile | Représentants légaux — suivi de l'apprenant |
| Apprenant | Mobile | Élève — consultation de son espace personnel |

---

## 3. DESIGN TOKENS — COULEURS

### Palette principale (bleue azurée)
| Token | Valeur | Usage |
|---|---|---|
| `--syn-accent` | `#4A87CE` | Couleur primaire — boutons, liens actifs, sélections |
| `--syn-accent-hover` | `#2563B8` | État hover sur éléments primaires |
| `--syn-accent-active` | `#1A4FA0` | État pressed/actif |
| `--syn-accent-subtle` | `#EFF4FB` | Fond de badge, fond de sélection légère |
| `--syn-blue-300` | `#7AABDF` | Accent clair, icônes secondaires actives |
| `--syn-blue-700` | `#1A3A6C` | Texte de titres forts sur fond clair (rare) |

### Fonds (mode clair)
| Token | Valeur | Usage |
|---|---|---|
| `--syn-bg-page` | `#F0F4F8` | Fond de page général |
| `--syn-bg-surface` | `#FFFFFF` | Fond de carte, panneau, modal |
| `--syn-bg-sunken` | `#EDF1F7` | Fond enfoncé — header de tableau, input |
| `--syn-bg-glass` | `rgba(255,255,255,0.72)` | Glassmorphism — sidebar, topbar, cartes, toasts uniquement |

### Textes
| Token | Valeur | Usage |
|---|---|---|
| `--syn-text-primary` | `#0F1724` | Corps de texte principal |
| `--syn-text-secondary` | `#3A4A5E` | Texte secondaire, labels |
| `--syn-text-tertiary` | `#6B7A8D` | Métadonnées, placeholders visibles |
| `--syn-text-accent` | `#2563B8` | Liens, texte d'action coloré |
| `--syn-text-inverse` | `#FFFFFF` | Texte sur fond primaire foncé |

### Bordures
| Token | Valeur | Usage |
|---|---|---|
| `--syn-border-default` | `#D8E2ED` | Bordures de tableaux, séparateurs |
| `--syn-border-accent` | `#4A87CE` | Bordure active, onglet sélectionné |
| `--syn-border-focus` | `#4A87CE` | Ring de focus clavier (outline 2px) |

### Couleurs sémantiques (désaturées)
| Statut | Fond | Bordure | Texte/Icône |
|---|---|---|---|
| Succès | `#EDF7F1` | `#A8D5B8` | `#2D7A4F` |
| Erreur | `#FAEAEA` | `#E8AAAA` | `#B44343` |
| Avertissement | `#FEF6E8` | `#F0C878` | `#B5752A` |
| Information | `#EFF4FB` | `#ADC9EB` | `#2563B8` |

### Palette grise (fonds et textes neutres)
`#F7F9FC` → `#EDF1F7` → `#D8E2ED` → `#B8C9DB` → `#8A9BB0` → `#6B7A8D` → `#4A5568` → `#3A4A5E` → `#1E2D42` → `#0F1724`

---

## 4. DESIGN TOKENS — TYPOGRAPHIE

**Police unique : Plus Jakarta Sans** (Google Fonts)
Graisses autorisées : 400 (Regular), 500 (Medium), 600 (SemiBold) — aucune autre.

| Usage | Taille | Graisse | Interligne |
|---|---|---|---|
| Titre de page | 20px | 600 | 1.2 |
| Titre de section | 16px | 600 | 1.3 |
| Label de composant | 13px | 500 | 1.4 |
| Corps de texte | 13px | 400 | 1.6 |
| Texte de tableau | 12px | 400 | 1.5 |
| Caption / métadonnée | 11px | 400 | 1.5 |

**Règle absolue : minimum 13px sur desktop, 14px sur mobile. Jamais en dessous.**
Letterspacing légèrement négatif sur les textes ≥ 16px.

---

## 5. DESIGN TOKENS — ESPACEMENTS ET LAYOUT

Unité de base : **4px**

| Token | Valeur | Usage type |
|---|---|---|
| `--syn-space-1` | 4px | Micro-espacement interne |
| `--syn-space-2` | 8px | Padding compact |
| `--syn-space-3` | 12px | Espacement standard |
| `--syn-space-4` | 16px | Gouttière de grille |
| `--syn-space-5` | 20px | Padding de section |
| `--syn-space-6` | 24px | Padding de carte |
| `--syn-space-8` | 32px | Espacement de section |

**Dimensions de layout :**
- Sidebar : **208px**, fixe gauche, glassmorphism
- Topbar : **52px**, fixe haut, glassmorphism
- Border-radius : 4px (boutons) à 12px max (cartes larges). Jamais de style pill généralisé.

---

## 6. RÈGLES VISUELLES NON NÉGOCIABLES

### Ce qui est OBLIGATOIRE
- **Sidebar verticale fixe à gauche** (208px) — style Notion/Linear, glassmorphism + grain
- **Topbar fixe en haut** (52px) — glassmorphism + grain
- **Grain de texture** sur tous les composants (intensité variable : 0.17 sur boutons primaires, 0.055 sur cartes, 0.028 sur fond page)
- **Glassmorphism** (backdrop-filter + fond semi-transparent) UNIQUEMENT sur : sidebar, topbar, cartes, toasts
- **Icônes Lucide SVG exclusivement** — stroke-width 1.5, taille standard 16px
- **Toasts** positionnés en haut, centrés horizontalement — glassmorphism obligatoire
- **Focus ring** 2px solid `#4A87CE` sur tous les éléments interactifs
- **Densité aérée** : espacements généreux, beaucoup de respiration (style Linear/Vercel)

### Ce qui est INTERDIT
- Dégradés sur les boutons et éléments d'interface (autorisés UNIQUEMENT sous les courbes de graphiques)
- Glassmorphism sur les dropdowns, modales, drawers, inputs, tableaux → surface opaque `--syn-bg-surface`
- Emojis ou icônes ASCII en interface
- Animations spring/élastiques — utiliser linear (150ms) ou cubic-bezier défini (200-350ms)
- Lignes alternées colorées (zebra-striping) dans les tableaux
- Border-radius > 12px sur quelque élément que ce soit
- Plus de 3 graisses typographiques différentes sur un même écran
- Taille de texte < 13px desktop

---

## 7. COMPOSANTS RÉCURRENTS

### Bouton Primaire
Fond `#4A87CE`, texte blanc `#FFFFFF`, grain visible (0.17), border-radius 4px, hauteur 34px (MD) ou 28px (SM).
Hover : fond `#2563B8`. Active : fond `#1A4FA0`. Disabled : opacité 40%.

### Bouton Ghost
Fond transparent, bordure 0.5px `#D8E2ED`, texte `#3A4A5E`, border-radius 4px.
Hover : fond `#EDF1F7`.

### Champ de formulaire
Fond `#EDF1F7`, bordure 0.5px `#D8E2ED`, border-radius 6px, padding 7px 10px, texte 13px.
Focus : bordure `#4A87CE` + outline 2px `#4A87CE`.

### Tableau de données
En-tête : fond `#EDF1F7`, texte 11px/500/`#6B7A8D`, majuscules.
Lignes : fond `#FFFFFF`, bordure basse 0.5px `#EDF1F7`. Pas de zebra-striping.
Actions de ligne : visibles uniquement au survol (hover de la ligne).

### Badge / Tag
Border-radius 4px, texte 11px/500, padding 2px 8px. Couleur selon sémantique.

### Carte (Card)
Fond `--syn-bg-glass` (glassmorphism), bordure 0.5px `#D8E2ED`, border-radius 8px, grain 0.055.

### Toast / Notification
Position : top center (top: 68px). Glassmorphism obligatoire. 4 variantes sémantiques. Auto-dismiss 4s avec barre de progression. Max 3 simultanés.

### Sidebar (Desktop)
208px fixe gauche. Glassmorphism + grain 0.066 (×1.2). Icônes Lucide 14px. Items de navigation : hauteur 32px, border-radius 6px. Actif : fond `#4A87CE` + texte blanc.

---

## 8. NAVIGATION PAR PLATEFORME

### Desktop (Tauri 2) — Personnel d'établissement
```
TOPBAR (52px)
  ← Logo SYNGESCO | Nom établissement | Indicateur sync | Notifications | Profil →

SIDEBAR (208px fixe gauche)
  Tableau de bord
  ─────────────
  Apprenants
  Enseignants
  Classes
  Emplois du temps
  ─────────────
  Évaluations & Notes
  Présences & Absences
  Bulletins
  ─────────────
  Paiements
  Messagerie
  ─────────────
  Paramètres

ZONE CONTENU (flex-1, scroll vertical)
```

### Web (Next.js) — Supervision nationale
```
TOPBAR (52px)
  ← Logo SYNGESCO | Fil d'Ariane | Recherche | Notifications | Profil →

SIDEBAR (208px fixe gauche)
  Tableau de bord
  ─────────────
  Carte scolaire
  Établissements
  ─────────────
  Statistiques
  Inspections
  Décrochage
  ─────────────
  Utilisateurs
  Configuration
  Audit & Logs
  Synchronisation
  Administration
```

### Mobile (React Native) — Parents / Inspecteurs terrain
```
HEADER (fixe haut)
  ← Titre de l'écran | Actions contextuelles →

ZONE CONTENU (scroll vertical)

BOTTOM NAV (fixe bas, 5 onglets max)
  Accueil | Suivi | Bulletins | Paiements | Profil  (Parent)
  Accueil | Inspections | Rapports | Carte | Profil  (Inspecteur)
```

---

## 9. ÉTATS TRANSVERSAUX (sur tous les écrans)

| État | Description visuelle |
|---|---|
| Chargement initial | Skeleton shimmer — blocs gris animés à la place du contenu |
| Liste vide | Icône Lucide centrée + titre + description courte + CTA optionnel |
| Erreur API | Toast erreur en haut + message descriptif dans la zone contenu |
| Offline (Desktop) | Badge "Hors ligne" orange dans la topbar + fonctionnement local maintenu |
| Accès refusé | Page dédiée — icône + message + bouton retour |

---

## 10. CONTEXTE MÉTIER CLÉS

- **Année scolaire** : divisée en 3 trimestres, chacun en 2 séquences d'évaluation (6 séquences/an)
- **Notes** : sur 20, avec coefficients par matière. Calcul automatique des moyennes séquence → trimestre → annuelle
- **INA** : Identifiant National Apprenant — unique, permanent, attribué à l'inscription (ex. CG-01-26-042731-7)
- **QR Code** : présent sur bulletins, reçus de paiement et attestations — vérifiable sur portail public
- **Synchronisation** : Desktop fonctionne 100% offline, synchronisation bidirectionnelle automatique à reconnexion
- **Paiements** : enregistrement d'encaissements physiques uniquement (pas de transaction en ligne), reçus numérotés
- **Devise** : FCFA (Franc CFA), format numérique avec séparateur de milliers
- **Langue** : Français (interface principale), support Lingala et Kituba prévu

---

*SYNGESCO-STITCH-CONTEXT.md — v1.0 — République du Congo, Ministère de l'Enseignement*
*Charte graphique : SYNGESCO Design System v1.0 — Couleur primaire : #4A87CE*
