# 📤 Push to GitHub - Simple Steps

Your project is ready to upload to GitHub!

## ✅ What You Need

1. **Git installed** on your computer (https://git-scm.com/download)
2. **GitHub account** (https://github.com)
3. **Your repository URL**: `https://github.com/englishbyriyadul99/recepi-book.git`

---

## 🚀 Step-by-Step Instructions

### Step 1: Open Command Prompt/Terminal

**Windows:**
- Press `Win + R`
- Type `cmd`
- Press Enter

**Mac:**
- Cmd + Space
- Type `terminal`
- Press Enter

**Linux:**
- Ctrl + Alt + T

---

### Step 2: Navigate to Your Project

Copy and paste this command (then press Enter):

```bash
cd path/to/RecipeBookApp
```

Example (Windows):
```bash
cd C:\Users\YourName\Downloads\RecipeBookApp
```

Example (Mac/Linux):
```bash
cd ~/Downloads/RecipeBookApp
```

---

### Step 3: Initialize Git

Copy and paste (press Enter after each):

```bash
git init
git add .
git commit -m "Initial commit: Recipe Book Android App"
```

---

### Step 4: Add Remote Repository

```bash
git remote add origin https://github.com/englishbyriyadul99/recepi-book.git
```

---

### Step 5: Push to GitHub

```bash
git branch -M main
git push -u origin main
```

When prompted, enter:
- **Username**: your GitHub username
- **Password**: your GitHub personal access token (or password)

---

## ✨ That's It!

Your code is now on GitHub! Visit:
```
https://github.com/englishbyriyadul99/recepi-book
```

---

## 🔐 GitHub Token (If Needed)

If password doesn't work:

1. Go to: https://github.com/settings/tokens
2. Click "Generate new token"
3. Select scopes: `repo`
4. Click "Generate token"
5. Copy the token
6. Paste it as password when prompted

---

## ✅ Verify Upload

After pushing:
1. Go to your GitHub repo link
2. You should see all your files
3. README.md will display on the page
4. Your project is live! 🎉

---

## 📝 Future Updates

To upload changes later:

```bash
git add .
git commit -m "Update: describe your changes"
git push
```

That's all you need!
