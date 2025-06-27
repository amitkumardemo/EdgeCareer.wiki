# 🚀 Welcome to the EdgeCareer Wiki

**EdgeCareer** is a Full Stack AI-Powered Career Coach built using modern web technologies like React 19, Next.js 15, Tailwind CSS, Prisma, Gemini API, and more.

> Helping users build resumes, generate cover letters, and get career insights in real-time with AI.

---

## 📚 Pages

- [🔧 Installation Guide](Installation-Guide)
- [🚀 Project Features](Project-Features)
- [💻 Tech Stack](Tech-Stack)
- [🛠 Developer Guide](Developer-Guide)
- [📦 Docker Setup](Docker-Setup)
- [🤝 Contribution Guidelines](Contribution-Guidelines)
- [🔐 Environment Variables](Environment-Variables)

# 🔧 Installation Guide

## 1. Fork & Clone
```bash
git clone https://github.com/YOUR_USERNAME/EdgeCareer.git
cd EdgeCareer
npm install
npx prisma generate
npx prisma db push
npx prisma studio  # Optional
npm run dev
---


---

### 📄 **Project Features**

```markdown
# 🚀 Project Features

✅ AI-Powered Resume Builder using Gemini API  
✅ AI Cover Letter Generator (1-click feature)  
✅ Real-Time Career Insights  
✅ Secure Login via Clerk  
✅ Event-driven Architecture (Inngest)  
✅ Editable Cover Letter with PDF Export  
✅ Clean, Responsive UI with Shadcn + Tailwind  
✅ Fully Containerized via Docker  
✅ Deployed on Vercel  

---

# 💻 Tech Stack

| Technology         | Usage                         |
|--------------------|-------------------------------|
| React 19           | Frontend Framework            |
| Next.js 15         | SSR & Routing                 |
| Tailwind CSS       | Styling                       |
| Shadcn UI          | UI Components                 |
| Prisma             | ORM for NeonDB                |
| NeonDB             | PostgreSQL Database           |
| Clerk              | Authentication                |
| Gemini API         | AI Resume & Cover Letter      |
| Inngest            | Event-driven Background Tasks |
| Vercel             | Hosting & Deployment          |
---
# 📦 Docker Setup

### 1. Build Docker Image
```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_pub_key \
  --build-arg CLERK_SECRET_KEY=your_secret_key \
  --build-arg DATABASE_URL="your_db_url" \
  -t edgecareer-app .
---


---

### 📄 **Environment Variables**

```markdown
# 🔐 Environment Variables

Create a `.env` file in root directory:

```env
DATABASE_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

GEMINI_API_KEY=



