# Tutorial 07: Deleting Posts - Completing CRUD Operations 🗑️

## 🎯 Learning Objectives

By the end of this tutorial, you will:
- Add delete functionality to posts
- Create a delete button component
- Handle DELETE API requests
- Implement confirmation dialogs
- Update UI after deletion
- Complete your CRUD operations

## ⏱️ Time Required: 35-40 minutes

## 📋 Prerequisites Check

Before starting, ensure:
- [ ] Posts displaying correctly
- [ ] Create post functionality working
- [ ] API routes configured
- [ ] Several posts in database

---

## 🎓 Part 1: Understanding Delete Operations

### Delete Flow Overview

```
User clicks delete → Confirmation → API call → Database delete → UI update
```

### Security Considerations

In a real app, you'd want:
- Authentication (only delete your own posts)
- Authorization checks
- Soft deletes (mark as deleted vs. permanent)

For learning, we'll keep it simple but secure!

---

## 🔘 Part 2: Creating Delete Button Component

### Step 1: Create Delete Button

Create `app/components/DeleteButton.js`:

```javascript
// app/components/DeleteButton.js
'use client'  // Client component for interactivity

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

      // Refresh the page to show updated list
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

### Step 2: Style the Delete Button

Create `app/components/DeleteButton.module.css`:

```css
/* app/components/DeleteButton.module.css */
.deleteButton {
  padding: 0.5rem 1rem;
  background: #fff;
  color: #dc2626;
  border: 1px solid #dc2626;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
}

.deleteButton:hover {
  background: #dc2626;
  color: white;
}

.confirmContainer {
  background: #fff3cd;
  border: 1px solid #ffc107;
  border-radius: 6px;
  padding: 1rem;
}

.confirmText {
  margin: 0 0 1rem 0;
  color: #856404;
  font-weight: 500;
}

.confirmButtons {
  display: flex;
  gap: 0.5rem;
}

.confirmDelete {
  padding: 0.5rem 1rem;
  background: #dc2626;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.confirmDelete:hover:not(:disabled) {
  background: #b91c1c;
}

.confirmDelete:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.cancelButton {
  padding: 0.5rem 1rem;
  background: #6c757d;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.cancelButton:hover:not(:disabled) {
  background: #5a6268;
}

.cancelButton:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

---

## 🔧 Part 3: Updating Post Component

### Step 1: Add Delete Button to Posts

Update `app/components/Post.jsx`:

```javascript
// app/components/Post.jsx
import styles from './Post.module.css'
import DeleteButton from './DeleteButton'  // Add this import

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

        {/* Add delete button */}
        <div className={styles.footerRight}>
          <DeleteButton postId={post.id} postTitle={post.title} />
        </div>
      </footer>
    </article>
  )
}
```

### Step 2: Update Post Styles

Add to `app/components/Post.module.css`:

```css
/* Add these styles to existing Post.module.css */
.footer {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footerLeft {
  display: flex;
  align-items: center;
}

.footerRight {
  display: flex;
  align-items: center;
}
```

---

## 🔌 Part 4: Creating Delete API Route

### Step 1: Create Dynamic API Route

Create `app/api/posts/[id]/route.js`:

```javascript
// app/api/posts/[id]/route.js
import { NextResponse } from 'next/server'
import prisma from '@/lib/prisma'

// Handle GET request for a single post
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

// Handle DELETE request
export async function DELETE(request, { params }) {
  try {
    const postId = parseInt(params.id)

    // Check if post exists
    const post = await prisma.post.findUnique({
      where: { id: postId }
    })

    if (!post) {
      return NextResponse.json(
        { error: 'Post not found' },
        { status: 404 }
      )
    }

    // Delete the post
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

// Handle PUT request for updating
export async function PUT(request, { params }) {
  try {
    const postId = parseInt(params.id)
    const body = await request.json()
    const { title, content, published } = body

    // Update the post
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

**🎯 What this does:**
- `GET`: Fetch single post
- `DELETE`: Delete a post
- `PUT`: Update a post (bonus!)

---

## 🧪 Part 5: Testing Delete Functionality

### Step 1: Test the Flow

1. Go to http://localhost:3000
2. Find a post you want to delete
3. Click the "Delete" button
4. Confirm deletion
5. Post should disappear!

### Step 2: Verify in Database

```bash
npx prisma studio
```

Check that the deleted post is gone from the Post table.

### Step 3: Test Error Handling

Try:
1. Deleting the same post twice (should fail gracefully)
2. Checking network tab for proper status codes

---

## 🎨 Part 6: Enhancing the User Experience

### Adding Toast Notifications (Optional)

Create `app/components/Toast.js`:

```javascript
// app/components/Toast.js
'use client'

import { useEffect } from 'react'
import styles from './Toast.module.css'

