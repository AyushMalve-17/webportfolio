# Setup & Installation Guide

## 📋 Prerequisites

You don't need any special software! The portfolio works with just a web browser and a text editor.

### What You Need:
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, Notepad++, etc.)
- Internet connection (for loading Google Fonts and Font Awesome icons)

## 🎯 Initial Setup Steps

### Step 1: Verify File Structure

After downloading, your portfolio folder should contain:

```
portfolio/
├── index.html              ✓ Main file
├── styles/
│   └── style.css          ✓ Styling
├── js/
│   └── script.js          ✓ Interactivity
├── assets/                ✓ Images folder
├── README.md              ✓ Documentation
└── SETUP.md               ✓ This file
```

If any files are missing, create them by copying the content provided.

### Step 2: Choose Your Launch Method

#### **Method A: VS Code with Live Server** (Recommended)

1. **Install VS Code** (if not already installed)
   - Download from: https://code.visualstudio.com

2. **Open the portfolio folder in VS Code**
   - File → Open Folder → Select your portfolio directory

3. **Install Live Server Extension**
   - Click Extensions icon (Ctrl+Shift+X)
   - Search "Live Server"
   - Click Install by Ritwick Dey

4. **Start the Server**
   - Right-click on `index.html`
   - Select "Open with Live Server"
   - Your portfolio opens automatically in the browser!

5. **Live Reload Benefits**
   - Changes auto-refresh instantly
   - Perfect for testing and editing
   - No need to manually refresh browser

#### **Method B: Direct Browser Open**

1. Navigate to your portfolio folder
2. Right-click on `index.html`
3. Select "Open with" → Your browser
4. Portfolio opens in browser

⚠️ **Note**: Some features may have limitations without a server, but it will mostly work.

#### **Method C: Python HTTP Server**

1. **Open Command Prompt or Terminal**

2. **Navigate to portfolio folder**
   ```bash
   cd C:\path\to\portfolio
   ```

3. **Start Python server**
   - Windows/Mac/Linux:
   ```bash
   python -m http.server 8000
   ```

4. **Open in browser**
   - Go to: http://localhost:8000

#### **Method D: Node.js HTTP Server**

1. **Install Node.js** (if not installed)
   - Download from: https://nodejs.org

2. **Install http-server globally**
   ```bash
   npm install -g http-server
   ```

3. **Navigate to portfolio folder and run**
   ```bash
   http-server
   ```

4. **Open in browser**
   - Go to: http://localhost:8080

### Step 3: Test All Features

✓ **Check these features work:**

1. **Navigation**
   - Click menu items and smooth scroll works
   - Mobile menu appears on narrow screen
   - Nav links highlight when scrolled to section

2. **Dark/Light Mode**
   - Click moon/sun icon
   - Theme changes
   - Preference saved (refresh page, still dark/light)

3. **Profile Photo**
   - Click on profile photo placeholder
   - Select an image
   - Photo displays and is saved

4. **Contact Form**
   - Fill in all fields
   - Click "Send Message"
   - Email client opens with pre-filled content

5. **Responsive Design**
   - Open DevTools (F12)
   - Toggle device toolbar (Ctrl+Shift+M)
   - Test on mobile, tablet, desktop sizes

## ✏️ Customization Guide

### 1. Add Your Content

**Edit `index.html`** to add your information:

#### Update Hero Section:
```html
<!-- Find this line: -->
<h1 class="hero-title">Hi, I'm <span class="highlight">Ayush M R</span></h1>

<!-- Change to your name: -->
<h1 class="hero-title">Hi, I'm <span class="highlight">YOUR NAME</span></h1>
```

#### Update Contact Information:
```html
<!-- Find these lines and update: -->
<a href="mailto:mave.ayush17@gmail.com">mave.ayush17@gmail.com</a>
<a href="tel:+916362572527">+91 63625 72527</a>
<a href="https://github.com/AyushMalve-17">github.com/AyushMalve-17</a>
```

#### Update Project Details:
```html
<!-- Find project cards and edit: -->
<h3>Smart Price Analysis in Agriculture</h3>
<p class="project-description">Your project description...</p>
<span class="tag">React.js</span>
```

### 2. Change Colors

**Edit `styles/style.css`** - first 30 lines:

```css
:root {
    --primary-color: #6366f1;      /* Main color - blue/indigo */
    --primary-dark: #4f46e5;       /* Darker shade */
    --secondary-color: #ec4899;    /* Accent color - pink */
    --accent-color: #8b5cf6;       /* Alt accent - purple */
}
```

**Popular Color Combinations:**
- Tech: `#0066cc` (primary), `#00cc66` (secondary)
- Creative: `#ff6b6b` (primary), `#ffd93d` (secondary)
- Professional: `#003d82` (primary), `#c41e3a` (secondary)

### 3. Change Fonts

