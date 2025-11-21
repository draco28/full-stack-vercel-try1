# Key Concepts Glossary 📚

## All Technical Terms Explained Simply

A comprehensive glossary of all technical terms used in the tutorials, explained in plain English.

---

## A

### **API (Application Programming Interface)**
- **Simple**: A way for different software to talk to each other
- **Analogy**: Like a waiter in a restaurant - takes your order to the kitchen and brings back food
- **In our app**: API routes handle requests from the frontend to work with the database

### **API Route**
- **Simple**: Special URLs in your app that handle data operations
- **Example**: `/api/posts` - handles creating and fetching posts
- **Located**: In the `app/api/` folder in Next.js

### **Async/Await**
- **Simple**: A way to wait for slow operations (like database queries) to finish
- **Analogy**: Like waiting for your food order - you can't eat until it arrives
- **Code**: `const data = await database.query()` - waits for query to complete

### **Authentication**
- **Simple**: Verifying who a user is (login system)
- **Analogy**: Like showing your ID to enter a building
- **Note**: Not implemented in our basic app but important for real apps

### **Authorization**
- **Simple**: Determining what a user can do
- **Analogy**: Having a keycard that only opens certain doors
- **Example**: Only post authors can delete their own posts

---

## B

### **Backend**
- **Simple**: The server-side code users don't see
- **Analogy**: The kitchen in a restaurant
- **In our app**: API routes, database operations, server components

### **Build**
- **Simple**: Preparing your app for production
- **Command**: `npm run build`
- **Creates**: Optimized version of your app

---

## C

### **Client**
- **Simple**: The user's web browser
- **Runs**: JavaScript, handles user interactions
- **Opposite**: Server

### **Client Component**
- **Simple**: React component that runs in the browser
- **Marker**: `'use client'` at the top
- **Can**: Use hooks, handle clicks, manage forms
- **Cannot**: Directly access database

### **CLI (Command Line Interface)**
- **Simple**: Text-based way to control your computer
- **Examples**: Terminal (Mac), Command Prompt (Windows)
- **Used for**: Running commands like `npm install`

### **Component**
- **Simple**: Reusable piece of user interface
- **Analogy**: LEGO blocks - build complex things from simple pieces
- **Example**: `<Post />` component displays a single blog post

### **Connection Pooling**
- **Simple**: Sharing database connections efficiently
- **Analogy**: Carpooling vs everyone driving alone
- **Benefit**: Better performance, fewer resources used

### **Connection String**
- **Simple**: The address and password to access your database
- **Format**: `postgresql://username:password@host:port/database`
- **Analogy**: Like a complete mailing address with apartment number

### **CORS (Cross-Origin Resource Sharing)**
- **Simple**: Security feature that controls which websites can access your API
- **Analogy**: Bouncer checking if you're on the guest list
- **Usually**: Not an issue in Next.js

### **CRUD**
- **Simple**: The four basic operations for data
- **Stands for**:
  - **C**reate - Add new data
  - **R**ead - View data
  - **U**pdate - Modify data
  - **D**elete - Remove data

### **CSS Modules**
- **Simple**: Way to write CSS that only applies to one component
- **File naming**: `Component.module.css`
- **Benefit**: Styles don't accidentally affect other components

---

## D

### **Database**
- **Simple**: Permanent storage for your app's data
- **Analogy**: A filing cabinet that survives power outages
- **In our app**: PostgreSQL hosted on Supabase

### **Dependencies**
- **Simple**: External code packages your app needs to run
- **Listed in**: `package.json`
- **Installed with**: `npm install`

### **Deploy/Deployment**
- **Simple**: Making your app available on the internet
- **Platform**: Vercel in our case
- **Result**: Your app gets a public URL

### **Development Server**
- **Simple**: Local version of your app for testing
- **Command**: `npm run dev`
- **URL**: http://localhost:3000

### **DOM (Document Object Model)**
- **Simple**: The structure of your web page that JavaScript can manipulate
- **Analogy**: Blueprint of a house that you can modify

### **Dynamic Route**
- **Simple**: URL pattern that accepts variables
- **Example**: `/api/posts/[id]` - where `[id]` can be any number
- **Use**: Handle individual items

---

## E

### **Environment Variables**
- **Simple**: Secret configuration values
- **File**: `.env`
- **Example**: Database passwords, API keys
- **Security**: Never commit to Git

### **ESLint**
- **Simple**: Tool that checks your code for errors and style issues
- **Analogy**: Spell checker for code
- **Helps**: Maintain code quality

---

## F

### **Fetch**
- **Simple**: JavaScript function to make HTTP requests
- **Use**: Send data to/from APIs
- **Example**: `fetch('/api/posts')`

### **Framework**
- **Simple**: Pre-built structure for building apps
- **Analogy**: House kit with walls and plumbing vs building from scratch
- **Example**: Next.js is a React framework

### **Frontend**
- **Simple**: The part of the app users see and interact with
- **Analogy**: Dining area in a restaurant
- **Includes**: HTML, CSS, JavaScript in the browser

