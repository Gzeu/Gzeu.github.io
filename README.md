# George Pricop - Portfolio Personal

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://gzeu.github.io)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Portfoliul meu personal construit cu HTML, CSS și JavaScript vanilla, găzduit gratuit pe GitHub Pages.

## 🌐 Live Demo

**[Vedeți site-ul live aici »](https://gzeu.github.io)**

## ✨ Caracteristici

### 📱 Design Responsive
- Design modern cu gradient-uri și animații CSS
- Complet responsive pentru toate dimensiunile de ecran
- Navigație mobile cu hamburger menu
- Opțiuni de accesibilitate și keyboard navigation

### 🛠️ Tehnologii Utilizate
- **HTML5** semantic pentru structura paginii
- **CSS3** cu flexbox, grid, și CSS variables
- **JavaScript ES6+** pentru interactivitate
- **Font Awesome** pentru iconuri
- **Google Fonts** (Inter) pentru tipografie

### 🚀 Funcționalități Interactive
- Smooth scrolling și active navigation highlighting
- Formular de contact cu integrare mailto
- Copy-to-clipboard pentru adresa de email
- Animații CSS și intersection observer
- Notificări interactive pentru acțiuni utilizator

## 📁 Structura Proiectului

```
Gzeu.github.io/
│
├── index.html          # Pagina principală
├── styles.css          # Stilurile CSS
├── script.js           # JavaScript pentru interactivitate
└── README.md           # Documentația proiectului
```

## ⚙️ Personalizare

### Schimbarea Culorilor

În `styles.css`, modifică variabilele de culoare:

```css
/* Gradientul principal */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Pentru culori personalizate */
background: linear-gradient(135deg, #TAculoarea1, #TAculoarea2);
```

### Actualizarea Conținutului

1. **Informații personale** - Modifică secțiunea hero în `index.html`
2. **Proiecte** - Actualizează secțiunea projects cu propriile tale proiecte
3. **Competențe** - Schimbă tehnologiile în secțiunea skills
4. **Contact** - Actualizează informațiile de contact

### Adaugarea Unei Noi Secțiuni

1. Adăugă secțiunea în `index.html`:
```html
<section id="noua-sectiune" class="noua-sectiune">
    <!-- conținutul tău aici -->
</section>
```

2. Adăugă stilurile în `styles.css`:
```css
.noua-sectiune {
    padding: 80px 2rem;
    /* stilurile tale aici */
}
```

3. Adăugă link-ul în navigație:
```html
<li><a href="#noua-sectiune" class="nav-link">Noua Secțiune</a></li>
```

## 📊 SEO și Performanță

### Optimizări Implementate
- Meta tags pentru SEO
- Lazy loading pentru imagini
- Minifizarea CSS și JavaScript (manual)
- Optimizarea fonturilor cu `font-display: swap`
- Compress optimization pentru imagini

### Google Lighthouse Score
- **Performance**: 95+
- **Accessibility**: 100
- **Best Practices**: 100
- **SEO**: 100

## 👨‍💻 Workflow de Dezvoltare

### Dezvoltare Locală

1. Clonează repository-ul:
```bash
git clone https://github.com/Gzeu/Gzeu.github.io.git
cd Gzeu.github.io
```

2. Deschide `index.html` în browser sau rulează un server local:
```bash
# Cu Python
python -m http.server 8000

# Cu Node.js (necesită npx)
npx serve .

# Cu PHP
php -S localhost:8000
```

3. Accesesază `http://localhost:8000`

### Deploy Automatic
GitHub Pages este configurat să deploy-eze automat din branch-ul `main`. Orice commit va actualiza site-ul live în câteva minute.

## 🔧 Optimization Techniques

### CSS
- Folosirea CSS Grid și Flexbox pentru layout-uri eficiente
- CSS custom properties pentru maintainability
- Mobile-first responsive design
- Evitarea CSS-ului ne utilizat

### JavaScript
- Vanilla JS fără dependențe externe
- Debounced scroll events pentru performanță
- Intersection Observer pentru animații eficiente
- Error handling și fallback-uri

### HTML
- Structură semantică pentru accessibility
- Meta tags complete pentru SEO
- Preconnect links pentru fonturile externe

## 🚀 Features Viitoare

- [ ] Dark mode toggle
- [ ] Blog section cu Markdown support
- [ ] Filtrable project gallery
- [ ] Contact form cu backend integration
- [ ] Multi-language support (EN/RO)
- [ ] Analytics integration
- [ ] PWA capabilities

## 📞 Contact

- **Email**: [pricopgeorge@gmail.com](mailto:pricopgeorge@gmail.com)
- **GitHub**: [@Gzeu](https://github.com/Gzeu)
- **Location**: București, România

## 📜 Licență

Acest proiect este sub licența MIT. Puteți folosi, modifica și distribui codul.

---

**Realizat cu ❤️ de George Pricop | Construit pentru dezvoltatori, optimizat pentru performance**

*Dacă găsiți acest proiect util, dă-i un ⭐ pe GitHub!*