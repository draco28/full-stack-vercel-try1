# Tutorial 01: Prerequisites & Setup 🛠️

## 🎯 Learning Objectives

By the end of this tutorial, you will have:
- Installed all necessary software tools
- Created required accounts
- Verified everything works correctly
- Understood what each tool does

## ⏱️ Time Required: 30-45 minutes

---

## 📋 Overview

Before we start cooking, we need our kitchen tools! This tutorial will help you set up everything you need to build your full-stack app.

### What We'll Install:
1. **Node.js** - Runs JavaScript on your computer
2. **VS Code** - Where you'll write code
3. **Git** - Version control (like save points in a game)

### Accounts We'll Create:
1. **GitHub** - Store your code online
2. **Vercel** - Deploy your app
3. **Supabase** - Database service

---

## Part 1: Software Installation

### 1️⃣ Node.js Installation

**What is Node.js?**
Think of Node.js as the engine that runs JavaScript outside of web browsers. Like how you need Microsoft Word to open .doc files, you need Node.js to run JavaScript files.

#### Installation Steps:

1. **Visit the Node.js website**
   - Go to: https://nodejs.org
   - You'll see two buttons:
     - LTS (Long Term Support) ← **Choose this one!**
     - Current (Latest features)

2. **Download and Install**
   - Click the LTS button
   - Download will start automatically
   - Open the downloaded file
   - Follow the installer:
     - Click "Next" through the options
     - Accept the license agreement
     - Use default installation settings
     - Click "Install"

3. **Verify Installation** ✅

   Open Terminal (Mac) or Command Prompt (Windows):
   - **Mac**: Press `Cmd + Space`, type "Terminal", press Enter
   - **Windows**: Press `Windows key`, type "cmd", press Enter

   Type this command and press Enter:
   ```bash
   node --version
   ```

   You should see something like:
   ```
   v20.11.0
   ```

   Then check npm (Node Package Manager):
   ```bash
   npm --version
   ```

   You should see something like:
   ```
   10.2.4
   ```

**🎉 Success!** If you see version numbers, Node.js is installed!

#### ⚠️ Troubleshooting:
- **"command not found"**: Restart your terminal and try again
- **Permission errors**: On Mac, you might need to use `sudo` before commands
- **Still not working**: Restart your computer and try again

---

### 2️⃣ Visual Studio Code (VS Code) Installation

**What is VS Code?**
VS Code is like Microsoft Word, but for code. It helps you write, highlights errors, and makes coding easier with helpful features.

#### Installation Steps:

1. **Download VS Code**
   - Go to: https://code.visualstudio.com
   - Click the big download button
   - It automatically detects your operating system

2. **Install VS Code**
   - **Mac**:
     - Open the downloaded .zip file
     - Drag Visual Studio Code to Applications folder
   - **Windows**:
     - Run the downloaded installer
     - Accept the agreement
     - Click Next → Next → Install

3. **First Launch**
   - Open VS Code
   - You might see a Welcome tab - that's normal!
   - Take a moment to familiarize yourself with the interface

