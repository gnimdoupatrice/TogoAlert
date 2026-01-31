# KARAALERT - Spécifications Design & Prompts IA

## 🎨 DIRECTION ARTISTIQUE GLOBALE

### Concept Design : **"Civic Tech Moderne & Accessible"**

**Tonalité** : Professionnelle, rassurante, moderne avec une touche locale togolaise

**Caractéristiques visuelles** :
- Design épuré avec des touches de couleurs vives (vert émeraude, bleu océan, orange mandarine)
- Typographie claire et lisible (support multilingue FR/Tem/Kabyè)
- Icônes illustratives humanisées (style flat illustration)
- Micro-animations fluides pour guider l'utilisateur
- Interface responsive-first (mobile > tablette > desktop)

---

## 🎯 SYSTÈME DE DESIGN

### Palette de Couleurs

```css
:root {
  /* Couleurs primaires */
  --primary-green: #00A86B;      /* Vert émeraude - Action positive */
  --primary-blue: #0077BE;       /* Bleu océan - Navigation */
  --primary-orange: #FF6B35;     /* Orange mandarine - Alertes */
  
  /* Couleurs secondaires */
  --secondary-teal: #20B2AA;     /* Turquoise */
  --secondary-gold: #FFB800;     /* Or togolais */
  --secondary-coral: #FF7F7F;    /* Corail doux */
  
  /* États des signalements */
  --status-pending: #FFB800;     /* En attente - Jaune */
  --status-progress: #0077BE;    /* En cours - Bleu */
  --status-resolved: #00A86B;    /* Résolu - Vert */
  --status-rejected: #E63946;    /* Rejeté - Rouge */
  
  /* Neutres */
  --neutral-900: #1A1A2E;        /* Texte principal */
  --neutral-700: #4A4A5E;        /* Texte secondaire */
  --neutral-500: #8E8E9E;        /* Texte désactivé */
  --neutral-300: #D4D4DC;        /* Bordures */
  --neutral-100: #F5F5F7;        /* Fond clair */
  --neutral-50: #FAFAFA;         /* Fond ultra-clair */
  --white: #FFFFFF;
  
  /* Gradients */
  --gradient-hero: linear-gradient(135deg, #0077BE 0%, #00A86B 100%);
  --gradient-card: linear-gradient(160deg, #FFFFFF 0%, #F5F5F7 100%);
  --gradient-success: linear-gradient(135deg, #00A86B 0%, #20B2AA 100%);
  
  /* Ombres */
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.08);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.12);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.16);
  --shadow-xl: 0 16px 48px rgba(0, 0, 0, 0.20);
  
  /* Rayons de bordure */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-full: 9999px;
  
  /* Espacements */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-24: 96px;
}
```

### Typographie

```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Fraunces:wght@600;700&display=swap');

:root {
  /* Famille de polices */
  --font-primary: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  --font-display: 'Fraunces', Georgia, serif;
  
  /* Tailles de police */
  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.125rem;   /* 18px */
  --text-xl: 1.25rem;    /* 20px */
  --text-2xl: 1.5rem;    /* 24px */
  --text-3xl: 1.875rem;  /* 30px */
  --text-4xl: 2.25rem;   /* 36px */
  --text-5xl: 3rem;      /* 48px */
  --text-6xl: 3.75rem;   /* 60px */
  
  /* Hauteurs de ligne */
  --leading-tight: 1.2;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
  
  /* Poids de police */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  --font-extrabold: 800;
}
```

---

## 📱 STRUCTURE DES INTERFACES

### 1. INTERFACE PUBLIQUE (Landing Page)

#### Hero Section
```
┌─────────────────────────────────────────────┐
│  NAVBAR (transparent overlay)               │
│  Logo KARAALERT | Accueil | À propos |      │
│  Signalements | FAQ | [Connexion] [S'inscrire]│
├─────────────────────────────────────────────┤
│                                             │
│         [GRADIENT BACKGROUND]               │
│                                             │
│   🏙️ Illustration ville Kara (SVG animé)   │
│                                             │
│   RECEVEZ DES ALERTES                       │
│   GRÂCE À UN OUTIL                          │
│   SÛRE ET SÉCURISÉ                          │
│                                             │
│   Votre voix compte. Signalez, suivez,      │
│   participez à l'amélioration de Kara.      │
│                                             │
│   [📍 Signaler un problème]                 │
│   [📊 Voir les signalements]                │
│                                             │
│   ↓ Scroll pour découvrir                   │
└─────────────────────────────────────────────┘
```

