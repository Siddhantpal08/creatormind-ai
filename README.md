# CreatorMind AI 🚀

> Transform one idea into complete multi-platform content in seconds

**AI-powered content generation platform built for digital creators**

[![AWS AI for Bharat Hackathon](https://img.shields.io/badge/AWS-AI%20for%20Bharat-orange)](https://aws.amazon.com/)
[![Built with Gemini](https://img.shields.io/badge/AI-Google%20Gemini-blue)](https://ai.google.dev/)
[![React](https://img.shields.io/badge/React-18-61dafb)](https://react.dev/)

---

## 🎯 Problem Statement

Content creators spend **2-4 hours daily** on repetitive tasks:
- Writing platform-specific captions
- Adapting tone for different audiences  
- Creating scripts for Reels and videos
- Planning consistent posting schedules
- Generating relevant hashtags

**Current solutions use templates (rule-based) that lack creativity and personalization.**

---

## 💡 Solution

CreatorMind AI uses **Google Gemini AI** to transform a single content idea into complete, platform-optimized content automatically.

### Example:
**Input:** `"My journey learning guitar"`

**Output:**
- 📸 Instagram caption (casual, emoji-rich)
- 🎥 Reel script (15-30 sec hook-driven)
- 📺 YouTube description (SEO-optimized)
- 💼 LinkedIn post (professional tone)
- 🐦 Twitter thread (5 engaging tweets)
- #️⃣ 20 relevant hashtags
- 📅 Suggested posting schedule

---

## ✨ Key Features

### 🤖 AI Content Generator
Generate platform-specific content for Instagram, LinkedIn, YouTube, and Twitter from one idea

### 🎨 Tone Selector
Choose from 6 tones: Professional, Casual, Motivational, Humorous, Educational, Gen-Z

### 📊 Platform Optimizer
AI automatically adapts content for each platform's best practices and character limits

### 📋 Content History
Save and revisit all your generated content (stored locally)

### ✏️ Edit & Export
Inline editing with one-click copy-to-clipboard for each platform

### 🔒 Privacy First
All data stored locally in your browser - zero server storage

---

## 🛠️ Tech Stack

- **Frontend:** React 18 + Vite + Tailwind CSS
- **AI:** Google Gemini API (gemini-1.5-pro)
- **Storage:** Browser localStorage
- **Deployment:** Vercel
- **Cost:** $0/month (100% free tier)

---

## 🚀 Why AI is Necessary

This isn't template-based automation - it requires **real AI**:

1. **Context Understanding:** Interprets user intent and generates appropriate content style
2. **Creative Generation:** Produces unique content dynamically, not from templates
3. **Platform Adaptation:** Understands Instagram's casual voice vs LinkedIn's professional tone
4. **Personalization:** Learns from user's niche and past content
5. **Trend Integration:** Incorporates current formats and viral patterns

**Without AI:** Static, robotic templates  
**With AI:** Creative, personalized, context-aware content

---

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+ installed
- Google Gemini API key ([Get free key](https://aistudio.google.com/app/apikey))

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/creatormind-ai.git
cd creatormind-ai
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
```

Edit `.env` and add your Gemini API key:
```
VITE_GEMINI_API_KEY=your_api_key_here
```

4. **Run the development server**
```bash
npm run dev
```

5. **Open in browser**
```
http://localhost:5173
```

---

## 🎯 Usage

1. Enter your content idea (e.g., "Tips for productive mornings")
2. Select your preferred tone
3. Choose platforms to generate content for
4. Click "Generate Content"
5. Review, edit, and copy the AI-generated content
6. Paste directly into your social media platforms!

---

## 📂 Project Structure
```
creatormind-ai/
├── src/
│   ├── components/      # React components
│   ├── services/        # Gemini API integration
│   ├── utils/           # Helper functions
│   ├── App.jsx          # Main app component
│   └── main.jsx         # Entry point
├── public/              # Static assets
├── requirements.md      # Detailed requirements (Kiro-generated)
├── design.md           # System design (Kiro-generated)
└── README.md           # This file
```

---

## 🎨 Screenshots

*Coming soon after deployment*

---

## 🏆 Competitive Advantage

| Feature | CreatorMind AI | Jasper AI | Copy.ai | Writesonic |
|---------|----------------|-----------|---------|------------|
| Multi-platform social | ✅ | ❌ | ❌ | ❌ |
| One idea → all platforms | ✅ | ❌ | ❌ | ❌ |
| Free to use | ✅ | ❌ ($49/mo) | ❌ ($36/mo) | ❌ ($19/mo) |
| Privacy-first (local storage) | ✅ | ❌ | ❌ | ❌ |
| Built for creators | ✅ | ❌ | ❌ | ❌ |

---

## 🔐 Responsible AI Design

- ✅ Content moderation with safety filters
- ✅ Clear "AI-generated" disclaimers
- ✅ User control over all data
- ✅ Privacy-first (no tracking)
- ✅ Encourages human review before posting

---

## 🗺️ Roadmap

### Phase 1 (MVP - Done) ✅
- Multi-platform content generation
- Tone selector
- Content history
- Copy-to-clipboard

### Phase 2 (Post-Hackathon)
- Voice input
- Image generation for posts
- Content calendar view
- Advanced analytics

### Phase 3 (Future)
- Direct platform posting (API integrations)
- Team collaboration
- Mobile app
- Browser extension

---

## 📄 Documentation

- [requirements.md](requirements.md) - Complete feature specifications
- [design.md](design.md) - System architecture and design

---

## 👨‍💻 Built For

**AWS AI for Bharat Hackathon 2026**  
Challenge: AI for Media, Content & Digital Experiences

---

## 📝 License

MIT License - Feel free to use and modify!

---

## 🙏 Acknowledgments

- Google Gemini API for powerful AI capabilities
- AWS for hosting this amazing hackathon
- The creator community for inspiration

---

## 📧 Contact

**Team:** [Your Team Name]  
**GitHub:** [@yourusername](https://github.com/yourusername)

---

**⭐ Star this repo if you find it useful!**