4. **Verify Installation** ✅

   In VS Code:
   - Click `View` → `Terminal` (or press `` Ctrl + ` ``)
   - A terminal should appear at the bottom
   - Type:
   ```bash
   node --version
   ```
   - You should see the version number again

**🎉 Success!** VS Code is ready for coding!

---

### 3️⃣ Git Installation

**What is Git?**
Git is like a time machine for your code. It saves snapshots of your work so you can go back if something breaks.

#### Check if Git is Already Installed:

Open your terminal and type:
```bash
git --version
```

If you see a version number, skip to "Git Configuration"!

#### Installation Steps (if needed):

**For Mac:**
- Git usually comes pre-installed
- If not, it will prompt you to install Xcode Command Line Tools
- Click "Install" and wait

**For Windows:**
1. Go to: https://git-scm.com
2. Click "Download for Windows"
3. Run the installer
4. Use all default options (just click Next)
5. Complete installation

#### Git Configuration:

Set up your identity (Git needs to know who you are):

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Replace "Your Name" and email with your actual information!

**🎉 Success!** Git is configured!

---

## Part 2: Account Creation

### 1️⃣ GitHub Account

**What is GitHub?**
GitHub is like Google Drive for code. It stores your code online and lets you collaborate with others.

#### Steps:

1. **Go to GitHub**
   - Visit: https://github.com
   - Click "Sign up" (top right)

2. **Create Your Account**
   - Enter your email
   - Create a password (make it strong!)
   - Choose a username (this will be visible publicly)
   - Solve the puzzle (proves you're human)
   - Click "Create account"

3. **Verify Your Email**
   - Check your email inbox
   - Click the verification link from GitHub
   - Important: Do this before continuing!

4. **Complete Setup**
   - GitHub might ask about your experience
   - You can skip these questions or answer them

**✅ Checkpoint**: You should be able to log into github.com

---

### 2️⃣ Vercel Account

**What is Vercel?**
Vercel is like a restaurant location for your app - it makes your app accessible to everyone on the internet.

#### Steps:

1. **Go to Vercel**
   - Visit: https://vercel.com
   - Click "Sign Up"

2. **Sign Up with GitHub** (Recommended!)
   - Click "Continue with GitHub"
   - Authorize Vercel to access your GitHub
   - This links the accounts (very useful later!)

3. **Complete Profile**
   - Choose "Hobby" plan (it's free!)
   - You can skip team creation

**✅ Checkpoint**: You should see the Vercel dashboard

---

### 3️⃣ Supabase Account

**What is Supabase?**
Supabase provides a PostgreSQL database (permanent storage) for your app. It's like renting a storage unit for your app's data.

#### Steps:

1. **Go to Supabase**
   - Visit: https://supabase.com
   - Click "Start your project"

2. **Sign Up with GitHub** (Recommended!)
   - Click "Continue with GitHub"
   - Authorize Supabase

3. **Important: Don't Create a Project Yet!**
   - We'll do this in Tutorial 03
   - Just having the account is enough for now

**✅ Checkpoint**: You should see the Supabase dashboard (might be empty)

---

## 🏃 Quick Setup Check

Let's verify everything is working! Run these commands in your terminal:

### 1. Check Node.js:
```bash
node --version
```
Expected: `v20.x.x` (or higher)

### 2. Check npm:
```bash
npm --version
```
Expected: `10.x.x` (or higher)

### 3. Check Git:
```bash
git --version
```
Expected: `git version 2.x.x`

### 4. Check VS Code:
- Open VS Code
- Should launch without errors

### 5. Check Accounts:
- [ ] Can log into github.com
- [ ] Can log into vercel.com
- [ ] Can log into supabase.com

---

## 📝 Understanding Your Tools

### The Tool Ecosystem:

```
Your Development Environment
│
├── VS Code (Your Workshop)
│   └── Where you write all your code
│
├── Node.js (The Engine)
│   └── Runs your JavaScript code
│
├── npm (The Tool Manager)
│   └── Installs additional tools/libraries
│
├── Git (The Time Machine)
│   └── Saves versions of your code
│
├── GitHub (The Cloud Storage)
│   └── Stores your code online
│
├── Vercel (The Publisher)
│   └── Makes your app available online
│
└── Supabase (The Database)
    └── Stores your app's data
```

### How They Work Together:

1. **Write code** in VS Code
2. **Run it** with Node.js
3. **Save versions** with Git
4. **Upload** to GitHub
5. **Deploy** with Vercel
6. **Store data** in Supabase

---

## 💡 Pro Tips for Beginners

### Terminal/Command Line Tips:
- **Don't be scared!** It's just a text-based way to control your computer
- **Copy-paste works**: Right-click to paste in terminal
- **Tab completion**: Type part of a filename and press Tab
- **Arrow keys**: Up arrow shows previous commands

### VS Code Tips:
- **Auto-save**: File → Auto Save (turn it on!)
- **Side panel**: Toggle with `Cmd+B` (Mac) or `Ctrl+B` (Windows)
- **Multiple files**: Click tabs to switch between files
- **Terminal**: Always available at the bottom

### General Tips:
- **Exact spelling matters**: `npm` not `NPM` or `Npm`
- **Spaces matter**: Sometimes there's a space, sometimes not
- **Case sensitive**: `myFile.js` is different from `MyFile.js`
- **Save often**: `Cmd+S` (Mac) or `Ctrl+S` (Windows)

---

## 🚨 Common Issues & Solutions

### Issue: "Permission denied" on Mac
**Solution**: Add `sudo` before the command:
```bash
sudo npm install -g something
```
Then enter your computer password.

### Issue: "Command not found"
**Solutions**:
1. Restart your terminal
2. Restart your computer
3. Reinstall the program

### Issue: Can't see file extensions
**Solution**:
- **Mac**: Finder → Preferences → Advanced → Show all filename extensions
- **Windows**: File Explorer → View → Check "File name extensions"

### Issue: VS Code terminal not working
**Solution**:
1. Close the terminal panel
2. View → Terminal to reopen
3. If still broken, restart VS Code

---

## ✅ Final Checklist

Before moving to the next tutorial, ensure:

### Software Installed:
- [ ] Node.js (verified with `node --version`)
- [ ] npm (verified with `npm --version`)
- [ ] Git (verified with `git --version`)
- [ ] VS Code (opens successfully)

### Accounts Created:
- [ ] GitHub (can log in)
- [ ] Vercel (can log in)
- [ ] Supabase (can log in)

### Git Configured:
- [ ] Name set with `git config --global user.name`
- [ ] Email set with `git config --global user.email`

### Understanding:
- [ ] Know how to open terminal/command prompt
- [ ] Know how to open VS Code
- [ ] Comfortable with basic terminal commands

---

## 🎉 Congratulations!

You've successfully set up your development environment! This is a huge first step. Many developers say that setting up the environment is one of the hardest parts, and you've just done it!

### What You've Accomplished:
✅ Installed professional development tools
✅ Created accounts for modern web services
✅ Configured your development environment
✅ Prepared everything needed to build apps

### What's Next:
In the next tutorial, we'll:
1. Create your first Next.js project
2. Connect it to GitHub
3. See your app running locally
4. Make your first code changes

---

## 📚 Extra Resources (Optional)

If you want to learn more:
- **VS Code Tutorial**: [VS Code Intro Videos](https://code.visualstudio.com/docs/getstarted/introvideos)
- **Git Basics**: [GitHub's Git Handbook](https://guides.github.com/introduction/git-handbook/)
- **Terminal Basics**: [Command Line Crash Course](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Command_line)

Remember: You don't need to master these to continue! We'll learn as we go.

---

➡️ **Next**: [02 - Project Setup](./02-project-setup.md)

**Need help?** Remember, every developer has been exactly where you are now. Getting stuck is part of learning!