### **Full-Stack**
- **Simple**: Building both frontend and backend
- **Analogy**: Being both chef and waiter
- **Skills**: Complete app development

---

## G

### **Git**
- **Simple**: Version control system - saves history of your code
- **Analogy**: Time machine for your project
- **Commands**: `git add`, `git commit`, `git push`

### **GitHub**
- **Simple**: Website that hosts Git repositories
- **Analogy**: Google Drive for code
- **Features**: Collaboration, backup, sharing

---

## H

### **Hook (React)**
- **Simple**: Special functions that add features to components
- **Examples**: `useState`, `useEffect`, `useRouter`
- **Rule**: Only use in Client Components
- **Start with**: "use"

### **Hot Reload**
- **Simple**: Changes appear instantly without refreshing
- **Benefit**: Faster development
- **How**: Dev server watches files and updates browser

### **HTML (HyperText Markup Language)**
- **Simple**: The structure and content of web pages
- **Analogy**: Skeleton of a website
- **Elements**: `<div>`, `<h1>`, `<p>`, etc.

### **HTTP Methods**
- **Simple**: Types of requests to servers
- **Common**:
  - GET - Retrieve data
  - POST - Create data
  - PUT - Update data
  - DELETE - Remove data

### **HTTPS**
- **Simple**: Secure version of HTTP
- **Indicator**: Padlock in browser
- **Encrypts**: Data between browser and server

---

## I

### **Import/Export**
- **Simple**: Sharing code between files
- **Export**: `export default Component`
- **Import**: `import Component from './Component'`

---

## J

### **JavaScript**
- **Simple**: Programming language for web development
- **Runs**: In browsers and on servers (with Node.js)
- **File extension**: `.js` or `.jsx`

### **JSON (JavaScript Object Notation)**
- **Simple**: Format for storing and sending data
- **Looks like**: `{"name": "John", "age": 30}`
- **Use**: API responses, configuration files

### **JSX**
- **Simple**: HTML-like syntax in JavaScript files
- **Example**: `<div>Hello {name}</div>`
- **Benefit**: Write UI code more naturally

---

## L

### **Library**
- **Simple**: Collection of pre-written code you can use
- **Analogy**: Cookbook with tested recipes
- **Example**: React is a UI library

### **Localhost**
- **Simple**: Your own computer acting as a server
- **URL**: http://localhost:3000
- **Use**: Testing during development

---

## M

### **Migration (Database)**
- **Simple**: Updating your database structure
- **Analogy**: Renovating a house while people live in it
- **Command**: `npx prisma db push`

### **Module**
- **Simple**: Self-contained piece of code
- **Can**: Export functions, components, variables
- **Benefit**: Organized, reusable code

---

## N

### **Next.js**
- **Simple**: React framework for building full-stack apps
- **Features**: Routing, API routes, server-side rendering
- **Creator**: Vercel

### **Node.js**
- **Simple**: JavaScript runtime for servers
- **Allows**: Running JavaScript outside browsers
- **Needed for**: Development tools, building apps

### **NPM (Node Package Manager)**
- **Simple**: Tool for installing and managing code packages
- **Commands**: `npm install`, `npm run dev`
- **Registry**: Database of millions of packages

---

## O

### **ORM (Object-Relational Mapping)**
- **Simple**: Translator between JavaScript and database languages
- **Example**: Prisma
- **Benefit**: Write database queries in JavaScript

---

## P

### **Package**
- **Simple**: Bundled code you can install and use
- **Examples**: React, Prisma, Next.js
- **Installed with**: `npm install package-name`

### **Package.json**
- **Simple**: File listing your project's information and dependencies
- **Contains**: Name, version, scripts, dependencies
- **Analogy**: Recipe card with ingredients list

### **Port**
- **Simple**: Number that identifies a specific service
- **Default**: 3000 for Next.js dev server
- **Analogy**: Apartment number in a building

### **PostgreSQL**
- **Simple**: Type of database (relational)
- **Features**: Tables, relationships, SQL queries
- **Hosted by**: Supabase in our app

### **Prisma**
- **Simple**: ORM that makes database operations easier
- **Benefit**: Write JavaScript instead of SQL
- **Features**: Type safety, migrations, visual studio

### **Production**
- **Simple**: Live version of your app on the internet
- **Opposite**: Development (local testing)
- **Deployed to**: Vercel

### **Props**
- **Simple**: Data passed to React components
- **Analogy**: Parameters to a function
- **Example**: `<Post title="Hello" />` - title is a prop

---

## Q

### **Query**
- **Simple**: Request for data from a database
- **Example**: "Get all published posts"
- **In Prisma**: `prisma.post.findMany()`

---

## R

### **React**
- **Simple**: JavaScript library for building user interfaces
- **Created by**: Facebook/Meta
- **Features**: Components, state, virtual DOM

### **Relational Database**
- **Simple**: Database where data is stored in connected tables
- **Analogy**: Excel spreadsheets that reference each other
- **Example**: Posts table linked to Users table

### **Repository (Repo)**
- **Simple**: Project folder tracked by Git
- **Contains**: All code and history
- **Hosted on**: GitHub

