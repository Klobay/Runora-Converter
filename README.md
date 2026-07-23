# Runora Converter

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Status: Maintained](https://img.shields.io/badge/status-maintained-success)

A web application for real-time text conversion between the standard alphabet and Runora symbols.

**[website →](https://klobay.github.io/Runora-Converter/)**

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/W5N623QS8P)
---

## 🎯 Overview

Runora Converter is a text transformation tool that translate between the Latin alphabet and the Runora symbol system.

---

## ✨ Key Features

### Core Functionality
- **Instant Real-Time Conversion:** Characters are transformed as you type with zero latency
- **Bidirectional Translation:** Seamlessly switch between Alphabet → Runora and Runora → Alphabet modes
- **History Management:** Automatically saves completed conversions when you clear the input
- **One-Click Reuse:** Click any history item to instantly load it back
- **Clipboard Integration:** Copy converted text with a single click

---

### Development

For local development with live reload, you can use any static server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

---


## 🔧 Customization

### Modifying the Symbol Map

Edit the `symbolMap` object in the JavaScript section to customize character mappings:

```javascript
const symbolMap = {
    'A': '∣',
    'B': '‒',
    'C': 'ˁ',
    // Add or modify mappings here
};
```

### Theming

Colors are managed through CSS custom properties for easy theme customization. Modify the gradient and color values in the `<style>` section:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Font Customization

Change the Google Fonts import in the `<head>` section:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont&display=swap" rel="stylesheet">
```

---

<div align="center">

**I was bored so i made this**

[⬆ Back to Top](#runora-converter)

</div>
