# WhatsApp Landing Page

A modern, responsive landing page clone of WhatsApp's official website. This project showcases WhatsApp's features, privacy, and communication capabilities with a clean, animated UI and multilingual support.

![WhatsApp Landing Page](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)

## 🌟 Features

- **Fully Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Multilingual Support** - Available in English (en), Persian (pr), and Turkish (tr)
- **Smooth Scroll Animations** - Sections animate into view as you scroll
- **Data-Driven Content** - Uses AppML framework for dynamic content binding
- **Modern UI/UX** - Clean design with Bootstrap 5 and custom styling
- **7 Feature Sections**:
  - Private messaging and calling
  - Voice and video calls
  - End-to-end encryption
  - Group chats
  - Status and stickers
  - WhatsApp Business features

## 🛠️ Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Custom styling with animations
- **Bootstrap 5** - Responsive grid system and components
- **Bootstrap Icons** - Icon library
- **AppML 2.0.3** - Data binding framework by W3Schools
- **JavaScript** - Scroll-based animations
- **JSON** - Multilingual content data

## 📁 Project Structure

```
whatsapp-landing-page/
├── index.html              # Main HTML file
├── data.json              # Multilingual content data (en, pr, tr)
├── README.md              # Project documentation
├── css/
│   ├── bootstrap.min.css  # Bootstrap framework
│   └── style.css          # Custom styles
├── js/
│   ├── bootstrap.bundle.min.js  # Bootstrap JavaScript
│   └── script.js          # Custom scroll animations
├── images/                # All image assets
│   ├── favicon.png
│   ├── whatsapp_logo.png
│   ├── main_back.png
│   ├── mesage1-5.png     # Message mockups
│   └── image7-13.png     # Feature section images
└── appml/
    └── 2.0.3/
        ├── appml.js       # AppML framework
        ├── appml.php      # PHP integration
        ├── appml.aspx     # ASP.NET integration
        └── appml_sql.js   # SQL integration
```

## 🚀 How to Run

This is a static website that requires a local web server due to CORS restrictions when loading JSON data.

### Method 1: Python HTTP Server (Recommended)

```bash
# Navigate to project directory
cd whatsapp-landing-page

# Start server on port 8000
python -m http.server 8000
```

Then open your browser and visit: `http://localhost:8000`

### Method 2: VS Code Live Server Extension

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Method 3: Node.js HTTP Server

```bash
# Install http-server globally
npm install -g http-server

# Run in project directory
http-server -p 8000
```

### Method 4: PHP Built-in Server

```bash
php -S localhost:8000
```

> ⚠️ **Important**: Do not open `index.html` directly in the browser using `file://` protocol. This will cause CORS errors and the dynamic content won't load properly.

## 🌍 Multilingual Support

The project uses AppML to bind data from `data.json` to HTML elements. Content is available in three languages:

- **English** (`en`) - Default language
- **Persian** (`pr`) - فارسی
- **Turkish** (`tr`) - Türkçe

### How It Works

1. **AppML Data Binding**: The `<body>` tag includes `appml-data="data.json"` to load the JSON file
2. **Language Selection**: `<div appml-repeat="en">` specifies which language to display
3. **Variable Interpolation**: `{{variable_name}}` placeholders are replaced with actual content

To change the language, modify the `appml-repeat` attribute in `index.html`:

```html
<!-- English -->
<div appml-repeat="en">

<!-- Persian -->
<div appml-repeat="pr">

<!-- Turkish -->
<div appml-repeat="tr">
```

## 📱 Sections Overview

1. **Header/Navigation** - Features, Privacy, Help Center, Blog, Business, Web, Download
2. **Hero Section** - Main banner with messaging tagline
3. **Introduction** - Overview of private messaging features
4. **Voice & Video Calls** - Never miss a moment with HD calling
5. **Security** - End-to-end encryption explanation
6. **Group Chats** - Stay connected with groups
7. **Express Yourself** - Stickers, GIFs, and Status features
8. **Business** - WhatsApp Business transformation
9. **Footer** - Links, social media, language selector

## 🎨 Customization

### Changing Colors

Edit `css/style.css` to modify the color scheme:

```css
/* Main background color */
body {
    background-color: #FCF5EB;
}

/* WhatsApp green */
.btn {
    background-color: #25D366;
}
```

### Adding New Languages

1. Add a new language object to `data.json`:

```json
"fr": [
    {
        "features": "Fonctionnalités",
        "privacy": "Confidentialité",
        ...
    }
]
```

2. Update the language selector in the footer section of `index.html`

## 📝 License

This is an educational project created for learning purposes. WhatsApp and its logo are trademarks of Meta Platforms, Inc.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements or bug fixes.

## 📧 Contact

For questions or feedback, please open an issue in the repository.

---

**Note**: This is a clone/educational project and is not affiliated with or endorsed by WhatsApp or Meta Platforms, Inc.