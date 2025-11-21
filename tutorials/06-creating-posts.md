# Tutorial 06: Creating Posts - Making Your App Interactive ✍️

## 🎯 Learning Objectives

By the end of this tutorial, you will:
- Build a form to create new posts
- Understand Client Components and when to use them
- Create your first API route
- Handle form submissions
- Implement real-time updates with router refresh

## ⏱️ Time Required: 45-50 minutes

## 📋 Prerequisites Check

Before starting, ensure:
- [ ] Posts displaying on homepage
- [ ] Prisma client configured
- [ ] Dev server running
- [ ] Some test data in database

---

## 🎓 Part 1: Understanding Client vs Server Components

### When Do We Need Client Components?

Server Components are great, but they can't:
- Handle user clicks
- Use browser APIs
- Manage form inputs
- Use React hooks (useState, useEffect)

For creating posts, we need:
- Input fields (user typing)
- Submit button (user clicking)
- Form state (tracking values)

**This requires a Client Component!**

### The Division of Labor

```
Page Structure:
┌─────────────────────────────┐
│  Add Post Page              │ ← Server Component
│  ┌───────────────────────┐  │   (Can fetch data)
│  │  Post Form            │  │ ← Client Component
│  │  • Input fields       │  │   (Handles interaction)
│  │  • Submit button      │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

---

## 📄 Part 2: Creating the Add Post Page

### Step 1: Create Add-Post Route

Create a new folder and file:

```bash
mkdir app/add-post
touch app/add-post/page.js
```

### Step 2: Create the Page Component

Create `app/add-post/page.js`:

```javascript
// app/add-post/page.js
import styles from './page.module.css'
import Link from 'next/link'
import PostForm from './PostForm'

// This is a Server Component (default)
export default function AddPostPage() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        {/* Header with back link */}
        <header className={styles.header}>
          <Link href="/" className={styles.backLink}>
            ← Back to Feed
          </Link>
          <h1 className={styles.title}>Create New Post</h1>
          <p className={styles.subtitle}>
            Share your thoughts with the world
          </p>
        </header>

        {/* The form component (will be client component) */}
        <PostForm />
      </div>
    </main>
  )
}
```

### Step 3: Add Page Styles

Create `app/add-post/page.module.css`:

```css
/* app/add-post/page.module.css */
.main {
  min-height: 100vh;
  padding: 2rem;
  background: linear-gradient(to bottom, #f9fafb, #f3f4f6);
}

.container {
  max-width: 800px;
  margin: 0 auto;
}

.header {
  margin-bottom: 2rem;
}

.backLink {
  display: inline-block;
  color: #0070f3;
  text-decoration: none;
  margin-bottom: 1rem;
  font-size: 0.95rem;
  transition: opacity 0.2s;
}

.backLink:hover {
  opacity: 0.8;
}

.title {
  font-size: 2.5rem;
  font-weight: bold;
  color: #1a1a1a;
  margin: 0 0 0.5rem 0;
}

.subtitle {
  font-size: 1.125rem;
  color: #666;
  margin: 0;
}
```

---

## 📝 Part 3: Building the Post Form Component

### Step 1: Create the Form Component

Create `app/add-post/PostForm.js`:

```javascript
// app/add-post/PostForm.js
'use client'  // This makes it a Client Component!

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import styles from './PostForm.module.css'

export default function PostForm() {
  // State to track form inputs
  const [title, setTitle] = useState('')
  const [content, setContent] = useState('')
  const [authorName, setAuthorName] = useState('')
  const [authorEmail, setAuthorEmail] = useState('')
  const [isSubmitting, setIsSubmitting] = useState(false)
  const [error, setError] = useState('')

  // Router for navigation
  const router = useRouter()

  // Handle form submission
  const handleSubmit = async (e) => {
    e.preventDefault()  // Prevent page reload
    setIsSubmitting(true)
    setError('')

    try {
      // Send data to our API route
      const response = await fetch('/api/posts', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          title,
          content,
          authorName,
          authorEmail,
        }),
      })

      if (!response.ok) {
        throw new Error('Failed to create post')
      }

      // Get the created post
      const newPost = await response.json()

      // Redirect to homepage
      router.push('/')
      router.refresh()  // Refresh to show new post

    } catch (err) {
      setError(err.message)
      setIsSubmitting(false)
    }
  }

  return (
    <form onSubmit={handleSubmit} className={styles.form}>
      {/* Error message */}
      {error && (
        <div className={styles.error}>
          ⚠️ {error}
        </div>
      )}

      {/* Post fields */}
      <div className={styles.group}>
        <label htmlFor="title" className={styles.label}>
          Post Title *
        </label>
        <input
          type="text"
          id="title"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          className={styles.input}
          placeholder="Enter your post title..."
          required
          disabled={isSubmitting}
        />
      </div>

      <div className={styles.group}>
        <label htmlFor="content" className={styles.label}>
          Content *
        </label>
        <textarea
          id="content"
          value={content}
          onChange={(e) => setContent(e.target.value)}
          className={styles.textarea}
          placeholder="Write your post content..."
          rows="8"
          required
          disabled={isSubmitting}
        />
      </div>

      {/* Author fields */}
      <div className={styles.divider}>
        <span>Author Information</span>
      </div>

      <div className={styles.row}>
        <div className={styles.group}>
          <label htmlFor="authorName" className={styles.label}>
            Your Name *
          </label>
          <input
            type="text"
            id="authorName"
            value={authorName}
            onChange={(e) => setAuthorName(e.target.value)}
            className={styles.input}
            placeholder="John Doe"
            required
            disabled={isSubmitting}
          />
        </div>

        <div className={styles.group}>
          <label htmlFor="authorEmail" className={styles.label}>
            Your Email *
          </label>
          <input
            type="email"
            id="authorEmail"
            value={authorEmail}
            onChange={(e) => setAuthorEmail(e.target.value)}
            className={styles.input}
            placeholder="john@example.com"
            required
            disabled={isSubmitting}
          />
        </div>
      </div>

      {/* Submit button */}
      <button
        type="submit"
        disabled={isSubmitting}
        className={styles.button}
      >
        {isSubmitting ? 'Creating...' : 'Create Post'}
      </button>
    </form>
  )
}
```

### Step 2: Style the Form

Create `app/add-post/PostForm.module.css`:

```css
/* app/add-post/PostForm.module.css */
.form {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.error {
  background: #fee;
  color: #c00;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  border: 1px solid #fcc;
}

.group {
  margin-bottom: 1.5rem;
}

.label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
  font-size: 0.95rem;
}