#### Section Fonctionnalités (3 cartes)
```
┌───────────┐  ┌───────────┐  ┌───────────┐
│ 📍        │  │ 🔔        │  │ 📊        │
│ Pour les  │  │Recrutement│  │   Suivi   │
│profession-│  │    et     │  │     et    │
│   nels    │  │décisionnai│  │statistique│
│           │  │    res    │  │           │
│ Signalez  │  │ Recevez   │  │ Consultez │
│ rapidement│  │ alertes en │  │ l'état de │
│ incidents │  │ temps réel│  │   votre   │
│           │  │           │  │signalement│
│ [En savoir│  │ [En savoir│  │ [En savoir│
│   plus]   │  │   plus]   │  │   plus]   │
└───────────┘  └───────────┘  └───────────┘
```

#### Section Témoignages & Stats
```
┌─────────────────────────────────────────────┐
│  Quelques mots sur HUMUNDUS                 │
│                                             │
│  ┌────────┐  ┌────────┐  ┌────────┐       │
│  │  2017  │  │ 538 077│  │  +200  │       │
│  │ Création│ │Utilisateurs│Partenaires│     │
│  └────────┘  └────────┘  └────────┘       │
│                                             │
│  ┌────────┐                                │
│  │ +350000│                                │
│  │Signale-│                                │
│  │  ments │                                │
│  └────────┘                                │
└─────────────────────────────────────────────┘
```

#### Section Partenaires (Logos grid)
```
┌─────────────────────────────────────────────┐
│  Ils utilisent nos solutions                │
│                                             │
│  [Logo1] [Logo2] [Logo3] [Logo4]           │
│  [Logo5] [Logo6] [Logo7] [Logo8]           │
│  [Logo9] [Logo10] [Logo11] [Logo12]        │
└─────────────────────────────────────────────┘
```

#### Footer
```
┌─────────────────────────────────────────────┐
│  KARAALERT | Une initiative citoyenne      │
│                                             │
│  Liens rapides    Légal        Contact     │
│  • Accueil       • CGU          📧 Email   │
│  • Signaler      • Confidentialité 📞 Tel  │
│  • FAQ           • Cookies      📍 Adresse │
│                                             │
│  © 2026 KARAALERT - Tous droits réservés   │
└─────────────────────────────────────────────┘
```

---

### 2. ESPACE CITOYEN (Dashboard)

#### Layout Principal
```
┌─────────────────────────────────────────────┐
│  [☰] KARAALERT    [🔔3] [👤 Jean K.] [⚙️]  │
├──────┬──────────────────────────────────────┤
│      │                                      │
│ 🏠   │  Bonjour Jean ! 👋                   │
│Accueil│                                      │
│      │  Vous avez 3 signalements en cours   │
│ 📍   │                                      │
│Nouveau│  ┌─────────────────┐               │
│Signal-│  │  STATISTIQUES   │               │
│ement │  │  • 12 signalements│               │
│      │  │  • 8 résolus     │               │
│ 📊   │  │  • 3 en cours    │               │
│  Mes  │  │  • 1 en attente  │               │
│Signal.│  └─────────────────┘               │
│      │                                      │
│ 🔔   │  MES DERNIERS SIGNALEMENTS           │
│Notif. │  ┌────────────────────────────┐    │
│      │  │ [📷] Nid de poule Rue...  │    │
│ ⚙️   │  │ Statut: 🔵 En cours       │    │
│Profil │  │ Date: 28 Jan 2026         │    │
│      │  └────────────────────────────┘    │
│      │                                      │
│      │  ┌────────────────────────────┐    │
│      │  │ [📷] Éclairage défectueux  │    │
│      │  │ Statut: ✅ Résolu          │    │
│      │  │ Date: 15 Jan 2026         │    │
│      │  └────────────────────────────┘    │
└──────┴──────────────────────────────────────┘
```