### **Request**
- **Simple**: Message asking server for something
- **Contains**: URL, method, headers, body
- **Response**: What server sends back

### **Response**
- **Simple**: Server's answer to a request
- **Contains**: Status code, headers, data
- **Status codes**: 200 (OK), 404 (Not Found), 500 (Error)

### **Route**
- **Simple**: URL path in your application
- **Examples**: `/` (home), `/add-post` (add post page)
- **Defined by**: Folder structure in Next.js

### **Runtime**
- **Simple**: Environment where code executes
- **Examples**: Browser (client), Node.js (server)
- **Determines**: What APIs are available

---

## S

### **Schema**
- **Simple**: Blueprint of your database structure
- **File**: `prisma/schema.prisma`
- **Defines**: Tables, fields, relationships

### **Server**
- **Simple**: Computer that serves your app to users
- **Runs**: Backend code, database queries
- **In development**: Your computer via localhost

### **Server Component**
- **Simple**: React component that runs on the server
- **Default**: In Next.js App Router
- **Can**: Access database directly
- **Cannot**: Use hooks or handle clicks

### **SQL (Structured Query Language)**
- **Simple**: Language for database operations
- **Example**: `SELECT * FROM posts`
- **Hidden by**: Prisma ORM

### **State**
- **Simple**: Data that changes over time in your app
- **Example**: Form input values
- **Managed with**: `useState` hook

### **Static**
- **Simple**: Content that doesn't change
- **Opposite**: Dynamic
- **Example**: Images in public folder

### **Supabase**
- **Simple**: Service providing PostgreSQL databases
- **Features**: Database, authentication, storage
- **Alternative to**: Vercel Postgres

---

## T

### **Table (Database)**
- **Simple**: Structured data storage, like a spreadsheet
- **Contains**: Rows (records) and columns (fields)
- **Example**: Posts table with id, title, content columns

### **Terminal**
- **Simple**: Text-based interface to control your computer
- **Also called**: Command line, console
- **Used for**: Running commands, installing packages

### **TypeScript**
- **Simple**: JavaScript with type checking
- **Benefit**: Catches errors before running
- **File extension**: `.ts` or `.tsx`
- **Note**: We use plain JavaScript for simplicity

---

## U

### **UI (User Interface)**
- **Simple**: What users see and interact with
- **Components**: Buttons, forms, text, images
- **Built with**: HTML, CSS, JavaScript

### **URL (Uniform Resource Locator)**
- **Simple**: Web address
- **Example**: https://example.com/posts/1
- **Parts**: Protocol (https), domain, path

### **UX (User Experience)**
- **Simple**: How easy and pleasant your app is to use
- **Includes**: Design, speed, error handling
- **Goal**: Make users happy

---

## V

### **Variable**
- **Simple**: Container for storing data
- **Declaration**: `const name = "John"`
- **Types**: const (unchangeable), let (changeable)

### **Vercel**
- **Simple**: Platform for deploying Next.js apps
- **Features**: Automatic deployments, serverless functions
- **Creator**: Made Next.js

### **Version Control**
- **Simple**: System for tracking changes to code
- **Tool**: Git
- **Benefit**: History, collaboration, backup

---

## W

### **Webhook**
- **Simple**: Automatic notification when something happens
- **Example**: GitHub tells Vercel when you push code
- **Result**: Automatic deployment

---

## Y

### **Yarn**
- **Simple**: Alternative to npm for managing packages
- **Commands**: Similar to npm
- **Note**: We use npm in this tutorial

---

## Common Acronyms

- **API**: Application Programming Interface
- **CLI**: Command Line Interface
- **CORS**: Cross-Origin Resource Sharing
- **CRUD**: Create, Read, Update, Delete
- **CSS**: Cascading Style Sheets
- **DOM**: Document Object Model
- **HTML**: HyperText Markup Language
- **HTTP**: HyperText Transfer Protocol
- **HTTPS**: HTTP Secure
- **JSON**: JavaScript Object Notation
- **JSX**: JavaScript XML
- **NPM**: Node Package Manager
- **ORM**: Object-Relational Mapping
- **SQL**: Structured Query Language
- **UI**: User Interface
- **URL**: Uniform Resource Locator
- **UX**: User Experience

---

## File Extensions

- `.js` - JavaScript file
- `.jsx` - JavaScript with JSX (React components)
- `.css` - Stylesheet
- `.module.css` - CSS Module
- `.json` - JSON data file
- `.md` - Markdown documentation
- `.env` - Environment variables
- `.prisma` - Prisma schema file

---

## Status Codes

Common HTTP status codes you'll encounter:

- **200** - OK (Success)
- **201** - Created (Resource created successfully)
- **400** - Bad Request (Client error)
- **401** - Unauthorized (Need to log in)
- **403** - Forbidden (Not allowed)
- **404** - Not Found
- **429** - Too Many Requests (Rate limited)
- **500** - Internal Server Error
- **503** - Service Unavailable

---

➡️ [Back to Tutorials](../)