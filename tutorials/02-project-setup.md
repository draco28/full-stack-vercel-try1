# Tutorial 02: Project Setup - Creating Your Next.js App 🚀

## 🎯 Learning Objectives

By the end of this tutorial, you will:
- Create your first Next.js application
- Understand the project structure
- Connect your project to GitHub
- See your app running locally
- Deploy to Vercel

## ⏱️ Time Required: 30-40 minutes

## 📋 Prerequisites Check

Before starting, ensure you have:
- [ ] Node.js installed (`node --version` works)
- [ ] VS Code installed and open
- [ ] Git configured with your name and email
- [ ] GitHub account created and verified
- [ ] Vercel account created

---

## 🎬 Part 1: Creating Your Next.js Project

### Understanding Next.js

**What is Next.js?**
Think of Next.js as a pre-built house foundation. Instead of building everything from scratch, Next.js gives you walls, plumbing, and electricity ready to go. You just need to add your rooms and decorations!

### Step 1: Open Your Workspace

1. **Create a projects folder** (if you don't have one):
   - Open your file explorer (Finder on Mac, File Explorer on Windows)
   - Navigate to your home directory or Documents
   - Create a new folder called `projects`

2. **Open VS Code**:
   - Launch VS Code
   - Click `File` → `Open Folder`
   - Navigate to your `projects` folder
   - Click `Select Folder` or `Open`

3. **Open the terminal in VS Code**:
   - Click `View` → `Terminal`
   - Or press `` Ctrl + ` `` (backtick key, usually above Tab)

### Step 2: Create the Next.js App

In your VS Code terminal, type this command:

```bash
npx create-next-app@latest full-stack-intro
```

**🎯 What's happening?**
- `npx`: Runs a package without installing it permanently
- `create-next-app`: The Next.js project creator
- `@latest`: Use the newest version
- `full-stack-intro`: Your project name

### Step 3: Answer the Setup Questions

You'll see several questions. Here's exactly what to choose:

```
✔ Would you like to use TypeScript? → No
✔ Would you like to use ESLint? → Yes
✔ Would you like to use Tailwind CSS? → No
✔ Would you like to use `src/` directory? → No
✔ Would you like to use App Router? → Yes
✔ Would you like to customize the default import alias? → No
```

**📝 Why these choices?**
- **No TypeScript**: Keeping it simple for beginners
- **Yes ESLint**: Helps catch errors
- **No Tailwind**: We'll use regular CSS
- **No src/**: Simpler structure
- **Yes App Router**: Modern Next.js way
- **No import alias**: Default is fine

Wait for installation to complete (1-2 minutes).

### Step 4: Navigate to Your Project

```bash
cd full-stack-intro
```

**🎯 What this does:**
- `cd` = "change directory"
- Moves you into your new project folder

### Step 5: Open Project in VS Code

Since you created the project inside your already-open folder:

1. Click `File` → `Open Folder`
2. Select the `full-stack-intro` folder
3. Click `Open`
4. If asked "Do you trust the authors?", click "Yes"

---

## 📁 Part 2: Understanding Your Project Structure

Your project should look like this:

```
full-stack-intro/
│
├── 📁 app/              ← Your app's pages and components
│   ├── favicon.ico      ← Browser tab icon
│   ├── globals.css      ← Styles for entire app
│   ├── layout.js        ← Common layout wrapper
│   └── page.js          ← Home page
│
├── 📁 public/           ← Static files (images, etc.)
│
├── 📁 node_modules/     ← Installed packages (don't edit!)
│
├── .eslintrc.json       ← Code quality rules
├── .gitignore          ← Files Git should ignore
├── jsconfig.json       ← JavaScript configuration
├── next.config.js      ← Next.js configuration
├── package-lock.json   ← Locked package versions
├── package.json        ← Project info & dependencies
└── README.md           ← Project documentation
```

### 🔍 Key Files Explained:

**app/page.js** - Your home page:
```javascript
// This is where users land when they visit your site
export default function Home() {
  return (
    <main>
      <h1>Welcome to my app!</h1>
    </main>
  )
}
```

**package.json** - Your project's ID card:
```json
{
  "name": "full-stack-intro",
  "scripts": {
    "dev": "next dev",     // Runs development server
    "build": "next build", // Builds for production
    "start": "next start"  // Starts production server
  }
}
```

---

## 🏃 Part 3: Running Your App Locally

### Step 1: Start the Development Server

In your VS Code terminal, run:

```bash
npm run dev
```

You should see:
```
- ready started server on 0.0.0.0:3000, url: http://localhost:3000
```

### Step 2: View Your App

1. Open your web browser
2. Go to: http://localhost:3000
3. You should see the Next.js welcome page!

**🎉 Congratulations!** Your app is running!

### Step 3: Make Your First Change

1. In VS Code, open `app/page.js`
2. Find the `<h1>` or main text
3. Change it to:

```javascript
export default function Home() {
  return (
    <main>
      <h1>My First Full-Stack App!</h1>
      <p>This is the beginning of something awesome.</p>
    </main>
  )
}
```

4. Save the file (`Cmd+S` or `Ctrl+S`)
5. Look at your browser - it updates automatically!

**💡 This is called "Hot Reload"** - changes appear instantly!

### Step 4: Stop the Server

When you're done:
- In the terminal, press `Ctrl + C`
- This stops the development server

---

## 🔗 Part 4: Connecting to GitHub

### Step 1: Initialize Git

Your project already has Git initialized! Let's verify:

```bash
git status
```

You should see something about "On branch main" and untracked files.

### Step 2: Create First Commit

Since you mentioned you already did this, but let's make sure:

```bash
git add .
git commit -m "Initial Next.js setup with custom home page"
```

**🎯 What this does:**
- `git add .`: Stages all files for commit
- `git commit -m`: Creates a snapshot with a message

### Step 3: Create GitHub Repository

1. **Go to GitHub.com**
2. **Click the "+" icon** (top right)
3. **Select "New repository"**
4. **Fill in details**:
   - Repository name: `full-stack-intro`
   - Description: "My first full-stack Next.js app"
   - Keep it Public
   - Don't initialize with README (we have one!)
5. **Click "Create repository"**

### Step 4: Connect Local to GitHub

GitHub will show you commands. Use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/full-stack-intro.git
git branch -M main
git push -u origin main
```

**⚠️ Replace YOUR_USERNAME with your actual GitHub username!**

### Step 5: Verify on GitHub

1. Refresh your GitHub repository page
2. You should see all your files!

---

## 🚀 Part 5: Deploy to Vercel

### Step 1: Import Project to Vercel

1. **Go to vercel.com**
2. **Click "Add New..."** → **"Project"**
3. **Import Git Repository**:
   - You should see your `full-stack-intro` repo
   - Click "Import"

### Step 2: Configure Project

1. **Project Name**: Leave as is or customize
2. **Framework Preset**: Should auto-detect "Next.js"
3. **Root Directory**: Leave as `./`
4. **Build Settings**: Leave defaults
5. **Environment Variables**: Skip for now

### Step 3: Deploy

1. **Click "Deploy"**
2. **Wait 1-2 minutes** (watch the build logs if curious!)
3. **Success!** You'll see confetti!

### Step 4: View Your Live App

1. Click the preview image or "Visit" button
2. Your app is now live on the internet!
3. Share the URL with friends and family!

Your URL will be something like:
`https://full-stack-intro-YOUR_USERNAME.vercel.app`

---

## ✅ Progress Checkpoint

Let's verify everything is working:

### Local Development:
- [ ] Can run `npm run dev`
- [ ] App loads at http://localhost:3000
- [ ] Changes to code appear instantly

### Git & GitHub:
- [ ] Code is committed to Git
- [ ] Repository visible on GitHub.com
- [ ] All files are uploaded

### Vercel Deployment:
- [ ] Project imported to Vercel
- [ ] Deployment successful
- [ ] Live URL works

---

## 🎯 What You've Accomplished

You've just:
1. ✅ Created a professional Next.js project
2. ✅ Customized your first React component
3. ✅ Used version control with Git
4. ✅ Published code to GitHub
5. ✅ Deployed a live website to the internet!

**This is HUGE!** Many people learning to code never get this far!

---

## 💡 Understanding the Development Flow

Here's your new workflow:

```
1. Make changes in VS Code
       ↓
2. Test locally (npm run dev)
       ↓
3. Commit to Git (git add . && git commit)
       ↓
4. Push to GitHub (git push)
       ↓
5. Vercel auto-deploys!
```

**The Magic**: Every time you push to GitHub, Vercel automatically updates your live site!

---

## 🚨 Common Issues & Solutions

### Issue: "Port 3000 is already in use"
**Solution**:
- Another app is using port 3000
- Stop it or use a different port:
```bash
npm run dev -- -p 3001
```

### Issue: "Permission denied" when pushing to GitHub
**Solution**:
- Make sure you're logged into GitHub
- Check your repository URL is correct
- You might need to set up SSH keys (advanced)

### Issue: Vercel deployment fails
**Solution**:
- Check build logs for errors
- Make sure all files are committed
- Ensure package.json is valid

### Issue: Changes not showing on live site
**Solution**:
1. Commit your changes: `git add . && git commit -m "Update"`
2. Push to GitHub: `git push`
3. Wait 1-2 minutes for Vercel to redeploy

---

## 📚 Key Concepts Learned

### Next.js Project Structure:
- **app/** folder contains your pages
- **public/** folder for static assets
- **package.json** manages dependencies

### Development Workflow:
- Local development with hot reload
- Version control with Git
- Collaboration via GitHub
- Automatic deployment with Vercel

### Commands You Now Know:
- `npx create-next-app` - Create Next.js projects
- `npm run dev` - Start development server
- `git add .` - Stage changes
- `git commit -m` - Save snapshot
- `git push` - Upload to GitHub

---

## 🎮 Bonus Challenges (Optional)

Want to explore more? Try these:

### Challenge 1: Customize Your Home Page
Add more content to `app/page.js`:
```javascript
<main>
  <h1>My Full-Stack Blog</h1>
  <p>Coming soon: Amazing blog posts!</p>
  <footer>Built with Next.js</footer>
</main>
```

### Challenge 2: Change Styles
Edit `app/globals.css` to change colors:
```css
body {
  background-color: #f0f0f0;
  color: #333;
}
```

### Challenge 3: Add a Favicon
Replace `app/favicon.ico` with your own icon!

---

## 🎉 Celebration Time!

You've completed the project setup! Take a moment to appreciate what you've done:

- You have a real web application
- It's live on the internet
- You're using professional tools
- You're ready to add features!

### Share Your Success:
- Show someone your live URL
- Post on social media: "I just deployed my first web app!"
- Take a screenshot for your portfolio

---

## 📝 Next Steps Preview

In the next tutorial, we'll:
1. Set up Supabase PostgreSQL database
2. Connect it to your project
3. Create database tables
4. Prepare for data storage

This is where it gets really exciting - we're about to add a real database to your app!

---

## 🔑 Important Notes to Remember

1. **Keep your terminal open**: We'll use it throughout
2. **Don't delete node_modules**: It's supposed to be huge!
3. **Commit often**: Save your progress regularly
4. **Ask for help**: Getting stuck is normal

---

➡️ **Next**: [03 - Database Setup with Supabase](./03-database-setup.md)

**Tip**: Take a break if needed! You've learned a lot. Come back fresh for the database setup.