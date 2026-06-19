# Ayush M R - Personal Portfolio Website

A modern, responsive, and professional portfolio website for a Computer Science and Engineering student. Built with vanilla HTML, CSS, and JavaScript with a focus on performance, accessibility, and user experience.

## 🌟 Features

- **Responsive Design**: Works seamlessly on mobile, tablet, and desktop devices
- **Dark/Light Mode**: Toggle between dark and light themes with persistent storage
- **Smooth Animations**: Professional CSS animations and transitions throughout
- **Profile Photo Upload**: Upload and store a profile photo locally
- **Mobile Menu**: Responsive hamburger menu for mobile navigation
- **Contact Form**: Functional contact form with email integration
- **Project Showcase**: Display project cards with tech stacks
- **Certifications**: Beautiful certification cards with details
- **Education Timeline**: Interactive timeline for education history
- **Skill Cards**: Attractive cards for technical and soft skills
- **Resume Download**: Placeholder for resume download functionality
- **Social Links**: Direct links to GitHub, email, and WhatsApp
- **Scroll Animations**: Intersection observer for scroll-based animations
- **SEO Optimized**: Meta tags and semantic HTML for better search visibility

## 📁 Project Structure

```
portfolio/
├── index.html                 # Main HTML file
├── styles/
│   └── style.css             # Complete styling and animations
├── js/
│   └── script.js             # Interactive functionality
├── assets/
│   └── profile-photo.jpg     # Profile photo placeholder
└── README.md                 # This file
```

## 🚀 Quick Start

### Option 1: Using Live Server (Recommended for Development)

1. **Install Live Server Extension** (if not already installed)
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X)
   - Search for "Live Server"
   - Click Install

2. **Start the Server**
   - Right-click on `index.html`
   - Select "Open with Live Server"
   - Your portfolio will open in the browser automatically

3. **The server will auto-refresh** when you make changes to files

### Option 2: Direct Browser Open

1. Simply open `index.html` in your web browser
2. All features will work except cross-origin image loading might have restrictions
3. For best experience, use Option 1 (Live Server)

### Option 3: Using Python HTTP Server

```bash
# Navigate to the portfolio folder
cd path/to/portfolio

# Python 3.x
python -m http.server 8000

# Python 2.x
python -m SimpleHTTPServer 8000

# Then open http://localhost:8000 in your browser
```

### Option 4: Using Node.js HTTP Server

```bash
# Install globally (if not already installed)
npm install -g http-server

# Navigate to portfolio folder and start
http-server

# Open http://localhost:8080 in your browser
```

## 📝 Usage Guide

### 1. Upload Profile Photo

- Click on the profile photo placeholder in the hero section
- Select an image from your device (JPG, PNG, GIF, WebP)
- The photo will be displayed and saved to browser's local storage
- The saved photo persists even after closing the browser

### 2. Contact Form

- Fill in your details (Name, Email, Subject, Message)
- Click "Send Message"
- Your default email client will open with the pre-filled message
- Send the email manually

### 3. Dark/Light Mode

- Click the moon/sun icon in the top navigation
- Your preference is saved automatically
- Persists across browser sessions

### 4. Navigation

- Use smooth scroll navigation from the menu
- Mobile menu appears on screens smaller than 768px
- Click any nav link to jump to that section

### 5. Resume Download

- Click the "Resume" button (currently shows a placeholder)
- To enable actual download:
  - Add your resume as `assets/Ayush_M_R_Resume.pdf`
  - Uncomment line in `js/script.js` (Resume Download section)

## 🎨 Customization

### Colors

Edit the CSS variables in `styles/style.css` (lines 1-30):

```css
:root {
    --primary-color: #6366f1;    /* Change primary color */
    --secondary-color: #ec4899;  /* Change secondary color */
    --accent-color: #8b5cf6;     /* Change accent color */
    /* ... more colors ... */
}
```

### Fonts

To change fonts, modify the Google Fonts link in `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=YOUR_FONT&display=swap" rel="stylesheet">
```

### Personal Information

Update all personal details in `index.html`:
- Name: `<h1>Hi, I'm <span class="highlight">Your Name</span></h1>`
- Email: Update in contact section and footer
- Phone: Update in contact section
- GitHub: Update link in hero and contact sections
- Location: Update in contact section

### Project Details

Edit the project cards section with your own projects. Each project has:
- Title
- Description
- Tech stack tags
- Features list

### Certifications

Add/remove certification cards as needed. Each card includes:
- Certification logo icon
- Year earned
- Issuer name
- Description
- Key skills learned

### Skills

Update skill cards with your own skills. Edit:
- Technical Skills section
- Soft Skills section
- Languages section

## 🔧 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px
- **Small Mobile**: 480px and below

## ⚡ Performance Tips

1. **Image Optimization**
   - Use optimized images for faster loading
   - Recommended size: 500x500px for profile photo
   - Format: WebP or optimized JPG/PNG

2. **Caching**
   - Browser automatically caches static assets
   - Profile photo saved in localStorage for faster loading

3. **Modern Features**
   - Uses CSS Grid and Flexbox for layout
   - Intersection Observer for efficient animations
   - CSS variables for easy theme customization

## 🔒 Privacy & Security

- All data is stored locally in your browser
- No data is sent to external servers
- Contact form opens your email client (no spam)
- Profile photo stored in browser's localStorage

## 🎯 SEO Optimization

- Meta descriptions for search engines
- Semantic HTML structure
- Proper heading hierarchy
- Alt text for images
- Accessible form labels

## 🚀 Deployment Options

### GitHub Pages (Free)

1. Create a GitHub repository
2. Push your portfolio files
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `username.github.io/portfolio`

### Netlify (Free)

1. Connect your GitHub repository
2. Drag and drop the folder to Netlify
3. Your site gets a free subdomain
4. Auto-deploys on every push

### Vercel (Free)

1. Connect GitHub repository
2. Import and deploy
3. Get a free domain

### Traditional Hosting

1. Upload files via FTP to your server
2. Ensure `index.html` is in the root directory
3. Access via your domain

## 📞 Support & Contact

For questions or issues:
- Email: mave.ayush17@gmail.com
- Phone: +91 63625 72527
- GitHub: https://github.com/AyushMalve-17

## 📄 License

This portfolio template is free to use and customize. Feel free to use it for your own portfolio.

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- CSS for animations and effects
- Modern web design best practices

---

**Last Updated**: June 2024
**Version**: 1.0
**Author**: Ayush M R