.input,
.textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s;
  font-family: inherit;
}

.input:focus,
.textarea:focus {
  outline: none;
  border-color: #0070f3;
  box-shadow: 0 0 0 3px rgba(0, 112, 243, 0.1);
}

.input:disabled,
.textarea:disabled {
  background: #f5f5f5;
  cursor: not-allowed;
}

.textarea {
  resize: vertical;
  min-height: 120px;
}

.divider {
  margin: 2rem 0 1.5rem;
  text-align: center;
  position: relative;
}

.divider span {
  background: white;
  padding: 0 1rem;
  color: #666;
  font-size: 0.9rem;
  position: relative;
}

.divider::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #e0e0e0;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

@media (max-width: 640px) {
  .row {
    grid-template-columns: 1fr;
  }
}

.button {
  width: 100%;
  padding: 1rem;
  background: #0070f3;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.button:hover:not(:disabled) {
  background: #0051cc;
}

.button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
```

---

## 🔌 Part 4: Creating the API Route

### Understanding API Routes

API Routes handle backend logic:
- Receive data from forms
- Process and validate
- Save to database
- Return response

### Step 1: Create API Folder Structure

```bash
mkdir -p app/api/posts
```

### Step 2: Create the API Route

Create `app/api/posts/route.js`:

```javascript
// app/api/posts/route.js
import { NextResponse } from 'next/server'
import prisma from '@/lib/prisma'

// Handle POST requests to create a new post
export async function POST(request) {
  try {
    // Get data from request body
    const body = await request.json()
    const { title, content, authorName, authorEmail } = body

    // Validate required fields
    if (!title || !content || !authorName || !authorEmail) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }

    // Check if user exists or create new one
    let user = await prisma.user.findUnique({
      where: { email: authorEmail }
    })

    if (!user) {
      // Create new user if doesn't exist
      user = await prisma.user.create({
        data: {
          email: authorEmail,
          name: authorName,
        }
      })
    }

    // Create the post
    const post = await prisma.post.create({
      data: {
        title,
        content,
        published: true,  // Auto-publish for now
        authorId: user.id,
      },
      include: {
        author: true,  // Include author in response
      }
    })

    // Return the created post
    return NextResponse.json(post, { status: 201 })

  } catch (error) {
    console.error('Error creating post:', error)
    return NextResponse.json(
      { error: 'Failed to create post' },
      { status: 500 }
    )
  }
}

// Handle GET requests to fetch all posts
export async function GET() {
  try {
    const posts = await prisma.post.findMany({
      where: {
        published: true,
      },
      include: {
        author: {
          select: {
            name: true,
            email: true,
          }
        }
      },
      orderBy: {
        createdAt: 'desc'
      }
    })

    return NextResponse.json(posts)

  } catch (error) {
    console.error('Error fetching posts:', error)
    return NextResponse.json(
      { error: 'Failed to fetch posts' },
      { status: 500 }
    )
  }
}
```

**🎯 What this API route does:**

1. **POST function**: Creates new posts
   - Validates input data
   - Finds or creates user
   - Creates post in database
   - Returns created post

2. **GET function**: Fetches all posts
   - Queries published posts
   - Includes author info
   - Returns as JSON

---

## 🔗 Part 5: Adding Navigation

### Step 1: Update Homepage with Link

Update `app/page.js` to add a "Create Post" button:

```javascript
// app/page.js (add this import at top)
import Link from 'next/link'

