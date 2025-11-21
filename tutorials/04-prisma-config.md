# Tutorial 04: Prisma Configuration & Schema 🔧

## 🎯 Learning Objectives

By the end of this tutorial, you will:
- Understand what an ORM is and why we use Prisma
- Install and configure Prisma for your project
- Create your database schema (tables)
- Run your first migration
- Explore your database with Prisma Studio

## ⏱️ Time Required: 35-40 minutes

## 📋 Prerequisites Check

Before starting, ensure:
- [ ] Supabase database is created
- [ ] `.env` file has your database URLs
- [ ] VS Code is open with your project
- [ ] Terminal is ready in VS Code

---

## 🎓 Part 1: Understanding Prisma

### What is an ORM?

**ORM = Object-Relational Mapping**

Imagine you speak English and need to communicate with someone who speaks French:
- **Without ORM**: You need to learn French (SQL)
- **With ORM**: You have a translator (Prisma)

Prisma translates JavaScript into database language (SQL) for you!

### Why Use Prisma?

**Without Prisma (Raw SQL)**:
```sql
SELECT * FROM posts WHERE author_id = 1 ORDER BY created_at DESC;
```

**With Prisma (JavaScript)**:
```javascript
const posts = await prisma.post.findMany({
  where: { authorId: 1 },
  orderBy: { createdAt: 'desc' }
})
```

Much friendlier, right? 😊

### What Prisma Does:

1. **Schema Definition**: Define your database structure in a simple file
2. **Type Safety**: Catches errors before they happen
3. **Migrations**: Updates your database structure safely
4. **Client Generation**: Creates JavaScript functions for database operations
5. **Visual Studio**: Browse your data with Prisma Studio

---

## 🔧 Part 2: Installing Prisma

### Step 1: Install Prisma as Development Dependency

In your VS Code terminal, run:

```bash
npm install prisma --save-dev
```

**🎯 What this does:**
- Installs Prisma CLI (Command Line Interface)
- `--save-dev` means it's only for development, not production
- Takes about 30 seconds

### Step 2: Initialize Prisma

Run this command:

```bash
npx prisma init
```

**You should see:**
```
✔ Your Prisma schema was created at prisma/schema.prisma
  You can now open it in your favorite editor.

Next steps:
1. Set the DATABASE_URL in the .env file to point to your database
2. Run prisma db pull to turn your database schema into a Prisma schema
3. Run prisma generate to generate the Prisma Client
```

### Step 3: Explore What Was Created

Prisma created a new folder:

```
your-project/
├── prisma/
│   └── schema.prisma  ← Your database blueprint
├── .env              ← Already exists with your URLs
└── ... other files
```

---

## 📝 Part 3: Configuring Prisma for Supabase

### Step 1: Open schema.prisma

1. In VS Code, navigate to `prisma/schema.prisma`
2. You'll see default content - we'll replace it!

### Step 2: Configure for Supabase

Replace the entire contents with:

```prisma
// This is your Prisma schema file
// Learn more: https://pris.ly/d/prisma-schema

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL_POOLED")
  directUrl = env("DIRECT_URL")
}
```

**🎯 What each part means:**

```prisma
generator client {
  provider = "prisma-client-js"  // Creates JavaScript functions
}

datasource db {
  provider  = "postgresql"        // We're using PostgreSQL
  url       = env("DATABASE_URL_POOLED")  // For app queries (pooled)
  directUrl = env("DIRECT_URL")           // For migrations (direct)
}
```

**💡 Important**: We use two URLs:
- `url`: For your app's queries (uses connection pooling)
- `directUrl`: For schema migrations (direct connection)

---

## 🏗️ Part 4: Creating Your Database Schema

### Understanding Our Blog Structure

We need two types of data:
1. **Users**: People who write posts
2. **Posts**: The blog posts themselves

Relationship: One user can write many posts

### Step 1: Add the User Model

Add this to your schema.prisma (after the datasource block):

```prisma
// User model - represents blog post authors
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

**🎯 Breaking down each line:**

```prisma
model User {
  id        Int      @id @default(autoincrement())
  // ↑ Unique identifier, increases automatically (1, 2, 3...)

  email     String   @unique
  // ↑ Email address, must be unique (no duplicates)

  name      String?
  // ↑ Optional name (? means optional)

  posts     Post[]
  // ↑ List of posts this user has written

  createdAt DateTime @default(now())
  // ↑ When user was created (automatic)

  updatedAt DateTime @updatedAt
  // ↑ Last update time (automatic)
}
```

### Step 2: Add the Post Model

Add this after the User model:

```prisma
// Post model - represents blog posts
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User?    @relation(fields: [authorId], references: [id])
  authorId  Int?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

