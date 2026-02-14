# 🎯 FOCUS FLOW - Guide de Personnalisation

## 📋 Pour Chaque Nouveau Client

### Étape 1 : Personnaliser les informations client

Ouvrir `app.js` et modifier la section **ÉTAT GLOBAL** (ligne ~15) :

```javascript
user: {
    name: 'Marie',  // ⬅️ NOM DU CLIENT
    streak: 0,
    totalCompleted: 0,
    points: 0
},
```

### Étape 2 : Personnaliser les projets (ligne ~23)

Remplacer les 5 projets par ceux du client :

```javascript
projects: [
    {
        id: 1,
        name: "Nom du projet 1",           // ⬅️ À CHANGER
        goal: "Objectif du projet",        // ⬅️ À CHANGER
        progress: 25,                      // ⬅️ Progression initiale
        nextAction: "Prochaine action",    // ⬅️ À CHANGER
        impact: "Impact/importance",       // ⬅️ À CHANGER
        revenue: "Potentiel financier",    // ⬅️ À CHANGER
        color: "#6366f1",                 // ⬅️ Couleur (optionnel)
        domain: 'pro'                     // pro, home, health, admin, personal
    },
    // ... répéter pour 5 projets max
],
```

### Étape 3 : Personnaliser les routines (ligne ~60)

Adapter les routines matin/soir selon les besoins du client :

```javascript
routines: {
    morning: [
        { id: 'm1', text: '🧘 Routine matinale 1', completed: false },
        { id: 'm2', text: '💧 Routine matinale 2', completed: false },
        // ... 3-5 actions max recommandé
    ],
    evening: [
        { id: 'e1', text: '✅ Routine soir 1', completed: false },
        { id: 'e2', text: '📱 Routine soir 2', completed: false },
        // ... 3-5 actions max recommandé
    ]
},
```

### Étape 4 : Ajouter des tâches par domaine (ligne ~75)

```javascript
tasks: {
    home: [
        { id: 'h1', text: 'Tâche maison', domain: 'home', completed: false }
    ],
    health: [
        { id: 's1', text: 'Tâche santé', domain: 'health', completed: false }
    ],
    admin: [
        { id: 'a1', text: 'Tâche admin', domain: 'admin', completed: false }
    ],
    personal: [
        { id: 'p1', text: 'Tâche perso', domain: 'personal', completed: false }
    ]
},
```

### Étape 5 : Personnaliser les messages motivationnels (ligne ~106)

Ajouter des messages spécifiques au client :

```javascript
const MOTIVATION_MESSAGES = [
    {
        title: "🎯 Message personnalisé 1",
        sub: "Sous-titre motivant"
    },
    {
        title: "💰 Message personnalisé 2",
        sub: "Rappel des enjeux"
    },
    // ... 5-7 messages variés
];
```

### Étape 6 : Personnaliser le titre et les couleurs

Dans `index.html` (ligne ~11) :

```html
<title>Focus Flow - Prénom du Client</title>
<meta name="theme-color" content="#6366f1"> <!-- Couleur principale -->
```

Dans `manifest.json` (ligne ~2) :

```json
"name": "Focus Flow - Prénom du Client",
"short_name": "Focus Flow",
```

---

## 🎨 PERSONNALISATION AVANCÉE

### Changer les couleurs de l'app

Dans `index.html`, section `:root` (ligne ~25) :

```css
:root {
    --primary: #6366f1;        /* Couleur principale */
    --secondary: #ec4899;      /* Couleur secondaire */
    --success: #10b981;        /* Couleur succès */
    --warning: #f59e0b;        /* Couleur attention */
    --danger: #ef4444;         /* Couleur danger */
    
    /* Arrière-plans */
    --bg-primary: #0f0f23;     /* Fond principal (sombre) */
    --bg-secondary: #1a1a35;   /* Fond secondaire */
}
```

**Palettes suggérées :**
- **Énergique** : `--primary: #ff6b6b; --secondary: #4ecdc4;`
- **Apaisant** : `--primary: #6c5ce7; --secondary: #a29bfe;`
- **Nature** : `--primary: #00b894; --secondary: #00cec9;`
- **Coucher de soleil** : `--primary: #fd79a8; --secondary: #fdcb6e;`