#### Page Nouveau Signalement
```
┌─────────────────────────────────────────────┐
│  ← Retour        NOUVEAU SIGNALEMENT        │
├─────────────────────────────────────────────┤
│                                             │
│  Type de problème *                         │
│  [▼ Sélectionner une catégorie]            │
│                                             │
│  Titre du signalement *                     │
│  [________________________]                 │
│                                             │
│  Description détaillée *                    │
│  [_________________________________]       │
│  [_________________________________]       │
│  [_________________________________]       │
│                                             │
│  📍 Localisation                            │
│  [____________________] [📍 Ma position]   │
│                                             │
│  📷 Photos (optionnel)                      │
│  [+] Ajouter jusqu'à 3 photos              │
│                                             │
│  Anonymat                                   │
│  ☐ Signaler de manière anonyme             │
│                                             │
│  [Annuler]              [✓ Envoyer]        │
│                                             │
└─────────────────────────────────────────────┘
```

---

### 3. ESPACE ADMINISTRATION (Style ki-admin moderne)

#### Dashboard Admin
```
┌─────────────────────────────────────────────┐
│  Ki-ADMIN  [🔍 Rechercher...]  [🇫🇷] [⚙️] [🔔] [👤]│
├──────┬──────────────────────────────────────┤
│      │                                      │
│DASHBO│  TABLEAU DE BORD                     │
│ ARD  │                                      │
│━━━━━│  ┌────────┐ ┌────────┐ ┌────────┐  │
│      │  │   42   │ │   18   │ │   24   │  │
│ Apps │  │Nouveaux│ │En cours│ │Résolus │  │
│      │  │aujourd.│ │        │ │ (7j)   │  │
│Widget│  └────────┘ └────────┘ └────────┘  │
│      │                                      │
│COMPON│  GRAPHIQUE D'ACTIVITÉ                │
│ ENTS │  [Graphique ligne temps réel]       │
│      │                                      │
│UI Kit│  DERNIERS SIGNALEMENTS               │
│      │  ┌─────────────────────────────┐   │
│Icons │  │ 🔴 #SK001 | Nid poule | ...│   │
│      │  │ 🟡 #SK002 | Éclairage | ...│   │
│TABLE │  │ 🟢 #SK003 | Ordures | ...  │   │
│& FORM│  └─────────────────────────────┘   │
│      │                                      │
│Table │  CARTE INTERACTIVE                   │
│      │  [Carte Kara avec marqueurs]        │
│Advanced│                                     │
│      │                                      │
│Forms │                                      │
└──────┴──────────────────────────────────────┘
```

#### Page Gestion Signalements (Advanced Table)
```
┌─────────────────────────────────────────────┐
│  GESTION DES SIGNALEMENTS                   │
├─────────────────────────────────────────────┤
│  [Filtres: ▼Statut ▼Catégorie ▼Quartier]  │
│  [🔍 Rechercher...]              [+ Export]│
│                                             │
│  ┌─────────────────────────────────────┐  │
│  │ ID │Cat.│Titre│Date│Statut│Actions││  │
│  ├────┼────┼─────┼────┼──────┼───────┤│  │
│  │001 │🚧 │Nid..│28/1│🔵 En │[👁][✎]││  │
│  │002 │💡 │Écla.│27/1│✅ Rés│[👁][✎]││  │
│  │003 │🗑️ │Ordu.│26/1│🟡 Att│[👁][✎]││  │
│  │004 │🚰 │Eau. │25/1│🔵 En │[👁][✎]││  │
│  └─────────────────────────────────────┘  │
│                                             │
│  Affichage 1-10 sur 234   [◄] 1 2 3 [►]   │
└─────────────────────────────────────────────┘
```

