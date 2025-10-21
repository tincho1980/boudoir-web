# Vanguardia by Negrovski

A sophisticated boudoir photography website built with Next.js, featuring cinematic design and smooth animations.

## 🎨 Features

- **Cinematic Design**: Moody, artistic, and intimate aesthetic with luxury minimalism
- **Smooth Animations**: Framer Motion powered transitions and micro-interactions
- **Responsive Layout**: Optimized for all device sizes
- **SEO Optimized**: Built with Next.js App Router and comprehensive metadata
- **Performance Focused**: Image optimization and lazy loading
- **Accessibility**: WCAG compliant design and interactions

## 🚀 Tech Stack

- **Framework**: Next.js 15 with App Router
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion + GSAP
- **Typography**: Playfair Display + Inter
- **Language**: TypeScript
- **Deployment**: Vercel (recommended)

## 🎯 Project Structure

```
src/
├── app/                    # Next.js App Router
│   ├── globals.css        # Global styles and CSS variables
│   ├── layout.tsx         # Root layout with metadata
│   └── page.tsx           # Home page
├── components/
│   ├── sections/          # Page sections
│   │   ├── HeroSection.tsx
│   │   ├── ManifestoSection.tsx
│   │   ├── PhilosophySection.tsx
│   │   ├── ExperienceSection.tsx
│   │   ├── PortfolioSection.tsx
│   │   └── ContactSection.tsx
│   └── ui/                # Reusable UI components
│       └── Navigation.tsx
├── constants/
│   └── content.ts         # Site content and configuration
└── lib/
    └── utils.ts           # Utility functions
```

## 🎨 Design System

### Color Palette
- **Deep Black**: `#0D0D0D` - Base background
- **Warm Cream**: `#F7F1E7` - Text & highlights
- **Muted Gold**: `#B89A67` - Accents and separators
- **Sepia Shadow**: `#2C2A28` - Shadow tone
- **Warm Beige**: `#E6CBB2` - Secondary backgrounds

### Typography
- **Headings**: Playfair Display (Javanese Text alternative)
- **Body**: Inter (Humanist alternative)
- **Fallbacks**: System fonts

## 🚀 Getting Started

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Run development server**:
   ```bash
   npm run dev
   ```

3. **Open in browser**:
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📱 Sections

1. **Hero**: Cinematic landing with tagline and CTA
2. **Manifesto**: Poetic text with fade-up animations
3. **Philosophy**: Three-column philosophy statements
4. **Experience**: Rolodex-style process cards
5. **Portfolio**: Cinematic image gallery
6. **Contact**: Elegant contact form and information

## 🎬 Animation Features

- **Scroll-triggered animations** using Framer Motion
- **Rolodex card effect** in Experience section
- **Hover interactions** with smooth transitions
- **Parallax effects** and depth layering
- **Custom cursor effects** for interactive elements

## 🔧 Customization

### Content
Edit `src/constants/content.ts` to update:
- Site configuration
- Manifesto text
- Philosophy statements
- Experience steps
- Portfolio images
- Contact information

### Styling
Modify `src/app/globals.css` to update:
- Color palette
- Typography scale
- Animation keyframes
- Custom utilities

## 📦 Build & Deploy

1. **Build for production**:
   ```bash
   npm run build
   ```

2. **Start production server**:
   ```bash
   npm start
   ```

3. **Deploy to Vercel**:
   ```bash
   npx vercel
   ```

## 🎯 Performance

- **Image Optimization**: Next.js Image component
- **Font Optimization**: Google Fonts with display swap
- **Code Splitting**: Automatic with Next.js
- **Lazy Loading**: Images and components
- **SEO**: Comprehensive metadata and structured data

## 📄 License

This project is created for Vanguardia by Negrovski. All rights reserved.

---

**Built with ❤️ using Next.js, Tailwind CSS, and Framer Motion**