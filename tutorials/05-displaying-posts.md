# Tutorial 05: Displaying Posts - Bringing Your App to Life 📖

## 🎯 Learning Objectives

By the end of this tutorial, you will:
- Create a Prisma client wrapper
- Query data from your database
- Display posts on your homepage
- Understand Server Components
- Create reusable React components

## ⏱️ Time Required: 40-45 minutes

## 📋 Prerequisites Check

Before starting, ensure:
- [ ] Database tables created in Supabase
- [ ] Prisma schema defined and pushed
- [ ] Some test data in your database
- [ ] Project running with `npm run dev`

---

## 🎓 Part 1: Understanding Server Components

### What are Server Components?

In Next.js App Router, components are **Server Components by default**.

Think of it like ordering food:
- **Server Component**: Kitchen prepares the meal completely, sends finished plate
- **Client Component**: You get ingredients and cook at your table

Benefits of Server Components:
- Can directly access database (secure!)
- No JavaScript sent to browser (faster!)
- SEO friendly (search engines can read)
- No loading states needed

### Server vs Client Components

```javascript
// Server Component (default)
// ✅ Can access database
// ✅ Runs on server
// ✅ No JavaScript to browser
async function ServerComponent() {
  const data = await database.query()  // Direct database access!
  return <div>{data}</div>
}

// Client Component (needs "use client")
// ✅ Can use hooks (useState, etc.)
// ✅ Can handle clicks
// ❌ Cannot directly access database
"use client"
function ClientComponent() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

---

## 🔧 Part 2: Creating Prisma Client Wrapper

### Why a Wrapper?

Prisma needs special handling in development to avoid creating too many connections.

### Step 1: Create lib Folder

In your project root (same level as app/):

```bash
mkdir lib
```

Your structure should look like:
```
full-stack-intro/
├── app/
├── lib/        ← New folder!
├── prisma/
├── public/
└── package.json
```

### Step 2: Create Prisma Client File

Create `lib/prisma.js`:

```javascript
// lib/prisma.js
// This creates a single Prisma instance for our entire app

import { PrismaClient } from '@prisma/client'

// Create a function to make Prisma Client
const prismaClientSingleton = () => {
  return new PrismaClient()
}

// Declare a variable to hold our Prisma instance
let prisma

// Check if we're in production or development
if (process.env.NODE_ENV === 'production') {
  // In production, create new instance
  prisma = prismaClientSingleton()
} else {
  // In development, reuse instance to avoid too many connections

  // If global prisma doesn't exist, create it
  if (!global.prismaGlobal) {
    global.prismaGlobal = prismaClientSingleton()
  }

  // Use the global instance
  prisma = global.prismaGlobal
}

// Export prisma so we can use it in our app
export default prisma
```

**🎯 What this does:**
- In production: Creates one Prisma instance
- In development: Reuses the same instance (prevents connection overload)
- Exports `prisma` for use everywhere

### Step 3: Save the File

Make sure to save! This wrapper is crucial for development.

---

## 📝 Part 3: Updating Your Homepage

### Step 1: Open app/page.js

Navigate to `app/page.js` in VS Code.

Current content looks something like:
```javascript
export default function Home() {
  return (
    <main>
      <h1>My First Full-Stack App!</h1>
    </main>
  )
}
```

### Step 2: Make it Async and Import Prisma

Replace the entire file with:

```javascript
// app/page.js
import prisma from '@/lib/prisma'
import styles from './page.module.css'

// Make the component async so we can fetch data
export default async function Home() {
  // Fetch all published posts from database
  const posts = await prisma.post.findMany({
    where: {
      published: true  // Only get published posts
    },
    include: {
      author: {
        select: {
          name: true,  // Include author's name
          email: true  // Include author's email
        }
      }
    },
    orderBy: {
      createdAt: 'desc'  // Newest posts first
    }
  })

  return (
    <main className={styles.main}>
      <h1>Blog Feed</h1>

      {/* Check if we have posts */}
      {posts.length === 0 ? (
        <p>No posts yet. Create your first post!</p>
      ) : (
        <div className={styles.grid}>
          {/* Map over each post and display it */}
          {posts.map((post) => (
            <article key={post.id} className={styles.card}>
              <h2>{post.title}</h2>
              <p>{post.content}</p>
              <small>
                By {post.author?.name || 'Anonymous'} •
                {new Date(post.createdAt).toLocaleDateString()}
              </small>
            </article>
          ))}
        </div>
      )}
    </main>
  )
}
```

**🎯 Breaking down the code:**

1. **Import Prisma**: Access our database client
2. **Async function**: Allows `await` for database queries
3. **Query posts**: Get all published posts with authors
4. **Display logic**: Show posts or "no posts" message
5. **Map function**: Create HTML for each post

### Step 3: Update Styles

Update `app/page.module.css` for better display:

```css
/* app/page.module.css */
.main {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
  min-height: 100vh;
}