// Then in your return statement, add this after the header:
<header className={styles.header}>
  <h1 className={styles.title}>📚 Blog Feed</h1>
  <p className={styles.subtitle}>
    Welcome to our blog! Check out the latest posts below.
  </p>

  {/* Add this link */}
  <Link href="/add-post" className={styles.createButton}>
    ✍️ Create New Post
  </Link>
</header>
```

### Step 2: Style the Button

Add to `app/page.module.css`:

```css
.createButton {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 0.75rem 1.5rem;
  background: #0070f3;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: 500;
  transition: background 0.2s;
}

.createButton:hover {
  background: #0051cc;
}
```

---

## 🧪 Part 6: Testing Your Creation Flow

### Step 1: Start Your Dev Server

```bash
npm run dev
```

### Step 2: Test the Flow

1. Go to http://localhost:3000
2. Click "Create New Post"
3. Fill in the form:
   - Title: "My First Created Post"
   - Content: "This post was created through the form!"
   - Name: Your name
   - Email: your@email.com
4. Click "Create Post"
5. You should redirect to homepage with new post!

### Step 3: Verify in Database

```bash
npx prisma studio
```

Check:
- New post exists
- User was created/found
- Post is linked to user

---

## ✅ Progress Checkpoint

Verify these work:

### Navigation:
- [ ] "Create New Post" button on homepage
- [ ] Back link on create page
- [ ] Form displays correctly

### Form Functionality:
- [ ] All fields accept input
- [ ] Submit button works
- [ ] Loading state during submission
- [ ] Error messages display

### API & Database:
- [ ] Post creates successfully
- [ ] User created if new
- [ ] Redirect after creation
- [ ] New post appears on homepage

---

## 🎯 What You've Accomplished

You've successfully:
1. ✅ Built an interactive form with React hooks
2. ✅ Created your first API route
3. ✅ Handled form submissions
4. ✅ Implemented data validation
5. ✅ Connected frontend to backend
6. ✅ Added real-time updates

**You can now CREATE data in your app!** 🎉

---

## 💡 Key Concepts Learned

### Client Component Concepts:
- `'use client'` directive
- React hooks (useState)
- Event handlers
- Form submission
- Controlled inputs

### API Routes:
- Creating endpoints
- Handling different HTTP methods
- Request/Response cycle
- Data validation
- Error handling

### Full-Stack Flow:
```
User fills form → Submit → API Route → Database → Response → UI Update
```

---

## 🚨 Common Issues & Solutions

### Issue: "Failed to create post" error
**Solutions**:
1. Check all fields are filled
2. Verify email format is valid
3. Check console for specific errors
4. Ensure database is connected

### Issue: Post doesn't appear after creation
**Solutions**:
1. Make sure `router.refresh()` is called
2. Check post is marked as `published: true`
3. Verify redirect happens

### Issue: "fetch failed" error
**Solutions**:
1. Check API route path is correct
2. Ensure dev server is running
3. Check network tab for details

### Issue: Form doesn't submit
**Solutions**:
1. Check console for JavaScript errors
2. Verify all required fields have values
3. Make sure button type is "submit"

---

## 🎮 Bonus Features (Optional)

### Feature 1: Add Draft Option

Add a checkbox for saving as draft:

```javascript
const [isDraft, setIsDraft] = useState(false)

// In form:
<label>
  <input
    type="checkbox"
    checked={isDraft}
    onChange={(e) => setIsDraft(e.target.checked)}
  />
  Save as draft
</label>

// In API call:
published: !isDraft
```

### Feature 2: Success Message

Show success before redirect:

```javascript
const [success, setSuccess] = useState(false)

// After successful creation:
setSuccess(true)
setTimeout(() => {
  router.push('/')
}, 2000)

// In JSX:
{success && <div className={styles.success}>Post created!</div>}
```

### Feature 3: Rich Text Editor

Research and implement a rich text editor for content field!

---

## 📚 Understanding State Management

### Form State Flow:

```
1. User types → onChange event
       ↓
2. setState updates value
       ↓
3. Component re-renders
       ↓
4. Input shows new value
       ↓
5. Submit sends all state values
```

### Why Controlled Components?

- Single source of truth
- Easy validation
- Simple to reset
- Predictable behavior

---

## 🎉 Celebration Moment!

You've built:
- A full create operation
- Frontend-to-backend flow
- Interactive user interface
- Professional form handling

**Your app is now truly interactive!** 🎊

---

## 📝 Next Steps Preview

In the next tutorial, we'll:
1. Add delete functionality
2. Create delete buttons
3. Handle confirmations
4. Update UI after deletion

Almost there - one more CRUD operation to go!

---

## 🔑 Key Takeaways

1. **Client Components handle interactivity**
2. **API Routes process backend logic**
3. **Forms need validation and error handling**
4. **Router refresh updates Server Components**

---

➡️ **Next**: [07 - Deleting Posts](./07-deleting-posts.md)

**Fantastic progress!** You can now create content in your app!