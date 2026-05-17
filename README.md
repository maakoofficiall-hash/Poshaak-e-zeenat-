# Poshaak-E-Zeenat Website 🌟

## Files in this folder:
- `index.html` — Your main website (customers see this)
- `admin.html` — Your admin panel (only you use this)
- `public/products.json` — Product data
- `public/logo.png` — Your logo

---

## STEP 1: Create GitHub Account & Repo
1. Go to github.com and sign up
2. Click "New Repository"
3. Name it: `poshaak-e-zeenat`
4. Set to **Public**
5. Click "Create Repository"

---

## STEP 2: Upload These Files to GitHub
1. In your new repo, click "uploading an existing file"
2. Drag ALL files from this folder into GitHub
3. Make sure the `public/` folder is included
4. Click "Commit changes"

---

## STEP 3: Deploy on Vercel
1. Go to vercel.com and sign up with GitHub
2. Click "Add New Project"
3. Select your `poshaak-e-zeenat` repo
4. Click "Deploy" — that's it!
5. Your site is live at: yourname.vercel.app

---

## STEP 4: Get GitHub Token (for Admin to work)
1. Go to github.com → Settings → Developer Settings
2. Personal Access Tokens → Tokens (classic) → Generate new token
3. Give it a name, set expiry to "No expiration"
4. Check the "repo" checkbox
5. Click "Generate token"
6. COPY the token (you only see it once!)

---

## STEP 5: Add Token to Admin Panel
1. Open `admin.html` in a text editor (Notepad is fine)
2. Find the CONFIG section near the top:
   ```
   GITHUB_TOKEN: '',
   GITHUB_OWNER: '',
   GITHUB_REPO: '',
   ```
3. Fill in:
   - `GITHUB_TOKEN`: Paste your token
   - `GITHUB_OWNER`: Your GitHub username
   - `GITHUB_REPO`: poshaak-e-zeenat
4. Save the file and re-upload to GitHub

---

## STEP 6: Change Admin Password
In `admin.html`, find:
```
ADMIN_USERNAME: 'admin',
ADMIN_PASSWORD: 'pz2025',
```
Change to your own username and password!

---

## How to Add Products:
1. Go to: yoursite.vercel.app/admin.html
2. Login with your credentials
3. Fill in product details and upload image
4. Click "Add Product"
5. Wait 1-2 minutes → product appears on main site!

---

## Your WhatsApp Number:
Update your WhatsApp number in `index.html`:
Search for `923001234567` and replace with your number (with country code, no +)
Example: `923331234567`

## Your Social Media Links:
In `index.html`, find the contact section and update:
- Instagram link
- TikTok link  
- Facebook link

---

## Need Help?
Come back and ask — happy to guide you through any step! 🙌
