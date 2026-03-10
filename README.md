# LifeLink - Blood Bank Management System

A modern, responsive web application that helps hospitals register their blood inventory and enables patients to find available blood types in nearby hospitals.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Firebase](https://img.shields.io/badge/database-Firebase-yellow)

## 🎯 Features

### 🔍 Patient Features
- Search hospitals by location
- Filter by blood type (O+, O-, A+, A-, B+, B-, AB+, AB-)
- View hospital details, distance, and phone number
- Get directions to hospitals
- Responsive mobile-friendly design

### 🏥 Hospital Features
- Register hospital with blood inventory
- Join the LifeLink network
- Real-time hospital directory
- Public visibility to patients

### ⚡ Technical Features
- Modern animated UI with smooth transitions
- Firebase Firestore for cloud storage
- Real-time data updates
- Input validation and XSS prevention
- Fully responsive (mobile, tablet, desktop)
- No build process needed - just open HTML file

---

## 🚀 Quick Start

### Try Without Database
```bash
# Just open in browser
open lifelink.html
```

### Setup with Firebase (5 minutes)

1. **Create Firebase Project**
   ```
   Visit: https://console.firebase.google.com
   → Click "Create a project"
   → Wait 1-2 minutes
   ```

2. **Create Firestore Database**
   ```
   → Click "Firestore Database"
   → Click "Create database" → Production mode
   ```

3. **Set Security Rules**
   ```
   Go to "Rules" tab and paste:
   ```
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /registered_hospitals/{document=**} {
         allow read: if true;
         allow create: if true;
         allow update: if false;
         allow delete: if false;
       }
     }
   }
   ```
   ```
   → Click "Publish"
   ```

4. **Get Firebase Credentials**
   ```
   Settings ⚙️ → Project settings
   → Scroll to "Your apps" → Copy all 6 values
   ```

5. **Configure Website**
   ```javascript
   // Open lifelink.html in browser
   // Press F12 → Console
   // Paste (replace YOUR_XXX with actual values):
   
   localStorage.setItem('FIREBASE_API_KEY', 'YOUR_API_KEY');
   localStorage.setItem('FIREBASE_AUTH_DOMAIN', 'YOUR_AUTH_DOMAIN');
   localStorage.setItem('FIREBASE_PROJECT_ID', 'YOUR_PROJECT_ID');
   localStorage.setItem('FIREBASE_STORAGE_BUCKET', 'YOUR_STORAGE_BUCKET');
   localStorage.setItem('FIREBASE_MESSAGING_SENDER_ID', 'YOUR_MESSAGING_SENDER_ID');
   localStorage.setItem('FIREBASE_APP_ID', 'YOUR_APP_ID');
   location.reload();
   ```

6. **Test It!**
   ```
   → Click "Register Hospital"
   → Fill form → Submit
   → See success message ✓
   ```

---

## 📁 Project Structure

```
lifelink/
├── lifelink.html          # Main application (HTML + CSS + JS)
├── .env.example           # Firebase credentials template
├── .gitignore             # Git ignore rules
├── README.md              # This file
└── LICENSE                # MIT License
```

---

## 🗄️ Firestore Database Schema

```
registered_hospitals collection:
{
  hospital_name: string,
  email: string (unique),
  phone: string,
  city: string,
  blood_groups: string (comma-separated),
  created_at: timestamp,
  timestamp: server timestamp
}
```

---

## ⚙️ Configuration

### Environment Variables (.env)
Create `.env` file locally (don't commit to Git):
```env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

---

## 🚢 Deployment

### Firebase Hosting (Recommended)
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase
firebase init hosting

# Create public folder
mkdir public
cp lifelink.html public/index.html

# Deploy
firebase deploy
```

### GitHub Pages
```bash
git push origin main
# Enable in Settings → Pages → main branch
```

### Other Options
- Netlify, Vercel, Surge, etc. (just upload HTML file)

---

## 🔒 Security

✅ **Built-in**
- Input validation (email, phone format)
- HTML escaping (XSS prevention)
- Email uniqueness checking
- Firestore security rules
- HTTPS enforced

⚠️ **Best Practices**
- Never commit `.env` with real credentials
- Keep security rules updated
- Monitor free tier usage
- Rotate credentials regularly

---

## 🧪 Testing

```bash
# Manual testing
1. Open lifelink.html in browser
2. Test without Firebase (works fine)
3. Test registration form validation
4. Test responsive design (F12, toggle device)
5. Test in different browsers
```

---

## 📱 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

---

## 🎨 Customization

### Change Colors
```css
/* In lifelink.html <style> section */
:root {
    --accent: #C0392B;        /* Brand color */
    --success: #27AE60;       /* Success */
    --critical: #E74C3C;      /* Error */
}
```

### Change Content
- Edit hospital mock data in JavaScript
- Update form labels
- Modify titles and descriptions

---

## 📊 Firebase Free Tier

- Storage: 1 GB
- Reads: 50,000/day
- Writes: 20,000/day
- Perfect for small-to-medium projects

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Firebase connection fails | Verify credentials copied exactly |
| Duplicate email error | Use different email for testing |
| Form won't submit | Check all fields filled, valid email |
| Data not showing | Refresh page, check console (F12) |
| Firestore empty | Check Firebase console for collection |

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/name`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push branch (`git push origin feature/name`)
5. Open Pull Request

---

## 📝 License

MIT License - See [LICENSE](LICENSE) file

---

## 📞 Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Guide](https://firebase.google.com/docs/firestore)
- [Security Rules](https://firebase.google.com/docs/firestore/security/start)

---

**Made with ❤️ for saving lives through blood donation.**