export default function Toast({ message, type = 'success', onClose }) {
  useEffect(() => {
    const timer = setTimeout(() => {
      onClose()
    }, 3000)

    return () => clearTimeout(timer)
  }, [onClose])

  return (
    <div className={`${styles.toast} ${styles[type]}`}>
      <span className={styles.icon}>
        {type === 'success' ? '✅' : '⚠️'}
      </span>
      <span className={styles.message}>{message}</span>
      <button onClick={onClose} className={styles.close}>
        ×
      </button>
    </div>
  )
}
```

Create `app/components/Toast.module.css`:

```css
/* app/components/Toast.module.css */
.toast {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  background: white;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  gap: 0.75rem;
  animation: slideIn 0.3s ease;
  z-index: 1000;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.success {
  border-left: 4px solid #10b981;
}

.error {
  border-left: 4px solid #ef4444;
}

.icon {
  font-size: 1.25rem;
}

.message {
  flex: 1;
  color: #333;
}

.close {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #999;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close:hover {
  color: #333;
}
```

---

## ✅ Progress Checkpoint

Verify everything works:

### Delete Functionality:
- [ ] Delete button appears on posts
- [ ] Confirmation dialog shows
- [ ] Post deletes successfully
- [ ] UI updates after deletion

### API Routes:
- [ ] DELETE endpoint works
- [ ] Proper error handling
- [ ] Status codes correct

### User Experience:
- [ ] Smooth interactions
- [ ] Clear feedback
- [ ] No console errors

---

## 🎯 What You've Accomplished

You've successfully:
1. ✅ Implemented delete functionality
2. ✅ Created confirmation dialogs
3. ✅ Built dynamic API routes
4. ✅ Handled edge cases
5. ✅ Completed CRUD operations!

**Your app now has CREATE, READ, and DELETE!** 🎉

---

## 💡 Key Concepts Learned

### Dynamic Routes:
- `[id]` folder creates dynamic segments
- Access via `params.id`
- Handles individual resources

### HTTP Methods:
- GET: Retrieve data
- POST: Create data
- PUT: Update data
- DELETE: Remove data

### User Experience:
- Confirmation prevents accidents
- Loading states show progress
- Error handling maintains trust

---

## 🚨 Common Issues & Solutions

### Issue: "Failed to delete post"
**Solutions**:
1. Check post ID is valid
2. Verify database connection
3. Check console for specific error
4. Ensure post exists

### Issue: Post doesn't disappear after delete
**Solutions**:
1. Make sure `router.refresh()` is called
2. Check API returns success
3. Verify no JavaScript errors

### Issue: Delete button not appearing
**Solutions**:
1. Check component imports
2. Verify props are passed
3. Check CSS is loaded

---

## 🎮 Bonus Features (Optional)

### Feature 1: Soft Delete

Instead of permanent deletion:

```javascript
// Mark as deleted instead
const deletedPost = await prisma.post.update({
  where: { id: postId },
  data: { deleted: true }
})

// Filter in queries
where: {
  published: true,
  deleted: false
}
```

### Feature 2: Undo Delete

Add temporary undo option:

```javascript
const [recentlyDeleted, setRecentlyDeleted] = useState(null)

// After delete:
setRecentlyDeleted(post)
setTimeout(() => setRecentlyDeleted(null), 5000)

// Show undo button
{recentlyDeleted && (
  <button onClick={undoDelete}>
    Undo delete of "{recentlyDeleted.title}"
  </button>
)}
```

### Feature 3: Bulk Delete

Select multiple posts to delete at once!

---

## 📊 Your Complete CRUD App

You now have:

```
CREATE ✅ - Add new posts via form
READ   ✅ - Display posts on homepage
UPDATE ⏭️ - Available in API (optional to implement)
DELETE ✅ - Remove posts with confirmation
```

---

## 🎉 Major Milestone Achieved!

You've built a functional blog with:
- Database persistence
- User interactions
- API endpoints
- Professional UI/UX
- Error handling

**This is a real, production-capable application!** 🎊

---

## 📝 Next Steps Preview

In the final tutorial, we'll:
1. Polish the UI
2. Add error boundaries
3. Optimize performance
4. Deploy updates
5. Add finishing touches

Almost at the finish line!

---

## 🔑 Key Takeaways

1. **Always confirm destructive actions**
2. **Provide clear user feedback**
3. **Handle errors gracefully**
4. **Keep UI in sync with database**

---

## 📋 Commands Learned

```bash
# Your toolkit:
npm run dev          # Development server
npx prisma studio    # Database viewer
npx prisma db push   # Update schema
git add/commit/push  # Version control
```

---

➡️ **Next**: [08 - Polish & Deploy](./08-polish-deploy.md)

**Outstanding work!** Your app is feature-complete!