# Vanguardia by Negrovski – Experts in Boudoir Art
_A web experience for the Boudoir Art Movement in Argentina._

---

## 🔥 Concept

**Vanguardia by Negrovski** is not only a photography studio — it’s a **movement** that redefines Boudoir Art in Argentina.  
Its vision is poetic, cinematic, elegant, and rebellious. It seeks to **humanize, elevate, and dignify** the art of portraying the body through light, emotion, and symbolism.  
The website must feel like a **ritual of self-discovery**, a manifesto in motion.

**Core message:**  
> “Vanguardia is the Revolution of Boudoir Art.”  
> Lovers of the extraordinary. Visionaries of sublime stories.

---

## 🎨 Visual & UX Guidelines

- **General Aesthetic:** Cinematic, avant-garde, elegant, and sensual. Editorial-like layout with luxury minimalism.  
- **Design Metaphor:** The navigation should evoke an **old circular file system (Rolodex)** — each section emerges from the bottom, slightly overlapping the previous one, creating a feeling of discovery and layering.  
- **Atmosphere:** Moody, artistic, intimate, yet futuristic. Blend of light and shadow.  
- **Texture:** Use subtle grain, vignette, and blur effects to add cinematic depth.  

### 🖋 Typography

- **Headings:** `Javanese Text` — elegant, ornamental, poetic.  
- **Body:** `Humanst521 BT` — clean, humanist sans-serif for legibility.  
- Fallbacks: `Playfair Display`, `Inter`.  
- Titles should be large, with strong kerning and smooth fade-in animation.  

### 🎨 Color Palette

| Color | Description |
|-------|--------------|
| #0D0D0D | Deep black – base background |
| #F7F1E7 | Warm creamy white – text & highlights |
| #B89A67 | Muted gold – accents and separators |
| #2C2A28 | Sepia shadow tone |
| #E6CBB2 | Warm beige – secondary backgrounds |

Accent lighting should simulate **studio photography lighting**: warm and directional, with gradients or spot highlights.

---

## 🧭 Structure

1. **Landing / Hero**
   - Tagline: “Vanguardia is the Revolution of Boudoir Art.”
   - Background: short looping cinematic video or high-contrast photograph.
   - Motion: soft zoom + light flicker transitions.

2. **Manifesto**
   - Poetic text displayed in large typography with fade-up animation.
   - Each stanza appears as a separate layer (like turning a card).

3. **Philosophy**
   - “We are lovers of the extraordinary.”  
   - Horizontal layout with short statements and background portraits.

4. **The Experience**
   - Visual cards describing the process: Interview, Co-Production, Direction, Styling, and Location.
   - Each card animates upward and overlaps the previous one (Rolodex effect).

5. **Portfolio**
   - Cinematic gallery with hover effects (fade, pan, or parallax).
   - Include vertical and horizontal photo compositions.

6. **Contact**
   - Elegant form with gold accent borders.
   - Social links and email: `vanguardiabynegrovski@gmail.com`.

---

## ⚙️ Tech Stack

| Area | Tool |
|------|------|
| Framework | **Next.js (App Router)** |
| Styling | **Tailwind CSS** |
| Animation | **Framer Motion** + **GSAP** |
| CMS (optional) | **Sanity** or **Contentful** |
| Deployment | **Vercel** |
| Image Optimization | `next/image` |
| Fonts | `Javanese Text` + `Humanst521` (import via local fonts) |

---

## 🎬 Motion Principles

- **Card Transition:**  
  - Each new section slides upward from the bottom with opacity fade-in.  
  - Use `z-index layering` for visual overlap.  
  - Slight rotation or parallax depth when transitioning.

- **Typography Animation:**  
  - Fade-up and blur-out transitions.  
  - Letter spacing expands slightly before stabilizing.

- **Hover Interactions:**  
  - Light flicker or gentle zoom-in (no harsh scaling).  
  - Cursor changes to a soft glowing circle when hovering images or links.

---

## 🧠 Developer Notes for the Agent

- Use **React components** for each section: `<HeroSection />`, `<ManifestoSection />`, `<PhilosophySection />`, etc.  
- Each section should have an entry animation triggered by scroll or viewport.  
- Optimize for **SEO** (Next.js metadata per page).  
- Maintain **accessibility** and **performance** — lazy-load large images.  
- Prefer Tailwind for layout but allow custom CSS for typography.  
- All text content should come from constants or a CMS to allow future editing.

---

## 🧑‍🎨 Tone & Voice

- Poetic, elegant, confident.  
- Speak as a visionary artist, not a brand.  
- Use minimal text per section — let the design and imagery breathe.  
- Avoid clichés; pursue refinement and originality.

---

## 🪶 Credits

Art Direction: **Negrovski**  
Creative Concept: **Vanguardia by Negrovski**  
Web Design & Development: [Your Name / Studio]  
Built with **Next.js**, **Tailwind CSS**, and **Framer Motion**.

---