#### Page Détails Signalement
```
┌─────────────────────────────────────────────┐
│  ← Retour    SIGNALEMENT #SK001             │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────────────┐  ┌─────────────────┐│
│  │  INFORMATIONS    │  │  ACTIONS RAPIDES││
│  │                  │  │                 ││
│  │  Titre: Nid...   │  │  [Attribuer]    ││
│  │  Cat: Voirie     │  │  [En cours]     ││
│  │  Date: 28/1/26   │  │  [Résoudre]     ││
│  │  Citoyen: J.K.   │  │  [Rejeter]      ││
│  │  Quartier: Djida │  │                 ││
│  │  Priorité: 🔴Haute│  └─────────────────┘│
│  └──────────────────┘                      │
│                                             │
│  DESCRIPTION                                │
│  Grand nid de poule devant l'école...      │
│                                             │
│  PHOTOS                                     │
│  [📷 Photo1] [📷 Photo2]                   │
│                                             │
│  LOCALISATION                               │
│  [🗺️ Carte interactive]                    │
│                                             │
│  HISTORIQUE DES ACTIONS                     │
│  • 28/1 09:00 - Signalement créé           │
│  • 28/1 10:15 - Attribué à Service Voirie │
│  • 28/1 14:30 - Statut: En cours           │
│                                             │
│  COMMENTAIRES INTERNES                      │
│  [Ajouter un commentaire...]               │
│                                             │
└─────────────────────────────────────────────┘
```

#### Page Statistiques & Analytics
```
┌─────────────────────────────────────────────┐
│  STATISTIQUES & ANALYSES                    │
├─────────────────────────────────────────────┤
│  [📅 Période: 7 derniers jours ▼]          │
│                                             │
│  INDICATEURS CLÉS                           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐      │
│  │Total: 156│ │Taux rés:│ │Délai moy│      │
│  │signalements│ │  73%  │ │ 3.2 jrs │      │
│  │  +23%    │ │  +5%   │ │  -0.8j  │      │
│  └─────────┘ └─────────┘ └─────────┘      │
│                                             │
│  RÉPARTITION PAR CATÉGORIE                  │
│  [Graphique donut interactif]              │
│  🚧 Voirie: 45%                             │
│  💡 Éclairage: 23%                          │
│  🗑️ Déchets: 18%                            │
│  🚰 Eau: 14%                                │
│                                             │
│  TENDANCES (30 jours)                       │
│  [Graphique courbe évolution]              │
│                                             │
│  TOP QUARTIERS SIGNALEURS                   │
│  1. Djida (34 signalements)                │
│  2. Tomdè (28 signalements)                │
│  3. Tchitchao (19 signalements)            │
│                                             │
│  PERFORMANCE PAR SERVICE                    │
│  [Tableau performance services]            │
│                                             │
└─────────────────────────────────────────────┘
```

#### Page Utilisateurs
```
┌─────────────────────────────────────────────┐
│  GESTION DES UTILISATEURS                   │
├─────────────────────────────────────────────┤
│  [🔍 Rechercher...]    [Filtres] [+ Nouveau]│
│                                             │
│  ┌─────────────────────────────────────┐  │
│  │Avatar│Nom│Email│Rôle│Statut│Actions││  │
│  ├──────┼───┼─────┼────┼──────┼───────┤│  │
│  │ JK   │J.K│j.k@.│Cit.│Actif │[👁][✎]││  │
│  │ AM   │A.M│a.m@.│Adm │Actif │[👁][✎]││  │
│  │ SD   │S.D│s.d@.│Mod.│Inact.│[👁][✎]││  │
│  └─────────────────────────────────────┘  │
│                                             │
│  RÔLES ET PERMISSIONS                       │
│  • Citoyen: Créer signalements             │
│  • Modérateur: Gérer signalements          │
│  • Administrateur: Accès complet           │
│                                             │
└─────────────────────────────────────────────┘
```

#### Page Annonces
```
┌─────────────────────────────────────────────┐
│  GESTION DES ANNONCES                       │
├─────────────────────────────────────────────┤
│  [+ Nouvelle annonce]                       │
│                                             │
│  ANNONCES ACTIVES                           │
│  ┌─────────────────────────────────────┐  │
│  │ 📢 Coupure d'eau programmée          │  │
│  │ Date: 2 Février 2026                 │  │
│  │ Quartiers: Djida, Tomdè              │  │
│  │ [✎ Modifier] [🗑️ Supprimer]         │  │
│  └─────────────────────────────────────┘  │
│                                             │
│  ┌─────────────────────────────────────┐  │
│  │ 🚧 Travaux Rue Principale             │  │
│  │ Date: 5-10 Février 2026              │  │
│  │ Impact: Circulation limitée          │  │
│  │ [✎ Modifier] [🗑️ Supprimer]         │  │
│  └─────────────────────────────────────┘  │
│                                             │
│  BROUILLONS                                 │
│  (Annonces non publiées)                   │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 🎬 ANIMATIONS & MICRO-INTERACTIONS

### Animations Page d'Accueil
```css
/* Hero Section */
.hero-title {
  animation: fadeInUp 0.8s ease-out;
}