**🎯 Breaking down the Post model:**

```prisma
model Post {
  id        Int      @id @default(autoincrement())
  // ↑ Unique post ID

  title     String
  // ↑ Post title (required)

  content   String?
  // ↑ Post content (optional for drafts)

  published Boolean  @default(false)
  // ↑ Is it published? (starts as draft)

  author    User?    @relation(fields: [authorId], references: [id])
  // ↑ Links to User who wrote it

  authorId  Int?
  // ↑ The ID of the author

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  // ↑ Timestamps (automatic)
}
```

### Step 3: Your Complete Schema

Your complete `prisma/schema.prisma` should look like:

```prisma
// This is your Prisma schema file
// Learn more: https://pris.ly/d/prisma-schema

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL_POOLED")
  directUrl = env("DIRECT_URL")
}

// User model - represents blog post authors
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

// Post model - represents blog posts
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User?    @relation(fields: [authorId], references: [id])
  authorId  Int?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Step 4: Save the File

Press `Cmd+S` (Mac) or `Ctrl+S` (Windows) to save!

---

## 🚀 Part 5: Creating Your Database Tables

### Step 1: Push Schema to Database

Run this command to create your tables:

```bash
npx prisma db push
```

**🎯 What happens:**
1. Prisma reads your schema
2. Connects to Supabase
3. Creates the User and Post tables
4. Sets up relationships

**You should see:**
```
Environment variables loaded from .env
Prisma schema loaded from prisma/schema.prisma
Datasource "db": PostgreSQL database "postgres" at "xxxxx.supabase.co:6543"

🚀 Your database is now in sync with your Prisma schema.

