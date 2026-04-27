# 🍔 FoodExpress — Food Delivery Landing Page

A modern, responsive landing page for a fictional food delivery service built entirely with **HTML**, **CSS**, and **vanilla JavaScript**. It features a clean UI, interactive cart functionality, smooth animations, and a mobile-first design.

---

## 📸 Preview

<!-- Replace the link below with an actual screenshot once uploaded -->
![FoodExpress Preview](https://via.placeholder.com/1200x630/FF6B35/FFFFFF?text=FoodExpress+Preview)

---

## ✨ Features

| Feature | Description |
|---|---|
| **Responsive Design** | Fully fluid layout optimized for mobile, tablet, and desktop screens. |
| **Sticky Header** | A translucent, backdrop-blur navigation bar that sticks to the top while scrolling. |
| **Interactive Cart** | Add, remove, and update item quantities with real-time cart total calculations. |
| **Sign-In Modal** | Clean, accessible modal overlay for user authentication (UI only). |
| **Menu Filtering** | Filter menu items by category — All, Fast Food, Italian, Asian. |
| **Scroll Animations** | Intersection Observer-based fade-in animations for smooth content reveals. |
| **Smooth Scrolling** | Anchor links smoothly scroll to corresponding sections with header offset. |
| **Keyboard Accessibility** | Press `Escape` to close sidebars and modals. |

---

## 🛠 Tech Stack

- **HTML5** — Semantic markup & accessibility best practices.
- **CSS3** — Custom properties (variables), Flexbox, CSS Grid, media queries, and keyframes.
- **Vanilla JavaScript** — No external frameworks; fully native DOM manipulation.

---

## 📂 Project Structure

```
Food-Delivery/
├── index.html          # Main landing page markup
├── style.css           # All styles, media queries, and animations
├── script.js           # Cart logic, modal handling, scroll spy & animations
├── README.md           # Project documentation (this file)
└── images/             # Asset folder for hero images, food icons & avatars
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sagar522290/Food-Delivery.git
   cd Food-Delivery
   ```

2. **Open the project**
   - Simply double-click `index.html`, or
   - Launch a local development server:
     ```bash
     # VS Code (Live Server extension)
     # OR Python
     python -m http.server 8000

     # Then visit http://localhost:8000
     ```

---

## 🎨 Customization

- **Colors**: Edit CSS variables inside `:root` in `style.css`.
- **Images**: Replace files under the `images/` folder and update the corresponding `src` attributes in `index.html`.
- **Menu Items**: Add or remove `.menu-card` blocks in `index.html` and ensure they include the correct `data-category` attribute.

---

## 🤝 Contributing

Contributions are welcome! If you have any ideas, bug fixes, or improvements, feel free to open an issue or a pull request.

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'feat: add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- Icons by [Font Awesome](https://fontawesome.com/)
- Fonts by [Google Fonts (Poppins)](https://fonts.google.com/specimen/Poppins)
- Designed & developed by [Sagar Kumar](https://github.com/Sagar522290)