.hero-subtitle {
  animation: fadeInUp 1s ease-out 0.2s both;
}

.hero-buttons {
  animation: fadeInUp 1.2s ease-out 0.4s both;
}

/* Illustration animée */
.illustration-building {
  animation: float 6s ease-in-out infinite;
}

.illustration-person {
  animation: wave 2s ease-in-out infinite;
}

/* Cards fonctionnalités */
.feature-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
}

/* Scroll reveal pour sections */
.section {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.6s ease-out;
}

.section.visible {
  opacity: 1;
  transform: translateY(0);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

@keyframes wave {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(5deg); }
  75% { transform: rotate(-5deg); }
}
```

### Micro-interactions Dashboard
```css
/* Boutons */
.btn {
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
}

.btn::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transform: translate(-50%, -50%);
  transition: width 0.6s, height 0.6s;
}

.btn:active::before {
  width: 300px;
  height: 300px;
}

/* Cards signalements */
.signal-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}

.signal-card:hover {
  transform: scale(1.02);
  box-shadow: var(--shadow-lg);
}

/* Badge statut animé */
.status-badge {
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

/* Loading spinner */
.spinner {
  animation: rotate 1s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
```

---

## 📦 COMPOSANTS RÉUTILISABLES

### Button Component
```html
<!-- Bouton primaire -->
<button class="btn btn-primary">
  <span class="btn-icon">📍</span>
  <span class="btn-text">Signaler</span>
</button>

<!-- Bouton secondaire -->
<button class="btn btn-secondary">
  <span class="btn-text">Annuler</span>
</button>

<!-- Bouton outline -->
<button class="btn btn-outline">
  <span class="btn-text">En savoir plus</span>
</button>
```

### Card Component
```html
<div class="card card-hover">
  <div class="card-header">
    <span class="card-icon">📍</span>
    <span class="card-badge badge-pending">En attente</span>
  </div>
  <div class="card-body">
    <h3 class="card-title">Nid de poule Rue Principale</h3>
    <p class="card-description">
      Grand nid de poule devant l'école primaire...
    </p>
    <div class="card-meta">
      <span class="meta-item">
        <span class="meta-icon">📅</span>
        <span class="meta-text">28 Jan 2026</span>
      </span>
      <span class="meta-item">
        <span class="meta-icon">📍</span>
        <span class="meta-text">Quartier Djida</span>
      </span>
    </div>
  </div>
  <div class="card-footer">
    <button class="btn btn-sm btn-ghost">Voir détails</button>
  </div>
</div>
```

### Status Badge
```html
<span class="badge badge-pending">🟡 En attente</span>
<span class="badge badge-progress">🔵 En cours</span>
<span class="badge badge-resolved">✅ Résolu</span>
<span class="badge badge-rejected">🔴 Rejeté</span>
```

### Input Field
```html
<div class="form-group">
  <label class="form-label" for="title">
    Titre du signalement *
  </label>
  <input 
    type="text" 
    id="title" 
    class="form-input"
    placeholder="Ex: Nid de poule Rue..."
    required
  />
  <span class="form-hint">Minimum 10 caractères</span>
</div>
```

### Select Dropdown
```html
<div class="form-group">
  <label class="form-label" for="category">
    Catégorie *
  </label>
  <select id="category" class="form-select">
    <option value="">Sélectionner...</option>
    <option value="voirie">🚧 Voirie</option>
    <option value="eclairage">💡 Éclairage public</option>
    <option value="dechets">🗑️ Gestion déchets</option>
    <option value="eau">🚰 Eau</option>
    <option value="assainissement">🚿 Assainissement</option>
    <option value="autre">📝 Autre</option>
  </select>
</div>
```

### Notification Toast
```html
<div class="toast toast-success">
  <div class="toast-icon">✅</div>
  <div class="toast-content">
    <div class="toast-title">Signalement envoyé !</div>
    <div class="toast-message">
      Votre signalement a été transmis aux services compétents.
    </div>
  </div>
  <button class="toast-close">×</button>
</div>
```

### Modal
```html
<div class="modal" id="modal-confirm">
  <div class="modal-overlay"></div>
  <div class="modal-content">
    <div class="modal-header">
      <h2 class="modal-title">Confirmer l'action</h2>
      <button class="modal-close">×</button>
    </div>
    <div class="modal-body">
      <p>Êtes-vous sûr de vouloir marquer ce signalement comme résolu ?</p>
    </div>
    <div class="modal-footer">
      <button class="btn btn-secondary">Annuler</button>
      <button class="btn btn-primary">Confirmer</button>
    </div>
  </div>
</div>
```

---

## 📱 RESPONSIVE DESIGN

### Breakpoints
```css
:root {
  --breakpoint-xs: 0px;       /* Mobile small */
  --breakpoint-sm: 640px;     /* Mobile */
  --breakpoint-md: 768px;     /* Tablet */
  --breakpoint-lg: 1024px;    /* Desktop */
  --breakpoint-xl: 1280px;    /* Large desktop */
  --breakpoint-2xl: 1536px;   /* Extra large */
}
```

### Mobile-First Approach
```css
/* Mobile par défaut */
.container {
  padding: var(--space-4);
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-4);
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: var(--space-6);
  }
  
  .grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-6);
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: var(--space-8);
  }
  
  .grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-8);
  }
}
```

---

## 🎨 ICONOGRAPHIE

### Style d'Icônes Recommandé
- **Bibliothèque** : Lucide Icons (ligne épurée)
- **Alternative** : Heroicons, Phosphor Icons
- **Style** : Outline (contour) pour interface principale, Solid pour états actifs
- **Taille** : 20px (petit), 24px (standard), 32px (large)

### Icônes Principales
```
📍 map-pin         → Localisation
📊 bar-chart       → Statistiques
🔔 bell            → Notifications
👤 user            → Profil
⚙️ settings        → Paramètres
🏠 home            → Accueil
✓ check            → Validation
× x                → Fermer
+ plus             → Ajouter
🔍 search          → Recherche
📷 camera          → Photo
🗑️ trash           → Supprimer
✎ edit             → Modifier
👁 eye             → Voir
⬇ download         → Télécharger
🚧 construction    → Voirie
💡 lightbulb       → Éclairage
🗑️ trash-2         → Déchets
🚰 droplet         → Eau
```

---

## 🔐 SÉCURITÉ & AUTHENTIFICATION

### Page Connexion
```
┌─────────────────────────────────────────────┐
│                                             │
│              [Logo KARAALERT]               │
│                                             │
│           CONNEXION À VOTRE ESPACE          │
│                                             │
│  Email ou téléphone                         │
│  [_____________________________]           │
│                                             │
│  Mot de passe                               │
│  [_____________________________] [👁]       │
│                                             │
│  ☐ Se souvenir de moi                       │
│                                             │
│  [Connexion]                                │
│                                             │
│  Mot de passe oublié ?                      │
│                                             │
│  ────────── ou ──────────                   │
│                                             │
│  [Google] [Facebook]                        │
│                                             │
│  Pas encore de compte ? S'inscrire          │
│                                             │
└─────────────────────────────────────────────┘
```

### Page Inscription
```
┌─────────────────────────────────────────────┐
│              CRÉER UN COMPTE                │
├─────────────────────────────────────────────┤
│  Prénom                                     │
│  [_____________________________]           │
│                                             │
│  Nom                                        │
│  [_____________________________]           │
│                                             │
│  Email                                      │
│  [_____________________________]           │
│                                             │
│  Téléphone (optionnel)                      │
│  [_____________________________]           │
│                                             │
│  Mot de passe                               │
│  [_____________________________] [👁]       │
│  • 8 caractères minimum                     │
│  • 1 majuscule, 1 chiffre                   │
│                                             │
│  Quartier de résidence                      │
│  [▼ Sélectionner votre quartier]           │
│                                             │
│  ☑ J'accepte les CGU et la politique de    │
│     confidentialité                         │
│                                             │
│  [Créer mon compte]                         │
│                                             │
│  Déjà inscrit ? Se connecter                │
└─────────────────────────────────────────────┘
```

---

## 🗺️ INTÉGRATION CARTOGRAPHIQUE

### Librairies Recommandées
- **Leaflet.js** (open-source, léger)
- **Mapbox GL JS** (moderne, performant)
- **OpenStreetMap** (données gratuites)

### Fonctionnalités Carte
```javascript
// Carte interactive avec marqueurs
const map = L.map('map').setView([9.5511, 1.1910], 13); // Kara coordinates

