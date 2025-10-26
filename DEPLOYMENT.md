# 🚀 Deployment Guide

## Deploy to GitHub Pages

### Option 1: Automated Deployment (Recommended)

This repository includes a GitHub Actions workflow that automatically deploys your app when you push to the `main` or `master` branch.

1. **Create a GitHub repository** with the name `Trivia` (case sensitive)
2. **Push your code** to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/Trivia.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repository Settings
   - Navigate to "Pages"
   - Select "Source" → "GitHub Actions"
   - The workflow will automatically deploy

4. **Access your game** at: `https://YOUR_USERNAME.github.io/Trivia/`

### Option 2: Manual Deployment

1. Build the project:
   ```bash
   npm run build
   ```

2. Commit the `dist` folder to the `gh-pages` branch:
   ```bash
   git add dist
   git commit -m "Deploy to GitHub Pages"
   git subtree push --prefix dist origin gh-pages
   ```

3. Go to repository Settings → Pages and select the `gh-pages` branch

### Testing Locally

```bash
npm install
npm run dev
```

Visit `http://localhost:5173/Trivia` in your browser.

## Playing the Game

1. **Host Setup**: 
   - Open the game on your computer
   - Navigate through setup and register first player

2. **Players Join**:
   - Each player opens the game URL on their phone
   - They enter their name in Player Registration
   - Players are automatically assigned to groups

3. **Play Together**:
   - All players answer questions on their devices
   - Scores are tracked per group
   - Compete to win!

## Troubleshooting

### Blank page after deployment
- Make sure the `base` path in `vite.config.ts` matches your repository name
- Check that the build was successful in the Actions tab

### Questions not loading
- Clear browser cache and localStorage
- Check browser console for errors

### Multiple players can't join
- Each player needs to open the game on their own device
- All players must be on the same network if running locally

