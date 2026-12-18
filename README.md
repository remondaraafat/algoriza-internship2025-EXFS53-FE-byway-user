# 🎓 Byway — Online Course Platform (React Frontend)

Learner-facing frontend for **Byway**, an online course platform: sign up / sign in (including Google, Facebook and Microsoft), browse courses and view course details.

> Built during my full-stack internship (AZM Squad / Algoriza internship program, 2025).
> Backend (ASP.NET Core): [algoriza-internship2025-EXFS53-BE-byway](https://github.com/remondaraafat/algoriza-internship2025-EXFS53-BE-byway)

---

## ✨ Features

- Sign up / sign in with email or social providers (Google, Facebook, Microsoft)
- JWT handling: token storage and decoding, authenticated requests through an Axios instance
- Course list and course detail pages, reusable course cards and learner reviews
- Global state with **Jotai** atoms (`authAtom`, `courseAtom`)
- Responsive UI with **Tailwind CSS v4**

## 🛠 Tech Stack

`React 19` · `Vite` · `React Router 7` · `Jotai` · `Axios` · `Tailwind CSS 4` · `ESLint`

## 📁 Structure

```
src/
├── pages/        # SignIn, SignUp, Courses, CourseDetail
├── Componenets/  # Nav, Footer, CourseCard, InputField, SocialButton, LearnerReviews
├── services/     # axiosInstance, authService, courseService, tokenUtils
├── atoms/        # Jotai state
├── models/ · utils/ · data/
```

## 🚀 Getting Started

```bash
git clone https://github.com/remondaraafat/algoriza-internship2025-EXFS53-FE-byway-user.git
cd algoriza-internship2025-EXFS53-FE-byway-user
npm install
npm run dev
```

The API base URL is set in `src/services/axiosInstance.js`. Change it to `https://localhost:<port>/` to use a local backend.