// Marqueurs par statut
const markers = {
  pending: L.icon({ iconUrl: 'marker-yellow.svg' }),
  progress: L.icon({ iconUrl: 'marker-blue.svg' }),
  resolved: L.icon({ iconUrl: 'marker-green.svg' })
};

// Clustering pour performance
const markerCluster = L.markerClusterGroup();

// Popup personnalisé
marker.bindPopup(`
  <div class="map-popup">
    <h4>${signal.title}</h4>
    <span class="badge badge-${signal.status}">${signal.statusLabel}</span>
    <p>${signal.description}</p>
    <a href="/signal/${signal.id}">Voir détails</a>
  </div>
`);
```

---

## 📊 VISUALISATION DONNÉES (Charts)

### Librairie Recommandée
- **Chart.js** (simple, élégant)
- **Apache ECharts** (avancé, interactif)

### Types de Graphiques
```javascript
// Graphique d'évolution temporelle
const lineChart = {
  type: 'line',
  data: {
    labels: ['Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam', 'Dim'],
    datasets: [{
      label: 'Signalements',
      data: [12, 19, 15, 25, 22, 30, 28],
      borderColor: '#0077BE',
      tension: 0.4
    }]
  }
};

// Graphique répartition catégories
const donutChart = {
  type: 'doughnut',
  data: {
    labels: ['Voirie', 'Éclairage', 'Déchets', 'Eau'],
    datasets: [{
      data: [45, 23, 18, 14],
      backgroundColor: ['#FF6B35', '#FFB800', '#00A86B', '#0077BE']
    }]
  }
};

