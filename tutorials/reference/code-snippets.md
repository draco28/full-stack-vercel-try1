# Code Snippets Reference 📝

## Complete Code Files for Quick Reference

All the important code from the tutorials in one place!

---

## 📁 Project Structure

```
full-stack-intro/
├── app/
│   ├── api/
│   │   └── posts/
│   │       ├── route.js
│   │       └── [id]/
│   │           └── route.js
│   ├── add-post/
│   │   ├── page.js
│   │   ├── page.module.css
│   │   ├── PostForm.js
│   │   └── PostForm.module.css
│   ├── components/
│   │   ├── DeleteButton.js
│   │   ├── DeleteButton.module.css
│   │   ├── Post.jsx
│   │   └── Post.module.css
│   ├── error.js
│   ├── error.module.css
│   ├── globals.css
│   ├── layout.js
│   ├── loading.js
│   ├── loading.module.css
│   ├── page.js
│   └── page.module.css
├── lib/
│   └── prisma.js
├── prisma/
│   └── schema.prisma
├── public/
├── .env
├── .gitignore
├── next.config.js
├── package.json
└── README.md
```

---

## 🔐 Environment Variables

### `.env`
```env
# Supabase Database URLs
DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.xxxxxxxxxxxxx.supabase.co:5432/postgres"
DATABASE_URL_POOLED="postgresql://postgres:[YOUR-PASSWORD]@db.xxxxxxxxxxxxx.supabase.co:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres:[YOUR-PASSWORD]@db.xxxxxxxxxxxxx.supabase.co:5432/postgres"
```

### `.gitignore`
```gitignore
# Dependencies
node_modules/

# Production
.next/
out/
build/
dist/

# Local env files
.env*.local
.env

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Misc
.DS_Store
*.pem

# IDE
.vscode/
.idea/
```

---

## 🗄️ Database Configuration

### `prisma/schema.prisma`
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL_POOLED")
  directUrl = env("DIRECT_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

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

### `lib/prisma.js`
```javascript
import { PrismaClient } from '@prisma/client'

const prismaClientSingleton = () => {
  return new PrismaClient()
}

let prisma

if (process.env.NODE_ENV === 'production') {
  prisma = prismaClientSingleton()
} else {
  if (!global.prismaGlobal) {
    global.prismaGlobal = prismaClientSingleton()
  }
  prisma = global.prismaGlobal
}

export default prisma
```

---

## 📄 Main Pages

### `app/page.js` - Homepage
```javascript
import prisma from '@/lib/prisma'
import styles from './page.module.css'
import Post from './components/Post'
import Link from 'next/link'

export default async function Home() {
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
          <Link href="/add-post" className={styles.createButton}>
            ✍️ Create New Post
          </Link>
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

### `app/add-post/page.js` - Add Post Page
```javascript
import styles from './page.module.css'
import Link from 'next/link'
import PostForm from './PostForm'

export default function AddPostPage() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <header className={styles.header}>
          <Link href="/" className={styles.backLink}>
            ← Back to Feed
          </Link>
          <h1 className={styles.title}>Create New Post</h1>
          <p className={styles.subtitle}>
            Share your thoughts with the world
          </p>
        </header>

        <PostForm />
      </div>
    </main>
  )
}
```

---

## 🧩 Components

### `app/components/Post.jsx`
```javascript
import styles from './Post.module.css'
import DeleteButton from './DeleteButton'

export default function Post({ post }) {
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
        <div className={styles.footerLeft}>
          {post.published ? (
            <span className={styles.published}>✅ Published</span>
          ) : (
            <span className={styles.draft}>📝 Draft</span>
          )}
        </div>
        <div className={styles.footerRight}>
          <DeleteButton postId={post.id} postTitle={post.title} />
        </div>
      </footer>
    </article>
  )
}
```

### `app/add-post/PostForm.js`
```javascript
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import styles from './PostForm.module.css'