**Edit `index.html`** - find Google Fonts link:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```

**Popular Font Pairs:**
- Modern: `Poppins` + `Playfair Display` ✓ (current)
- Minimal: `Inter` + `Lora`
- Bold: `Montserrat` + `Playfair Display`
- Tech: `JetBrains+Mono` + `Roboto`

Find more at: https://fonts.google.com

### 4. Add Profile Photo

1. **Prepare your photo**
   - Recommended size: 500×500px
   - Format: JPG, PNG, or WebP
   - File size: < 200KB

2. **Two Options:**

   **Option A: Upload Through Website (Recommended)**
   - Open portfolio in browser
   - Click profile photo placeholder
   - Select your photo
   - It auto-saves!

   **Option B: Add to Assets Folder**
   - Save your photo as `profile-photo.jpg` in `assets/` folder
   - Update HTML line:
   ```html
   <img src="assets/profile-photo.jpg" alt="Your Name" class="profile-photo">
   ```

### 5. Add Resume

1. **Create/prepare your resume**
   - Save as PDF: `Ayush_M_R_Resume.pdf`
   - Save in `assets/` folder

2. **Uncomment resume download in `js/script.js`**:
   - Find line 205 (Resume Download section)
   - Uncomment: `window.open('assets/Ayush_M_R_Resume.pdf', '_blank');`

## 🎓 Common Customizations

### Add New Skill

Edit `index.html` - find Skills section, add:

```html
<div class="skill-card">
    <div class="skill-icon">
        <i class="fab fa-react"></i>  <!-- Icon from Font Awesome -->
    </div>
    <h4>React.js</h4>
    <p>Frontend development, component libraries</p>
</div>
```

### Add New Project

Edit `index.html` - find Projects section, add:

```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-rocket"></i>
    </div>
    <div class="project-content">
        <h3>Your Project Title</h3>
        <p class="project-description">Your description...</p>
        <div class="project-tags">
            <span class="tag">Tech 1</span>
            <span class="tag">Tech 2</span>
        </div>
        <div class="project-features">
            <span><i class="fas fa-check"></i> Feature 1</span>
            <span><i class="fas fa-check"></i> Feature 2</span>
        </div>
    </div>
</div>
```

### Add New Certification

Edit `index.html` - find Certifications section, add:

```html
<div class="certification-card">
    <div class="cert-header">
        <div class="cert-logo mongodb">
            <i class="fas fa-certificate"></i>
        </div>
        <span class="cert-year">2025</span>
    </div>
    <h3>Certification Name</h3>
    <p class="cert-issuer">Issuer Name</p>
    <p class="cert-description">Description here...</p>
    <ul class="cert-skills">
        <li><i class="fas fa-check"></i> Skill 1</li>
        <li><i class="fas fa-check"></i> Skill 2</li>
    </ul>
</div>
```

## 🔍 Finding Icons

Portfolio uses **Font Awesome** icons. Find more at:
- https://fontawesome.com/icons
- Search for icon → Copy the class name
- Example: `<i class="fab fa-github"></i>`

## 🐛 Troubleshooting

### Problem: Styles not loading
- **Solution**: Make sure `styles/style.css` exists in `styles/` folder
- Refresh browser cache (Ctrl+Shift+R)

### Problem: Icons not showing
- **Solution**: Check internet connection (Font Awesome loads from CDN)
- Ensure Font Awesome link is in `index.html` header

### Problem: Photo upload doesn't work
- **Solution**: Make sure you're using a server (Live Server, Python, or Node)
- Direct file open has limitations with localStorage

### Problem: Contact form not working
- **Solution**: This is normal - form opens your email client
- Fill in your actual email in `index.html`

### Problem: Hamburger menu not closing
- **Solution**: Click outside menu or refresh page
- Check if JavaScript is enabled in browser

### Problem: Dark mode not persisting
- **Solution**: Browser might have localStorage disabled
- Try different browser or enable localStorage in settings

## 📦 Deployment Checklist

Before uploading online:

- [ ] All personal info updated (name, email, phone, GitHub)
- [ ] Profile photo uploaded
- [ ] All projects filled in
- [ ] All skills listed
- [ ] Certifications added
- [ ] Contact email correct
- [ ] Resume added (optional)
- [ ] Tested on mobile device
- [ ] Tested on multiple browsers
- [ ] All links working
- [ ] Dark mode tested
- [ ] Contact form tested

## 🚀 Deploy to Internet

### Option 1: GitHub Pages (Free)

1. Create GitHub account: https://github.com/join
2. Create new repository: `username.github.io`
3. Upload portfolio files
4. Enable GitHub Pages in repository settings
5. Access at: `https://username.github.io`

### Option 2: Netlify (Free)

1. Go to https://netlify.com
2. Sign up with GitHub
3. Select repository
4. Deploy automatically
5. Get free domain at: `yoursite.netlify.app`

### Option 3: Vercel (Free)

1. Go to https://vercel.com
2. Import GitHub repository
3. Deploy with one click
4. Get free domain

### Option 4: Traditional Hosting

1. Buy domain and hosting
2. Upload files via FTP
3. Make sure `index.html` is in root folder
4. Access via your domain

## 📞 Getting Help

If you encounter issues:

1. **Check Console for Errors** (F12 → Console)
2. **Verify all files exist** in correct folders
3. **Check internet connection** for CDN resources
4. **Clear browser cache** (Ctrl+Shift+Delete)
5. **Try different browser** to isolate issues

## 📚 Additional Resources

- **HTML Learning**: https://developer.mozilla.org/en-US/docs/Web/HTML
- **CSS Learning**: https://developer.mozilla.org/en-US/docs/Web/CSS
- **JavaScript Learning**: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- **Font Awesome Icons**: https://fontawesome.com
- **Google Fonts**: https://fonts.google.com
- **Color Picker**: https://coolors.co

---

**Congratulations! Your portfolio is ready to customize!** 🎉

For questions, contact: mave.ayush17@gmail.com