// Graphique à barres comparatif
const barChart = {
  type: 'bar',
  data: {
    labels: ['Djida', 'Tomdè', 'Tchitchao', 'Kpéré'],
    datasets: [{
      label: 'Signalements',
      data: [34, 28, 19, 15],
      backgroundColor: '#0077BE'
    }]
  }
};
```

---

## 🌐 SUPPORT MULTILINGUE

### Langues Supportées
1. **Français** (principal)
2. **Tem** (langue locale Kara)
3. **Kabyè** (langue locale Nord Togo)

### Structure i18n
```javascript
const translations = {
  fr: {
    nav: {
      home: 'Accueil',
      report: 'Signaler',
      about: 'À propos'
    },
    hero: {
      title: 'Recevez des alertes grâce à un outil sûr et sécurisé',
      subtitle: 'Votre voix compte. Signalez, suivez, participez.'
    }
  },
  tem: {
    nav: {
      home: 'Somiizi',
      report: 'Kaɖɛ',
      about: 'Ɖaɖam'
    },
    hero: {
      title: '[Traduction Tem du titre]',
      subtitle: '[Traduction Tem du sous-titre]'
    }
  }
};
```

---

## 🚀 PERFORMANCE & OPTIMISATION

### Best Practices
```html
<!-- Lazy loading images -->
<img 
  src="placeholder.jpg" 
  data-src="real-image.jpg" 
  loading="lazy"
  alt="Description"
/>

<!-- Preload critical assets -->
<link rel="preload" href="fonts/jakarta-sans.woff2" as="font" type="font/woff2" crossorigin>

<!-- Defer non-critical JS -->
<script src="analytics.js" defer></script>

<!-- Resource hints -->
<link rel="dns-prefetch" href="https://api.karaalert.tg">
<link rel="preconnect" href="https://api.karaalert.tg">
```

### Métriques Cibles
- **FCP** (First Contentful Paint) : < 1.8s
- **LCP** (Largest Contentful Paint) : < 2.5s
- **CLS** (Cumulative Layout Shift) : < 0.1
- **TTI** (Time to Interactive) : < 3.8s

---