.main h1 {
  margin-bottom: 2rem;
  color: #333;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
  width: 100%;
  max-width: 1200px;
}

.card {
  padding: 1.5rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.15);
}

.card h2 {
  margin: 0 0 1rem 0;
  color: #0070f3;
  font-size: 1.5rem;
}

.card p {
  margin: 0 0 1rem 0;
  color: #666;
  line-height: 1.5;
}

.card small {
  color: #999;
  font-size: 0.875rem;
}
```

### Step 4: View Your App

1. Make sure your dev server is running (`npm run dev`)
2. Go to http://localhost:3000
3. You should see your posts!

If you don't see posts:
1. Check Prisma Studio (`npx prisma studio`)
2. Make sure posts have `published: true`
3. Check for errors in terminal

---

## 🧩 Part 4: Creating a Reusable Post Component

### Step 1: Create Components Folder

```bash
mkdir app/components
```

### Step 2: Create Post Component

Create `app/components/Post.jsx`:

```javascript
// app/components/Post.jsx
import styles from './Post.module.css'

export default function Post({ post }) {
  // Format the date nicely
  const formattedDate = new Date(post.createdAt).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })

  return (
    <article className={styles.post}>
      <header className={styles.header}>
        <h2 className={styles.title}>{post.title}</h2>
        <div className={styles.meta}>
          <span className={styles.author}>
            ✍️ {post.author?.name || 'Anonymous'}
          </span>
          <span className={styles.date}>
            📅 {formattedDate}
          </span>
        </div>
      </header>

      <div className={styles.content}>
        {post.content || 'No content yet...'}
      </div>

      <footer className={styles.footer}>
        {post.published ? (
          <span className={styles.published}>✅ Published</span>
        ) : (
          <span className={styles.draft}>📝 Draft</span>
        )}
      </footer>
    </article>
  )
}
```

### Step 3: Create Post Styles

Create `app/components/Post.module.css`:

```css
/* app/components/Post.module.css */
.post {
  background: white;
  border: 1px solid #e1e1e1;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.post:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.header {
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #f0f0f0;
}

.title {
  margin: 0 0 0.5rem 0;
  color: #1a1a1a;
  font-size: 1.5rem;
  font-weight: 600;
  line-height: 1.3;
}

.meta {
  display: flex;
  gap: 1rem;
  font-size: 0.875rem;
  color: #666;
}

