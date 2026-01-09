# Deploy Wave Tech Website to Vercel

## Option 1: Deploy via Vercel Web Interface (Easiest - No Git Required)

1. **Go to Vercel**: Visit [https://vercel.com](https://vercel.com) and sign up/login
2. **Create New Project**: Click "Add New..." → "Project"
3. **Import Project**: 
   - If you have a GitHub account, you can connect it and push your code
   - OR use **Vercel CLI** (see Option 2 below)
   - OR drag and drop your project folder directly

## Option 2: Deploy via Vercel CLI (Recommended)

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Login to Vercel
```bash
vercel login
```

### Step 3: Deploy
Navigate to your project folder and run:
```bash
cd D:\AI\website
vercel
```

Follow the prompts:
- Set up and deploy? **Yes**
- Which scope? (Select your account)
- Link to existing project? **No**
- Project name? (Press Enter for default or type "wave-tech")
- Directory? (Press Enter for current directory)
- Override settings? **No**

### Step 4: Deploy to Production
```bash
vercel --prod
```

Your site will be live at: `https://your-project-name.vercel.app`

## Option 3: Deploy via GitHub (Best for Updates)

1. **Install Git** (if not installed): Download from [https://git-scm.com](https://git-scm.com)
2. **Initialize Git Repository**:
   ```bash
   cd D:\AI\website
   git init
   git add .
   git commit -m "Initial commit"
   ```
3. **Create GitHub Repository**:
   - Go to [GitHub](https://github.com) and create a new repository
   - Don't initialize with README
4. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git branch -M main
   git push -u origin main
   ```
5. **Connect to Vercel**:
   - Go to Vercel dashboard
   - Click "Add New..." → "Project"
   - Import your GitHub repository
   - Vercel will auto-deploy on every push!

## Files Included
- `index.html` - Main website file
- `styles.css` - Stylesheet (if separate)
- `vercel.json` - Vercel configuration

## After Deployment
- Your site will be live immediately
- Vercel provides a free SSL certificate
- Automatic deployments on code changes (if using GitHub)
- Custom domain can be added in Vercel dashboard

