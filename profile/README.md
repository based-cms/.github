# based-cms ⚡️

**The CMS that types itself.**

Welcome to the home of `based-cms`. We build content infrastructure for developers who are tired of bloated enterprise systems, slow visual builders, and massive codegen steps. 

[Website](https://based-cms.com) • [Documentation](https://based-cms.com/docs) • [Discord](#)

---

## 🏴‍☠️ The Manifesto

Modern frontend development is incredibly fast, yet connecting a headless CMS still feels like it's 2015. You write manual types, configure webhook handlers, bust ISR caches, and pay ridiculous egress fees just to serve images.

We fixed it by dropping the traditional CMS architecture completely. 

* **Zero Codegen:** Define your schema in TypeScript (`z.string()`, `z.image()`). The types flow end-to-end directly into your React components.
* **Zero Rebuilds:** Powered by Convex subscriptions. When content changes, your app updates in milliseconds. No polling, no Vercel build queues, no cache invalidation.
* **Zero Media Egress:** Built-in Cloudflare R2 integration. Serve your assets directly without paying for bandwidth.
* **Zero Layouting:** We give you raw, perfectly typed data. How you render it is none of our business.

---

## 💻 The Experience

This is what we mean by *"The CMS that types itself"*:

```tsx
// 1. Define your schema in your Git repository
import { defineCMSSection, z } from 'cms-client'

export const hero = defineCMSSection({
  name: 'hero',
  fields: { 
    title: z.string(), 
    image: z.image() 
  }
})

// 2. Consume it instantly with perfect inference
import { useSection } from 'cms-client/react'

export function Hero() {
  const data = useSection(hero)?.[0]
  //    ^? { title: string; image: string }
  
  if (!data) return null
  return <h1>{data.title}</h1>
}
```

You write this code, and we automatically generate the secure, multi-tenant editing dashboard for your clients.

---

## 📦 Repositories

*(Note: Replace these with your actual repo links once they are public)*

* ⚡️ **[based-cms/cli](#):** The `$ npx create-based-app` scaffolding tool.
* 🛠️ **[based-cms/client](#):** The React hooks, Convex wrappers, and schema definitions.
* 🌐 **[based-cms/docs](#):** The source code for our documentation.

---

**Are you ready to be based?**
```bash
npx create-based-app
```
