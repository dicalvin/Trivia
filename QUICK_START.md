# ⚡ Quick Start Guide

## 📦 Setup (2 minutes)

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Open in browser:**
   - Desktop: `http://localhost:5173/Trivia`
   - Phone: Use your computer's IP address (check network settings)

## 🎮 How to Play

### First Time Setup:
1. Choose game settings (groups, questions, time)
2. Host enters their name first
3. Players scan QR code or join URL
4. Each player enters their name
5. Start the game!

### Game Flow:
- **Landing Page** → Configure game
- **Registration** → Players join with their names
- **Lobby** → Review groups and players
- **Game** → Answer questions on your phone
- **Results** → See group rankings

## 📱 Playing on Phones

Each player needs to:
1. Open the game URL on their phone
2. Go to Player Registration page
3. Enter their name
4. Wait in lobby
5. Answer questions during gameplay

## 🏆 Scoring

- Points awarded based on difficulty
- Easy: 1 point
- Medium: 2 points  
- Hard: 3 points
- Groups compete for highest score

## 🛠️ Building for Production

```bash
npm run build
```

The `dist` folder contains your production build.

## 🚀 Deploying to GitHub

See `DEPLOYMENT.md` for detailed instructions. The game will auto-deploy when you push to `main`!

---

**Pro Tips:**
- Players can join at any time before the game starts
- Each device gets their own session
- All game data is stored locally on each device
- Works offline once loaded

Enjoy your trivia game! 🎉