### Changer l'icône de l'app

Remplacer l'emoji 🎯 dans :
- `index.html` ligne ~14 : `<text y='.9em' font-size='90'>🎯</text>`
- `manifest.json` ligne ~13 : même chose
- `index.html` ligne ~310 (logo header)

**Emojis suggérés** : 🎯 🚀 ⚡ 💡 🔥 ⭐ 🎨 🌟

---

## 💾 SAUVEGARDE DES DONNÉES

L'application sauvegarde automatiquement :
- Progression des projets
- Tâches complétées
- Routines du jour
- Idées capturées
- Points et streak

**Localisation** : `localStorage` du navigateur (automatique)

**Réinitialiser** : Ouvrir Console navigateur → `localStorage.clear()`

---

## 🚀 DÉPLOIEMENT POUR CLIENT

### Option 1 : GitHub Pages (GRATUIT)

1. Créer un nouveau repository GitHub
2. Nom : `client-prenom-focus-flow`
3. Upload tous les fichiers (index.html, app.js, sw.js, manifest.json)
4. Settings → Pages → Source : main branch
5. URL générée : `https://tonnom.github.io/client-prenom-focus-flow`

**Envoyer au client** :
- Le lien URL
- Instructions : "Ouvre dans Chrome/Safari → Partager → Ajouter à l'écran d'accueil"

### Option 2 : Netlify Drop (GRATUIT)

1. Aller sur netlify.com
2. Drag & drop le dossier complet
3. URL générée : `https://random-name.netlify.app`
4. (Optionnel) Personnaliser l'URL

### Option 3 : Vercel (GRATUIT)

1. Créer compte Vercel
2. Import project → Upload dossier
3. Deploy
4. URL : `https://nom-du-projet.vercel.app`

---

## ✅ CHECKLIST AVANT ENVOI CLIENT

- [ ] Nom du client personnalisé
- [ ] 5 projets configurés avec vrais objectifs
- [ ] Routines matin/soir adaptées
- [ ] Messages motivationnels pertinents
- [ ] Tâches de départ ajoutées
- [ ] Couleurs/thème choisi
- [ ] Test sur mobile (micro fonctionne)
- [ ] Test "Ajouter à l'écran d'accueil"
- [ ] URL courte et professionnelle

---

## 🎓 FONCTIONNALITÉS POUR LE CLIENT

**À expliquer au client :**

1. **Bouton micro 🎤** : Capture vocale d'idées avec analyse IA
2. **4 onglets** : Projets, Routines, Tâches, Idées
3. **Gamification** : Points, streak, célébrations
4. **Hors ligne** : Fonctionne sans internet
5. **Sauvegardes auto** : Rien ne se perd

**Support client :**
- Si problème micro : vérifier permissions navigateur
- Si données perdues : vérifier localStorage pas effacé
- Si app lente : vider cache navigateur

---

## 💰 TARIFICATION SUGGÉRÉE

**Formule de base** : 149€
- App personnalisée
- 5 projets configurés
- Support 1 mois

**Formule premium** : 249€
- App personnalisée
- Session d'onboarding 1h
- 3 mois de mises à jour
- Support prioritaire

**Abonnement** : 29€/mois
- Mises à jour continues
- Ajout de fonctionnalités
- Support illimité

---

## 📞 QUESTIONS FRÉQUENTES

**Q : L'app nécessite-t-elle une connexion internet ?**
R : Non, elle fonctionne hors ligne après première ouverture.

**Q : Les données sont-elles synchronisées entre appareils ?**
R : Non dans cette version. Chaque appareil = données locales.

**Q : Peut-on changer les projets après déploiement ?**
R : Oui, le client peut les modifier dans l'app (fonctionnalité à ajouter) ou vous contactez pour mise à jour.

**Q : Est-ce compatible iPhone et Android ?**
R : Oui, navigateurs modernes (Chrome, Safari, Edge, Firefox).

---

Bon business ! 🚀
