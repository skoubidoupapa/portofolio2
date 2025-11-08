# Portfolio Artiste

Un site web portfolio moderne et responsive pour artiste, créé avec HTML, CSS et JavaScript.

## 🎨 Fonctionnalités

- **Design moderne et élégant** avec animations fluides
- **Responsive** - s'adapte à tous les écrans (mobile, tablette, desktop)
- **Navigation fluide** avec menu hamburger sur mobile
- **Portfolio filtré** par catégories (Peinture, Dessin, Sculpture, Digital)
- **Section À propos** avec présentation de l'artiste
- **Formulaire de contact** fonctionnel
- **Animations au scroll** pour une expérience utilisateur agréable

## 📁 Structure du projet

```
portfolio-artiste/
├── index.html      # Structure HTML principale
├── styles.css      # Styles CSS avec design moderne
├── script.js       # JavaScript pour l'interactivité
└── README.md       # Documentation
```

## 🚀 Utilisation

1. **Ouvrir le site** : Ouvrez simplement le fichier `index.html` dans votre navigateur web.

2. **Personnaliser le contenu** :
   - Modifiez les textes dans `index.html`
   - Remplacez les placeholders d'images par vos propres images
   - Ajustez les couleurs dans `styles.css` (variables CSS en haut du fichier)
   - Modifiez les informations de contact

3. **Ajouter vos images** :
   - Remplacez les `<div class="image-placeholder">` par vos vraies images
   - Exemple : `<img src="votre-image.jpg" alt="Description">`

## 🎨 Personnalisation

### Couleurs

Les couleurs peuvent être modifiées dans `styles.css` via les variables CSS :

```css
:root {
    --primary-color: #2c3e50;
    --secondary-color: #e74c3c;
    --accent-color: #f39c12;
    /* ... */
}
```

### Ajouter des œuvres au portfolio

Ajoutez de nouveaux éléments dans la section portfolio :

```html
<div class="portfolio-item" data-category="peinture">
    <div class="portfolio-image">
        <img src="votre-œuvre.jpg" alt="Titre de l'œuvre">
    </div>
    <div class="portfolio-overlay">
        <h3>Titre de l'œuvre</h3>
        <p>Peinture</p>
    </div>
</div>
```

### Modifier les catégories

Les catégories peuvent être modifiées dans :
- Les boutons de filtre dans `index.html`
- L'attribut `data-category` des éléments portfolio
- Les boutons de filtre dans `script.js`

## 📱 Responsive

Le site est entièrement responsive et s'adapte automatiquement à :
- **Mobile** : < 600px
- **Tablette** : 600px - 968px
- **Desktop** : > 968px

## 🌐 Compatibilité navigateurs

- Chrome (dernière version)
- Firefox (dernière version)
- Safari (dernière version)
- Edge (dernière version)

## 📝 Notes

- Le formulaire de contact est actuellement une simulation. Pour un vrai envoi, vous devrez intégrer un service backend ou utiliser un service comme Formspree, Netlify Forms, etc.
- Les images sont actuellement des placeholders avec des dégradés. Remplacez-les par vos propres images.
- Les liens sociaux sont des placeholders - remplacez-les par vos vrais liens.

## 🔧 Technologies utilisées

- HTML5
- CSS3 (avec variables CSS, Grid, Flexbox)
- JavaScript (ES6+)
- Google Fonts (Playfair Display, Inter)

## 📄 Licence

Ce projet est libre d'utilisation et de modification.

---

Créé avec ❤️ pour les artistes


