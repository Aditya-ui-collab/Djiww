# 🤖 AI Money Maker Hub

Build AI tools, get traffic from Google, and earn money using ads, subscriptions, and affiliate links.

## 🌟 Features

- **AI Resume Builder** - Generate resumes using AI in seconds (₹99/month)
- **Instagram Caption Generator** - Create viral captions for reels and posts (Free + Ads)
- **Homework Helper** - Solve and explain school questions instantly (₹49/week)

## 💰 Multiple Revenue Streams

- 📊 **Google Ads** - Earn when visitors see ads
- 🔐 **Subscriptions** - Offer premium AI tools monthly
- 🔗 **Affiliate Links** - Recommend products and earn commission
- 📦 **Digital Products** - Sell templates, ebooks, or prompts

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/Aditya-ui-collab/Djiww.git
cd Djiww

# Install dependencies
npm install

# Create environment file
cp .env.local.example .env.local
# Edit .env.local with your API keys

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

## 📋 Setup Guide

### 1. **Deploy Your Site**

**Option A: Vercel (Recommended)**
```bash
npm install -g vercel
vercel
```

**Option B: Netlify**
- Connect your GitHub repo at [netlify.com](https://netlify.com)
- Auto-deploys on every push!

**Option C: GitHub Pages**
```bash
npm run export
```

### 2. **Set Up Google AdSense**

1. Go to [adsense.google.com](https://adsense.google.com)
2. Sign up and verify your website
3. Get your Publisher ID: `ca-pub-xxxxxxxx`
4. Add to `.env.local`
5. Earn $1-10 per 1,000 views

### 3. **Set Up Payments (Razorpay for India)**

1. Go to [razorpay.com](https://razorpay.com)
2. Create account and verify KYC
3. Get API keys
4. Add to `.env.local`
5. Start accepting payments!

### 4. **Contact Form**

We use Formspree for contact forms (no backend needed).
1. Go to [formspree.io](https://formspree.io)
2. Create form and get ID
3. Add to `.env.local`

### 5. **Analytics**

1. Set up Google Analytics
2. Get your Measurement ID
3. Add to `.env.local`

**See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed instructions!**

## 📁 Project Structure

```
Djiww/
├── pages/
│   ├── index.js              # Home page
│   ├── about.js              # About page
│   ├── contact.js            # Contact form
│   ├── _app.js               # App wrapper
│   └── _document.js          # Document wrapper
├── components/
│   ├── MonetizableWebsite.js # Main component
│   └── PaymentGateway.js     # Stripe integration
├── lib/
│   └── razorpay.js           # Razorpay integration
├── styles/
│   └── globals.css           # Global styles
├── .env.local.example        # Environment template
├── .gitignore                # Git ignore
├── tailwind.config.js        # Tailwind config
└── package.json              # Dependencies
```

## 🎯 Monetization Strategies

### 1. Google AdSense (Passive Income)
- Earn $1-10 CPM (per 1,000 views)
- 1,000+ monthly visitors to get approved
- Place ads strategically on your site

### 2. Subscriptions (Recurring Revenue)
- Premium AI tools at ₹99/month
- Use Razorpay for Indian users
- Use Stripe for international

### 3. Affiliate Marketing
- Earn 10-30% commission per sale
- Link to popular AI tools (ChatGPT, Midjourney, etc.)
- Write honest reviews

### 4. Digital Products
- AI Prompt Templates
- How-to Ebooks
- Video Courses
- Custom Tools

## 📊 Revenue Estimate

With 10,000 visitors/month:
- Google Ads: $30-50
- Subscriptions: $200-500 (100 paying users)
- Affiliate: $100-200
- Digital Products: $100-300
- **TOTAL: $430-1,050/month 💰**

## 🔒 Environment Variables

Create `.env.local` (copy from `.env.local.example`):

```env
NEXT_PUBLIC_GOOGLE_ADSENSE_CLIENT_ID=ca-pub-xxxxxxx
NEXT_PUBLIC_RAZORPAY_KEY=rzp_test_xxxxxxx
RAZORPAY_SECRET=xxxxxxxxxxxxxx
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=pk_test_xxx
STRIPE_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_FORMSPREE_ID=xxxxxxxx
NEXT_PUBLIC_GA_ID=G-XXXXXXXX
```

## 🛠️ Tech Stack

- **Framework:** Next.js 13+
- **Styling:** Tailwind CSS
- **Payments:** Razorpay, Stripe
- **Hosting:** Vercel, Netlify, or GitHub Pages
- **Forms:** Formspree
- **Analytics:** Google Analytics
- **Ads:** Google AdSense

## 📖 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS](https://tailwindcss.com)
- [Razorpay Docs](https://razorpay.com/docs/)
- [Stripe Docs](https://stripe.com/docs)
- [Google AdSense](https://support.google.com/adsense)

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 🎉 Getting Help

- Check [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for setup help
- Review `.env.local.example` for configuration
- Check official documentation for payment providers

---

**Built with ❤️ for creators and entrepreneurs**

Made by: Aditya | AI Money Maker Hub
