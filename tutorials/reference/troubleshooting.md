# Troubleshooting Guide 🔧

## Common Issues & Solutions

This guide covers the most common problems you might encounter and their solutions.

---

## 🔴 Installation & Setup Issues

### Node.js / npm Issues

#### "command not found: node"
**Cause**: Node.js not installed or not in PATH
**Solutions**:
1. Install Node.js from nodejs.org
2. Restart terminal
3. On Mac: Check if installed with `brew list node`
4. On Windows: Reinstall with installer

#### "npm ERR! code EACCES"
**Cause**: Permission issues
**Solutions**:
```bash
# Mac/Linux
sudo npm install -g [package]

# Or fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.profile
source ~/.profile
```

---

## 🔴 Database Connection Issues

### Supabase Connection Errors

#### "Can't reach database server"
**Cause**: Wrong connection string or network issue
**Solutions**:
1. Check `.env` file exists and has correct URLs
2. Verify Supabase project is active (not paused)
3. Check password doesn't have special characters that break URL
4. Test connection:
```bash
npx prisma db pull
```

#### "Invalid `prisma.user.findMany()` invocation"
**Cause**: Prisma Client not generated
**Solution**:
```bash
npx prisma generate
```

#### "P1001: Can't reach database server"
**Cause**: Database URL incorrect or network blocked
**Solutions**:
1. Verify DATABASE_URL in .env
2. Check if behind firewall/VPN
3. Ensure Supabase project isn't paused
4. Try direct URL instead of pooled

#### Environment variables not loading
**Cause**: .env file issues
**Solutions**:
1. Ensure file is named `.env` (not `.env.txt` or `env`)
2. No spaces around `=` in variables
3. Quotes around URLs
4. File in project root (same level as package.json)

---

## 🔴 Prisma Issues

### Schema & Migration Problems

#### "The table `Post` does not exist"
**Cause**: Database not migrated
**Solution**:
```bash
npx prisma db push
```

#### "error: Environment variable not found: DATABASE_URL_POOLED"
**Cause**: Missing environment variable
**Solutions**:
1. Check variable name matches exactly
2. Add to `.env` file
3. Restart terminal/VS Code

#### Prisma Studio won't open
**Solutions**:
```bash
# Try different port
npx prisma studio --port 5556

# Kill process on port
# Mac/Linux
lsof -ti:5555 | xargs kill

# Windows
netstat -ano | findstr :5555
taskkill /PID [PID_NUMBER] /F
```

---

## 🔴 Next.js Issues

### Development Server Problems

#### "Port 3000 is already in use"
**Solutions**:
```bash
# Use different port
npm run dev -- -p 3001

# Or kill process on port 3000
# Mac/Linux
lsof -ti:3000 | xargs kill

# Windows
netstat -ano | findstr :3000
taskkill /PID [PID_NUMBER] /F
```

#### "Module not found" errors
**Cause**: Missing dependencies or wrong import path
**Solutions**:
1. Install missing package:
```bash
npm install [package-name]
```
2. Check import paths:
   - `@/` means project root
   - `./` means current directory
   - `../` means parent directory

#### Hot reload not working
**Solutions**:
1. Delete `.next` folder and restart
2. Check for syntax errors
3. Ensure file saved
4. Try hard refresh (Cmd+Shift+R or Ctrl+Shift+R)

---

## 🔴 API Route Issues

### Request/Response Problems

#### "Failed to fetch" in browser console
**Cause**: API route error or wrong URL
**Solutions**:
1. Check browser Network tab for status code
2. Verify API route file location
3. Check for typos in fetch URL
4. Look for errors in terminal

#### API returns 500 error
**Cause**: Server-side error in API route
**Solutions**:
1. Check terminal for error details
2. Add console.log to debug
3. Verify database connection
4. Check data validation

#### CORS errors
**Cause**: Cross-origin requests blocked
**Solution**: Not common in Next.js, but if happens:
```javascript
// In API route
export async function POST(request) {
  // Add headers
  const headers = {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Methods': 'POST, GET, OPTIONS',
  }

  // Return with headers
  return NextResponse.json(data, { headers })
}
```

---

## 🔴 Form & Client Component Issues

### State Management Problems

#### Form doesn't update when typing
**Cause**: Incorrect state handling
**Solution**: Ensure using controlled components:
```javascript
const [value, setValue] = useState('')

<input
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>
```

#### "Cannot read properties of undefined"
**Cause**: Trying to access non-existent data
**Solution**: Add optional chaining:
```javascript
// Instead of
post.author.name

// Use
post.author?.name
```

#### "Hydration failed"
**Cause**: Server/client HTML mismatch
**Solutions**:
1. Ensure consistent data between server and client
2. Use `useEffect` for client-only code
3. Check for date formatting differences