✔ Generated Prisma Client to ./node_modules/@prisma/client
```

**🎉 Success!** Your tables are created!

### Step 2: Verify in Supabase

1. Go to your Supabase dashboard
2. Click **"Table Editor"** in the sidebar
3. You should see:
   - `User` table
   - `Post` table

Click on each table to explore the columns!

---

## 🔬 Part 6: Exploring with Prisma Studio

### Step 1: Launch Prisma Studio

Run this command:

```bash
npx prisma studio
```

**Your browser will open** showing Prisma Studio at http://localhost:5555

### Step 2: Explore Prisma Studio

You'll see:
```
Models
├── User (0 records)
└── Post (0 records)
```

This is a visual database browser - like phpMyAdmin or TablePlus, but built-in!

### Step 3: Create Your First User

1. Click on **"User"**
2. Click **"Add record"**
3. Fill in:
   - email: `test@example.com`
   - name: `Test User`
4. Click **"Save 1 change"**

**🎉 You've created your first database record!**

### Step 4: Create Your First Post

1. Go back to models (click "Models" breadcrumb)
2. Click on **"Post"**
3. Click **"Add record"**
4. Fill in:
   - title: `My First Post`
   - content: `This is my first blog post!`
   - published: check the box (☑️)
   - author: Click and select the user you created
5. Click **"Save 1 change"**

### Step 5: View the Relationship

1. Go back to the User model
2. Click on your user
3. Notice the "posts" field now shows (1)
4. Click on it to see the connected post!

**This is the power of relational databases!**

### Step 6: Stop Prisma Studio

In your terminal, press `Ctrl+C` to stop Prisma Studio.

---

## 🔧 Part 7: Installing Prisma Client

### Step 1: Install Prisma Client

Run this command:

```bash
npm install @prisma/client
```

**🎯 What this does:**
- Installs the Prisma Client library
- This is what your app uses to talk to the database
- Different from the Prisma CLI we installed earlier

### Step 2: Generate Prisma Client

Run:

```bash
npx prisma generate
```

**You should see:**
```
✔ Generated Prisma Client to ./node_modules/@prisma/client
```

**🎯 What happened:**
- Prisma read your schema
- Generated JavaScript functions for each model
- Now you can use `prisma.user.create()`, `prisma.post.findMany()`, etc.

---

## ✅ Progress Checkpoint

Let's verify everything:

### Prisma Installation:
- [ ] Prisma CLI installed (`npx prisma --version` works)
- [ ] Prisma Client installed
- [ ] `prisma` folder exists with `schema.prisma`

### Schema Configuration:
- [ ] Schema has correct datasource configuration
- [ ] User model defined
- [ ] Post model defined
- [ ] Models have relationship

### Database:
- [ ] Tables created in Supabase
- [ ] Can see tables in Supabase Table Editor
- [ ] Test data created in Prisma Studio

### Generated Client:
- [ ] `npx prisma generate` succeeded
- [ ] No errors in terminal

---

## 🎯 What You've Accomplished

You've successfully:
1. ✅ Installed and configured Prisma ORM
2. ✅ Created a database schema
3. ✅ Pushed schema to Supabase
4. ✅ Created actual database tables
5. ✅ Added test data with Prisma Studio
6. ✅ Generated Prisma Client for your app

**This is huge!** You now have a fully functional database with an ORM!

---

## 💡 Key Concepts Learned

### Database Concepts:
- **Schema**: Blueprint for your database structure
- **Models**: Templates for different types of data
- **Relations**: How different data connects
- **Migration**: Updating database structure

### Prisma Concepts:
- **Prisma CLI**: Command-line tools for development
- **Prisma Client**: JavaScript library for queries
- **Prisma Studio**: Visual database browser
- **Schema file**: Defines your database structure

### Field Types:
- `Int`: Whole numbers (1, 2, 3)
- `String`: Text
- `Boolean`: True/False
- `DateTime`: Date and time
- `?`: Makes field optional

---

## 🚨 Common Issues & Solutions

### Issue: "Can't reach database server"
**Solutions**:
1. Check your `.env` file has correct URLs
2. Verify Supabase project is running
3. Check internet connection
4. Make sure password is correct

### Issue: "Environment variable not found: DATABASE_URL_POOLED"
**Solutions**:
1. Make sure `.env` file exists
2. Check variable names match exactly
3. Restart your terminal
4. Run from project root directory

### Issue: Prisma Studio won't open
**Solutions**:
1. Try a different port: `npx prisma studio --port 5556`
2. Check if another app uses port 5555
3. Close and reopen browser
4. Restart VS Code terminal

### Issue: "The table `User` does not exist"
**Solution**:
Run `npx prisma db push` again

---

## 🎮 Bonus Exercises (Optional)

### Exercise 1: Add More Test Data
In Prisma Studio:
1. Create 2 more users
2. Create 3 more posts
3. Assign posts to different users
4. Try editing and deleting records

### Exercise 2: Explore Schema Features
Try adding to your schema (then run `npx prisma db push`):
```prisma
model Category {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]
}
```

### Exercise 3: Query in Prisma Studio
1. Filter posts by published status
2. Sort users by creation date
3. Search for specific content

---

## 📚 Understanding the Flow

Here's what we've set up:

```
Your App Code
     ↓
Prisma Client (JavaScript functions)
     ↓
Prisma Schema (structure definition)
     ↓
PostgreSQL Database (Supabase)
     ↓
Actual Data Storage
```

When you code later:
1. You'll write JavaScript using Prisma Client
2. Prisma translates to SQL
3. SQL queries go to Supabase
4. Data comes back as JavaScript objects

---

## 🎉 Celebration Time!

You've just:
- Set up a professional ORM
- Created a real database schema
- Made actual database tables
- Added real data

**You're now database-ready!** 🎊

---

## 📝 Next Steps Preview

In the next tutorial, we'll:
1. Create a Prisma client wrapper
2. Query data from your Next.js app
3. Display posts on your homepage
4. See real data from your database!

This is where it gets exciting - your app will come alive with data!

---

## 🔑 Important Notes

1. **Always run `prisma generate` after schema changes**
2. **Use `prisma db push` for development**
3. **Use migrations for production (advanced)**
4. **Keep your schema.prisma as source of truth**

---

## 📋 Command Reference

Commands you've learned:
```bash
npx prisma init          # Initialize Prisma
npx prisma db push       # Create/update tables
npx prisma studio        # Visual database browser
npx prisma generate      # Generate client code
```

---

➡️ **Next**: [05 - Displaying Posts](./05-displaying-posts.md)

**Excellent work!** You've mastered database setup. Ready to display some data?