# XCLSV Ambassador Training Portal

Interactive training platform for XCLSV Media ambassadors.

## 🚀 Live Site

**Production:** https://ambassador-training.vercel.app

## 📚 Features

### Training Module
- 12-page comprehensive training covering:
  - Welcome & Company Overview
  - Your Role
  - Availability & Scheduling
  - Day-of-Event Protocol
  - Dress Code & Appearance
  - Pay & Banking Setup
  - Performance Standards
  - Customer Approach (with pitches)
  - Sign-Up Process
  - Real Money vs Social Apps
  - Compliance & Rules
  - First Shift Checklist

### Quiz Challenge
- 20 multiple-choice questions
- Instant feedback (✓ correct, ✗ wrong)
- 80% pass requirement
- Progress tracking
- ~5 minutes to complete

### Chat Assistant
- Keyword-based search of training content
- 14 topic areas covered
- Contact support option
- Ready for Slack webhook integration

### Coming Soon
- Sportsbooks Info module

## 🎨 Design

- **Color Scheme:** Black, white, and hot pink (#FF69B4)
- **Typography:** Playfair Display (serif) + DM Sans (sans-serif)
- **Mobile Responsive:** Works on all devices

## 🛠️ Tech Stack

- Vanilla HTML/CSS/JavaScript
- Google Fonts
- Vercel (deployment)

## 📁 File Structure

```
public/
├── index.html      # Landing page with module cards, FAQs, chat
├── training.html   # 12-page training module with sidebar nav
├── quiz.html       # 20-question interactive quiz
└── app.html        # (legacy, not in use)
```

## 🚢 Deployment

Deployed automatically to Vercel on push to main branch.

```bash
vercel --prod
```

## 📝 Content Updates

### Adding Quiz Questions
Edit `quiz.html` → `QUESTIONS` array

### Adding Training Content
Edit `training.html` → `MODULES` array

### Adding Chat Knowledge
Edit `index.html` → `KNOWLEDGE_BASE` array

## 🔗 Links

- **Live Site:** https://ambassador-training.vercel.app
- **Vercel Dashboard:** https://vercel.com/xclsv/ambassador-training
- **GitHub:** https://github.com/annaxclsv/ambassador-training

## 📧 Contact

Built by Halle (AI Agent) for XCLSV Media  
Contact: Anna Cedarburg (Operations Lead)

---

**Last Updated:** March 13, 2026