---

## 🔴 Git & GitHub Issues

### Version Control Problems

#### "fatal: not a git repository"
**Cause**: Git not initialized
**Solution**:
```bash
git init
```

#### "Permission denied (publickey)"
**Cause**: SSH key not set up
**Solution**: Use HTTPS instead or set up SSH:
```bash
# Use HTTPS
git remote set-url origin https://github.com/username/repo.git

# Or setup SSH (advanced)
ssh-keygen -t ed25519 -C "your_email@example.com"
# Then add to GitHub settings
```

#### Can't push to GitHub
**Solutions**:
1. Check you're logged in:
```bash
git config user.name
git config user.email
```
2. Verify remote:
```bash
git remote -v
```
3. Pull before push:
```bash
git pull origin main --rebase
git push origin main
```

---

## 🔴 Vercel Deployment Issues

### Build & Deploy Problems

#### Build fails on Vercel
**Common causes & solutions**:

1. **Missing environment variables**
   - Add all `.env` variables to Vercel dashboard
   - Settings → Environment Variables

2. **Prisma generation fails**
   - Add to package.json:
   ```json
   "scripts": {
     "build": "prisma generate && next build"
   }
   ```

3. **Module not found**
   - Check case sensitivity (Vercel is Linux)
   - `Post.js` vs `post.js` matters!

#### "An error occurred with this application"
**Solutions**:
1. Check Vercel function logs
2. Verify environment variables set
3. Check build logs for errors
4. Ensure database accessible from Vercel

---

## 🔴 CSS & Styling Issues

### Styles Not Applying

#### CSS modules not working
**Solutions**:
1. Name files correctly: `Component.module.css`
2. Import correctly:
```javascript
import styles from './Component.module.css'
// Use: className={styles.className}
```

#### Styles look different in production
**Causes & Solutions**:
1. CSS order different - use CSS modules
2. Missing global styles - check imports
3. Purged styles - check for dynamic classes

---

## 🟡 Performance Issues

### Slow Loading

#### Pages load slowly
**Solutions**:
1. Check database queries - use `select` to limit fields
2. Implement pagination for large lists
3. Use loading states
4. Optimize images with Next.js Image component

#### Database queries timeout
**Solutions**:
1. Use connection pooling (pooled URL)
2. Add indexes in Supabase for frequently queried fields
3. Limit query results:
```javascript
const posts = await prisma.post.findMany({
  take: 10, // Limit to 10 results
})
```

---

## 🟢 Prevention Tips

### Best Practices to Avoid Issues

1. **Always check the terminal** - Errors appear here first
2. **Use the browser console** - Client-side errors show here
3. **Check Network tab** - See API requests/responses
4. **Save files** - Unsaved changes won't reflect
5. **Restart when in doubt** - Fixes many issues
6. **Read error messages carefully** - They usually tell you what's wrong
7. **Google error messages** - Others have had same issue
8. **Check versions** - Ensure compatibility

---

## 🛠️ Debug Tools & Commands

### Useful Commands

```bash
# Check versions
node --version
npm --version
npx prisma --version

# Clean install
rm -rf node_modules package-lock.json
npm install

# Reset database
npx prisma db push --force-reset

# Check what's running on ports
lsof -i :3000  # Mac/Linux
netstat -ano | findstr :3000  # Windows

# Clear Next.js cache
rm -rf .next

# Check git status
git status
git log --oneline

# Test database connection
npx prisma db pull
```

### Browser Tools

1. **Console** (F12) - JavaScript errors
2. **Network tab** - API requests
3. **React DevTools** - Component debugging
4. **Lighthouse** - Performance audit

---

## 📚 Getting More Help

### Resources

1. **Error messages** - Google the exact error
2. **Stack Overflow** - Search or ask questions
3. **GitHub Issues** - Check project issues
4. **Discord/Slack** - Join communities
5. **Documentation** - Always check official docs

### How to Ask for Help

When asking for help, provide:
1. Error message (complete)
2. What you were trying to do
3. What you expected
4. What actually happened
5. Code snippet (relevant part)
6. What you've already tried

---

## 🚀 Quick Fixes Checklist

When something's not working, try these in order:

1. ✅ Save all files
2. ✅ Check terminal for errors
3. ✅ Check browser console
4. ✅ Restart dev server
5. ✅ Clear browser cache
6. ✅ Delete `.next` folder
7. ✅ Run `npm install`
8. ✅ Check `.env` file
9. ✅ Run `npx prisma generate`
10. ✅ Restart VS Code
11. ✅ Restart computer
12. ✅ Google the error
13. ✅ Ask for help

---

Remember: **Every developer faces these issues**. Debugging is a normal part of development. Each problem you solve makes you a better developer!

➡️ [Back to Tutorials](../)