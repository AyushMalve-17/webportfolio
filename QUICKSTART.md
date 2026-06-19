# 🚀 Quick Start Guide

## Get Your Portfolio Running in 2 Minutes!

### ⚡ Fastest Method: VS Code + Live Server

**Step 1: Open VS Code**
- Launch Visual Studio Code

**Step 2: Open the Portfolio Folder**
- File → Open Folder
- Select your `Portfolio` folder
- Click Select Folder

**Step 3: Install Live Server (One-time only)**
- Click the Extensions icon on the left sidebar (Ctrl+Shift+X)
- Type "Live Server"
- Click "Install" button next to "Live Server" by Ritwick Dey
- Wait for installation to complete

**Step 4: Start Your Portfolio**
- Right-click on `index.html` in the file explorer
- Select "Open with Live Server"
- Your portfolio opens automatically! 🎉

**That's it!** Your website is now live and will auto-refresh when you make changes.

---

## 📝 Immediate Customization

### Update Your Name
1. Open `index.html` in VS Code
2. Find line with: `Hi, I'm <span class="highlight">Ayush M R</span>`
3. Replace `Ayush M R` with your name
4. Save (Ctrl+S)
5. See changes instantly in browser!

### Update Your Contact Info
1. Find all instances of:
   - `mave.ayush17@gmail.com` → Your email
   - `6362572527` → Your phone (without +91)
   - `AyushMalve-17` → Your GitHub username

2. Replace with your info
3. Save and refresh

### Add Your Photo
1. Click on the profile photo in the website
2. Select your photo from your computer
3. Done! Photo is automatically saved

---

## 🎨 Next Steps (Optional)

### Change Color Theme
1. Open `styles/style.css`
2. Find lines 7-9 at the top:
   ```css
   --primary-color: #6366f1;    /* Change this */
   --secondary-color: #ec4899;  /* Or this */
   ```
3. Go to https://coolors.co to pick colors
4. Replace the hex codes
5. Save and see changes!

### Add Your Projects
1. Open `index.html`
2. Find the "Projects" section (around line 280)
3. Add your project details
4. Save and refresh

### Add Your Skills
1. Find the "Skills" section in `index.html`
2. Copy a skill card and modify
3. Change icon if needed (https://fontawesome.com)
4. Save

---

## ✅ Features to Try

After opening your portfolio:

1. **Navigation**: Click menu items to smooth scroll
2. **Dark Mode**: Click the moon icon (top right)
3. **Mobile View**: Press F12, then Ctrl+Shift+M to test mobile
4. **Contact Form**: Fill in and submit to test email
5. **Profile Photo**: Click it to upload your photo

---

## 🌐 Share Your Portfolio

### Option 1: Share Local File (Simple)
- Zip the entire `Portfolio` folder
- Share the ZIP file
- Others extract and open `index.html`

### Option 2: Deploy Free (Recommended)

**GitHub Pages:**
1. Go to https://github.com/join (create account)
2. Create new repository named `username.github.io`
3. Upload your portfolio files
4. In Settings → Pages, select main branch
5. Your site is live at `https://username.github.io` 🎉

**Netlify:**
1. Go to https://netlify.com
2. Drag and drop your Portfolio folder
3. Your site goes live instantly!
4. Get free domain like `yoursite.netlify.app`

---

## 🐛 Quick Troubleshooting

| Problem | Solution |
|---------|----------|
| Styles don't load | Make sure `styles/` folder exists with `style.css` |
| Icons don't show | Check internet (loads from Font Awesome) |
| Photo won't upload | Use Live Server (not direct file open) |
| Changes not showing | Save file and refresh browser (Ctrl+R or F5) |
| Mobile menu doesn't close | Click outside menu or refresh |

---

## 📚 Full Documentation

- **Detailed Setup**: See `SETUP.md`
- **Project Info**: See `README.md`
- **File Structure**: 
  ```
  Portfolio/
  ├── index.html          ← Main file
  ├── styles/style.css    ← Styling
  ├── js/script.js        ← Interactivity
  └── assets/             ← Your photos
  ```

---

## 💡 Pro Tips

✓ **Save As You Go**: Ctrl+S after every change
✓ **Use Live Server**: Auto-refreshes and prevents issues
✓ **Test on Mobile**: Press F12 → Ctrl+Shift+M in browser
✓ **Browser Console**: F12 → Console to see any errors
✓ **Keep Backup**: Zip your folder periodically

---

## 🎯 Next Session

When you come back:
1. Open VS Code
2. File → Open Folder → Portfolio
3. Right-click `index.html` → Open with Live Server
4. Continue editing!

Your changes are automatically saved in the files.

---

## 📞 Need Help?

- **Specific Issue?** Check SETUP.md for detailed troubleshooting
- **Want to Learn More?** Check README.md for full documentation
- **Questions?** Email: mave.ayush17@gmail.com

---

**Congratulations! Your portfolio is ready to use!** 🎉
Start editing, customize it, and share with the world!