export default function PostForm() {
  const [title, setTitle] = useState('')
  const [content, setContent] = useState('')
  const [authorName, setAuthorName] = useState('')
  const [authorEmail, setAuthorEmail] = useState('')
  const [isSubmitting, setIsSubmitting] = useState(false)
  const [error, setError] = useState('')

  const router = useRouter()

  const handleSubmit = async (e) => {
    e.preventDefault()
    setIsSubmitting(true)
    setError('')

    try {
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

      const newPost = await response.json()

      router.push('/')
      router.refresh()

    } catch (err) {
      setError(err.message)
      setIsSubmitting(false)
    }
  }

  return (
    <form onSubmit={handleSubmit} className={styles.form}>
      {error && (
        <div className={styles.error}>
          ⚠️ {error}
        </div>
      )}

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

### `app/components/DeleteButton.js`
```javascript
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import styles from './DeleteButton.module.css'

export default function DeleteButton({ postId, postTitle }) {
  const [isDeleting, setIsDeleting] = useState(false)
  const [showConfirm, setShowConfirm] = useState(false)
  const router = useRouter()

  const handleDelete = async () => {
    setIsDeleting(true)

    try {
      const response = await fetch(`/api/posts/${postId}`, {
        method: 'DELETE',
      })

      if (!response.ok) {
        throw new Error('Failed to delete post')
      }

      router.refresh()

    } catch (error) {
      console.error('Delete error:', error)
      alert('Failed to delete post. Please try again.')
      setIsDeleting(false)
      setShowConfirm(false)
    }
  }

  if (showConfirm) {
    return (
      <div className={styles.confirmContainer}>
        <p className={styles.confirmText}>Delete "{postTitle}"?</p>
        <div className={styles.confirmButtons}>
          <button
            onClick={handleDelete}
            disabled={isDeleting}
            className={styles.confirmDelete}
          >
            {isDeleting ? 'Deleting...' : 'Yes, Delete'}
          </button>
          <button
            onClick={() => setShowConfirm(false)}
            disabled={isDeleting}
            className={styles.cancelButton}
          >
            Cancel
          </button>
        </div>
      </div>
    )
  }

  return (
    <button
      onClick={() => setShowConfirm(true)}
      className={styles.deleteButton}
      title="Delete post"
    >
      🗑️ Delete
    </button>
  )
}
```

---

## 🔌 API Routes

### `app/api/posts/route.js`
```javascript
import { NextResponse } from 'next/server'
import prisma from '@/lib/prisma'

export async function POST(request) {
  try {
    const body = await request.json()
    const { title, content, authorName, authorEmail } = body

    if (!title || !content || !authorName || !authorEmail) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }

    let user = await prisma.user.findUnique({
      where: { email: authorEmail }
    })

    if (!user) {
      user = await prisma.user.create({
        data: {
          email: authorEmail,
          name: authorName,
        }
      })
    }

    const post = await prisma.post.create({
      data: {
        title,
        content,
        published: true,
        authorId: user.id,
      },
      include: {
        author: true,
      }
    })

    return NextResponse.json(post, { status: 201 })

  } catch (error) {
    console.error('Error creating post:', error)
    return NextResponse.json(
      { error: 'Failed to create post' },
      { status: 500 }
    )
  }
}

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

### `app/api/posts/[id]/route.js`
```javascript
import { NextResponse } from 'next/server'
import prisma from '@/lib/prisma'

export async function GET(request, { params }) {
  try {
    const postId = parseInt(params.id)

    const post = await prisma.post.findUnique({
      where: { id: postId },
      include: {
        author: {
          select: {
            name: true,
            email: true,
          }
        }
      }
    })

    if (!post) {
      return NextResponse.json(
        { error: 'Post not found' },
        { status: 404 }
      )
    }

    return NextResponse.json(post)

  } catch (error) {
    console.error('Error fetching post:', error)
    return NextResponse.json(
      { error: 'Failed to fetch post' },
      { status: 500 }
    )
  }
}

export async function DELETE(request, { params }) {
  try {
    const postId = parseInt(params.id)

    const post = await prisma.post.findUnique({
      where: { id: postId }
    })

    if (!post) {
      return NextResponse.json(
        { error: 'Post not found' },
        { status: 404 }
      )
    }

    await prisma.post.delete({
      where: { id: postId }
    })

    return NextResponse.json(
      { message: 'Post deleted successfully' },
      { status: 200 }
    )

  } catch (error) {
    console.error('Error deleting post:', error)
    return NextResponse.json(
      { error: 'Failed to delete post' },
      { status: 500 }
    )
  }
}

export async function PUT(request, { params }) {
  try {
    const postId = parseInt(params.id)
    const body = await request.json()
    const { title, content, published } = body

    const updatedPost = await prisma.post.update({
      where: { id: postId },
      data: {
        title: title || undefined,
        content: content || undefined,
        published: published !== undefined ? published : undefined,
      },
      include: {
        author: true,
      }
    })

    return NextResponse.json(updatedPost)

  } catch (error) {
    console.error('Error updating post:', error)
    return NextResponse.json(
      { error: 'Failed to update post' },
      { status: 500 }
    )
  }
}
```

---

## 📦 Package Configuration

### `package.json`
```json
{
  "name": "full-stack-intro",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "prisma generate && next build",
    "start": "next start",
    "lint": "next lint",
    "postinstall": "prisma generate"
  },
  "dependencies": {
    "@prisma/client": "^5.0.0",
    "next": "14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "eslint": "^8.0.0",
    "eslint-config-next": "14.0.0",
    "prisma": "^5.0.0"
  }
}
```

---

## 🖥️ Terminal Commands

### Initial Setup
```bash
# Create Next.js app
npx create-next-app@latest full-stack-intro

# Navigate to project
cd full-stack-intro

# Install Prisma
npm install prisma --save-dev
npm install @prisma/client

# Initialize Prisma
npx prisma init
```

### Database Commands
```bash
# Push schema to database
npx prisma db push

# Generate Prisma Client
npx prisma generate

# Open Prisma Studio
npx prisma studio

# Pull database schema
npx prisma db pull

# Reset database
npx prisma db push --force-reset
```

### Development Commands
```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

### Git Commands
```bash
# Initialize git
git init

# Add all files
git add .

# Commit changes
git commit -m "Your message"

# Add remote repository
git remote add origin https://github.com/username/repo.git

# Push to GitHub
git push -u origin main

# Check status
git status

# Pull latest changes
git pull origin main
```

---

## 🎨 Common Patterns

### Fetching Data (Server Component)
```javascript
export default async function Page() {
  const data = await prisma.model.findMany({
    where: { /* conditions */ },
    include: { /* relations */ },
    orderBy: { /* sorting */ },
  })

  return <div>{/* render data */}</div>
}
```

### Form Handling (Client Component)
```javascript
'use client'

import { useState } from 'react'

export default function Form() {
  const [value, setValue] = useState('')

  const handleSubmit = async (e) => {
    e.preventDefault()

    const response = await fetch('/api/endpoint', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ value }),
    })

    if (response.ok) {
      // Handle success
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={value}
        onChange={(e) => setValue(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  )
}
```

### API Route Pattern
```javascript
import { NextResponse } from 'next/server'

export async function METHOD(request) {
  try {
    // Your logic here
    return NextResponse.json(data, { status: 200 })
  } catch (error) {
    return NextResponse.json(
      { error: 'Error message' },
      { status: 500 }
    )
  }
}
```

---

➡️ [Back to Tutorials](../)