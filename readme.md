# Site Web - Fayçal Harti, Psychologue Clinicien

## 📋 Description

Site web professionnel one-page pour **Fayçal Harti**, Psychologue Clinicien et Psychothérapeute basé à Casablanca. Le site présente son parcours académique, son approche thérapeutique et ses domaines d'intervention.

---

## 🚀 Installation

### Option 1 : Utilisation directe
1. Télécharger le fichier `index.html`
2. Double-cliquer pour l'ouvrir dans votre navigateur

### Option 2 : Hébergement web
1. Renommer le fichier en `index.html`
2. Uploader sur votre hébergeur (OVH, o2switch, Hostinger, etc.)
3. Ou utiliser un service gratuit : GitHub Pages, Netlify, Vercel

---

## 📁 Structure du site

```
faysal-harti-website/
│
├── index.html          # Fichier principal (tout-en-un)
├── README.md           # Ce fichier
│
└── assets/             # (Optionnel) Pour ajouter des images
    └── photo-profil.jpg
```

---

## 🎨 Sections du site

| Section | Description |
|---------|-------------|
| **Hero** | Présentation principale avec nom, titre et boutons d'action |
| **Points forts** | 3 cartes : Praticien-Chercheur, Approche Humaine, Méthodes Validées |
| **Approche** | Evidence-Based Practice et Thérapie Orientée Solutions |
| **Spécialités** | Enfants/Ados, Guidance Parentale, Développement, Adultes |
| **Parcours** | Formation académique et publications scientifiques |
| **FAQ** | Questions fréquentes avec accordéon interactif |
| **Contact** | Coordonnées et formulaire de contact |

---

## ✏️ Personnalisations à effectuer

### Informations de contact
Rechercher et remplacer dans le fichier :

```
+212 6 00 00 00 00        → Numéro de téléphone réel
contact@faysalharti.ma    → Adresse email réelle
```

### Photo de profil
Pour remplacer les initiales "FH" par une vraie photo :

1. Trouver la section `.hero-avatar` dans le HTML
2. Remplacer le bloc par :
```html
<div class="hero-avatar">
    <img src="photo-profil.jpg" alt="Fayçal Harti" style="width:100%;height:100%;object-fit:cover;border-radius:50%;">
</div>
```

### Couleurs
Les couleurs principales sont définies dans `:root` au début du CSS :

```css
--teal-700: #0f766e;   /* Couleur principale */
--teal-800: #115e59;   /* Couleur foncée */
--stone-800: #292524;  /* Texte principal */
```

---

## 📱 Responsive Design

Le site est entièrement responsive :
- ✅ Desktop (1024px+)
- ✅ Tablette (768px - 1024px)
- ✅ Mobile (< 768px)

---

## 🔧 Fonctionnalités

- [x] Navigation fixe avec scroll fluide
- [x] Design moderne et professionnel
- [x] FAQ avec accordéon interactif
- [x] Formulaire de contact (front-end uniquement)
- [x] Icônes Font Awesome
- [x] Polices Google Fonts (Playfair Display + Inter)

---

## ⚠️ Limitations

### Formulaire de contact
Le formulaire est **front-end uniquement**. Pour le rendre fonctionnel :

**Option 1 : Formspree (gratuit)**
```html
<form action="https://formspree.io/f/VOTRE_ID" method="POST">
```

**Option 2 : Netlify Forms**
```html
<form name="contact" netlify>
```

**Option 3 : EmailJS**
Intégrer le SDK JavaScript EmailJS

---

## 📈 Améliorations possibles

- [ ] Ajouter Google Analytics
- [ ] Intégrer un système de prise de RDV (Calendly, DabaDoc)
- [ ] Ajouter une section témoignages patients
- [ ] Créer une page blog/articles
- [ ] Optimiser le SEO (meta tags, schema.org)
- [ ] Ajouter WhatsApp Business

---

## 🛠️ Technologies utilisées

- HTML5
- CSS3 (Flexbox, Grid, Variables CSS)
- JavaScript (Vanilla)
- Font Awesome 6.4
- Google Fonts

---

## 📞 Support

Pour toute question ou modification, contacter le développeur.

---

## 📄 Licence

© 2025 Fayçal Harti - Tous droits réservés

Site développé par [Votre Nom/Agence]
