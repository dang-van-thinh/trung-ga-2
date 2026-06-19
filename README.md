# SADU Landing Page - Component-Based Architecture

## 📋 Project Structure

```
landing-page/
├── index.html              ← Empty containers only
├── css/
│   ├── style.css          ← Base styles + Design tokens
│   └── responsive.css     ← Media queries
├── js/
│   ├── data.js            ← Site data (siteData object)
│   ├── components.js      ← Component renderers
│   ├── location.js        ← Location selector module
│   └── main.js            ← App logic & event handlers
└── source/                ← Images
```

## 🏗️ Architecture

### Data Flow
```
data.js (siteData) 
    ↓
components.js (Components.renderX())
    ↓
main.js (App.init())
    ↓
DOM
```

### File Responsibilities

| File | Responsibility | Pattern |
|------|---------------|---------|
| `data.js` | Static data only | `const siteData = { ... }` |
| `components.js` | HTML generation | `Components.renderX()` |
| `main.js` | Event handling & logic | `App.init()` |
| `location.js` | Address selectors | Self-contained module |

## 🚀 Quick Start

1. **Open in browser**: Just open `index.html`
2. **Use Live Server**: Recommended for development
3. **No build step required**: Vanilla JS

## 📝 How to Modify

### Add New Section

1. **Add container in index.html**:
```html
<section id="new-section"></section>
```

2. **Add data in data.js**:
```javascript
const siteData = {
    newSection: {
        title: '...',
        content: '...'
    }
};
```

3. **Create renderer in components.js**:
```javascript
Components.renderNewSection = () => {
    const section = document.getElementById('new-section');
    const { title, content } = siteData.newSection;
    
    section.innerHTML = `
        <h2>${title}</h2>
        <p>${content}</p>
    `;
};
```

4. **Call in init()**:
```javascript
Components.init = () => {
    // ... existing renders
    Components.renderNewSection();
};
```

### Update Data

Just edit `data.js` - all changes will reflect automatically!

```javascript
// Change product price
siteData.products[0].priceDisplay = '159.500đ';

// Add new testimonial
siteData.testimonials.push({
    name: 'New Customer',
    content: 'Great product!'
});
```

## 🎨 Design Tokens

Available CSS variables in `style.css`:

```css
--primary: #0066cc
--accent: #ff3333
--spacing-sm: 1rem
--radius-md: 0.5rem
--shadow-lg: 0 10px 15px rgba(0,0,0,0.1)
```

## 📦 Features

✅ Component-based rendering
✅ Dynamic product loading
✅ Location selectors (Province/District/Ward)
✅ Image carousels
✅ Customer alert notifications
✅ Order modal with price calculation
✅ Responsive design
✅ FAQ accordion

## 🔧 Key Functions

### Components
- `Components.init()` - Render all sections
- `Components.renderProducts()` - Product cards
- `Components.renderTestimonials()` - Customer reviews

### App
- `App.init()` - Initialize application
- `App.openOrderModal(index)` - Open order form
- `App.updateTotalPrice()` - Calculate total
- `App.toggleMenu()` - Mobile menu

## 🎯 Best Practices

1. **Never modify DOM in data.js**
2. **Keep data and logic separate**
3. **Use siteData for all content**
4. **Follow existing naming conventions**
5. **Test on mobile devices**

## 📱 Testing

- Chrome DevTools (Device Mode)
- Firefox Responsive Design Mode
- Real mobile devices
- Different screen sizes

## 🐛 Troubleshooting

**Sections not rendering?**
- Check browser console for errors
- Verify script loading order in index.html
- Ensure IDs match between HTML and JS

**Data not updating?**
- Clear browser cache
- Check siteData structure
- Verify component render calls

## 📚 References

- Template architecture: `/template` folder
- Migration guide: See project memories
- Coding standards: Follow modular architecture spec

---

**Created**: 2026-05-20
**Architecture**: Component-Based (Data → Components → Main)
**Tech Stack**: Vanilla JS, CSS3, HTML5