.author {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.date {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.content {
  margin: 1rem 0;
  color: #444;
  line-height: 1.6;
  font-size: 1rem;
}

.footer {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #f0f0f0;
}

.published {
  color: #10b981;
  font-size: 0.875rem;
  font-weight: 500;
}

.draft {
  color: #f59e0b;
  font-size: 0.875rem;
  font-weight: 500;
}
```

### Step 4: Update Homepage to Use Component

Update `app/page.js`:

```javascript
// app/page.js
import prisma from '@/lib/prisma'
import styles from './page.module.css'
import Post from './components/Post'

export default async function Home() {
  // Fetch all published posts from database
  const posts = await prisma.post.findMany({
    where: {
      published: true
    },
    include: {
      author: {
        select: {
          name: true,
          email: true
        }
      }
    },
    orderBy: {
      createdAt: 'desc'
    }
  })

  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <header className={styles.header}>
          <h1 className={styles.title}>📚 Blog Feed</h1>
          <p className={styles.subtitle}>
            Welcome to our blog! Check out the latest posts below.
          </p>
        </header>

        {posts.length === 0 ? (
          <div className={styles.empty}>
            <p>📝 No posts yet.</p>
            <p>Create your first post to get started!</p>
          </div>
        ) : (
          <div className={styles.grid}>
            {posts.map((post) => (
              <Post key={post.id} post={post} />
            ))}
          </div>
        )}
      </div>
    </main>
  )
}
```

### Step 5: Update Main Page Styles

Update `app/page.module.css`:

```css
/* app/page.module.css */
.main {
  min-height: 100vh;
  padding: 2rem;
  background: linear-gradient(to bottom, #f9fafb, #f3f4f6);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 3rem;
}

.title {
  font-size: 3rem;
  font-weight: bold;
  color: #1a1a1a;
  margin: 0 0 1rem 0;
}

.subtitle {
  font-size: 1.125rem;
  color: #666;
  margin: 0;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
}

.empty {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 12px;
  border: 2px dashed #e1e1e1;
}

.empty p {
  margin: 0.5rem 0;
  color: #666;
  font-size: 1.125rem;
}

.empty p:first-child {
  font-size: 1.5rem;
  margin-bottom: 1rem;
}
```

### Step 6: Test Your Display

1. Refresh http://localhost:3000
2. You should see beautifully styled posts!
3. If no posts appear, add more in Prisma Studio

---

## 🔍 Part 5: Adding More Test Data

Let's add more posts to see our grid in action!

### Step 1: Open Prisma Studio

```bash
npx prisma studio
```

### Step 2: Add Multiple Posts

Create at least 3-4 posts with:
- Different titles
- Various content lengths
- All marked as `published: true`
- Assigned to your test user

Example posts:
1. **Title**: "Getting Started with Next.js"
   **Content**: "Next.js is an amazing React framework that makes building full-stack apps a breeze!"

2. **Title**: "Why I Love Prisma"
   **Content**: "Prisma makes database interactions so much easier with its intuitive API."

3. **Title**: "My Journey Learning Web Development"
   **Content**: "Starting from zero, I'm now building full-stack applications!"

### Step 3: See the Magic

Refresh your homepage - watch your posts appear instantly!

---

## ✅ Progress Checkpoint

Let's verify everything works:

### Code Structure:
- [ ] `lib/prisma.js` created and configured
- [ ] `app/components/Post.jsx` created
- [ ] `app/page.js` fetches and displays posts
- [ ] Styles applied and looking good

### Functionality:
- [ ] Posts display on homepage
- [ ] Author names show correctly
- [ ] Dates formatted nicely
- [ ] Grid layout responsive

### Database:
- [ ] Multiple test posts created
- [ ] Posts marked as published
- [ ] Authors assigned to posts

---

## 🎯 What You've Accomplished

You've successfully:
1. ✅ Created a Prisma client wrapper
2. ✅ Queried real data from your database
3. ✅ Built a Server Component that fetches data
4. ✅ Created reusable React components
5. ✅ Styled your blog feed beautifully
6. ✅ Connected your frontend to your backend!

**This is a MAJOR milestone!** Your app now displays real data!

---

## 💡 Key Concepts Learned

### Next.js Concepts:
- **Server Components**: Run on server, can access database
- **Async Components**: Can await data before rendering
- **CSS Modules**: Scoped styles for components
- **Component Composition**: Building with reusable pieces

### Prisma Queries:
- `findMany()`: Get multiple records
- `where`: Filter records
- `include`: Get related data
- `orderBy`: Sort results
- `select`: Choose specific fields

### React Patterns:
- **Props**: Passing data to components
- **Map**: Rendering lists of items
- **Conditional Rendering**: Show different content based on data
- **Component Extraction**: Breaking UI into pieces

---

## 🚨 Common Issues & Solutions

### Issue: "Cannot find module '@/lib/prisma'"
**Solution**:
1. Make sure `lib` folder is at project root
2. Check the import uses `@/lib/prisma` not `./lib/prisma`
3. Restart dev server

### Issue: No posts showing
**Solutions**:
1. Check posts are `published: true` in Prisma Studio
2. Verify database has data
3. Check terminal for error messages
4. Try `npx prisma generate` again

### Issue: "PrismaClient is not a constructor"
**Solution**:
Run `npx prisma generate` to regenerate client

### Issue: Styles not applying
**Solutions**:
1. Make sure you're using `className` not `class`
2. Import styles at top of file
3. Check CSS module file names match

---

## 🎮 Bonus Challenges (Optional)

### Challenge 1: Add Post Count
Display total number of posts:
```javascript
<p>Showing {posts.length} posts</p>
```

### Challenge 2: Add Loading State
Create a loading component:
```javascript
export default function Loading() {
  return <div>Loading posts...</div>
}
```

### Challenge 3: Show Unpublished Posts
Add a section for drafts:
```javascript
const drafts = await prisma.post.findMany({
  where: { published: false }
})
```

---

## 📚 Understanding the Data Flow

Here's how your data travels:

```
1. User visits homepage
        ↓
2. Next.js runs Home component on server
        ↓
3. Component calls prisma.post.findMany()
        ↓
4. Prisma queries Supabase database
        ↓
5. Data returns to component
        ↓
6. Component renders HTML with data
        ↓
7. HTML sent to user's browser
        ↓
8. User sees posts!
```

All this happens in milliseconds! ⚡

---

## 🎉 Celebration Time!

Take a moment to appreciate what you've built:
- Real database queries
- Professional component structure
- Responsive design
- Server-side rendering
- Type-safe database access

**You're building a real app!** 🎊

---

## 📝 Next Steps Preview

In the next tutorial, we'll:
1. Create a form to add new posts
2. Build an API route to handle submissions
3. Learn about Client Components
4. Add real-time updates

Get ready to make your app interactive!

---

## 🔑 Key Takeaways

1. **Server Components are powerful**: Direct database access!
2. **Prisma makes queries simple**: JavaScript instead of SQL
3. **Component reusability matters**: Build once, use everywhere
4. **Styling enhances UX**: Good design makes apps pleasant

---

➡️ **Next**: [06 - Creating Posts](./06-creating-posts.md)

**Amazing work!** Your app is displaying real data. Ready to add interactivity?