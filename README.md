# Portfolio Website New

A modern, AI-generated portfolio website built with Vercel's v0.dev platform. This website showcases your professional profile, skills, and projects with a contemporary design.

## Overview

Portfolio_Website_New is a next-generation portfolio website that demonstrates:
- Modern web design patterns
- Responsive layouts for all devices
- Professional project showcase
- Interactive components
- Fast performance optimization
- SEO best practices

## Features

✅ **AI-Generated Design** - Built using v0.dev
✅ **Fully Responsive** - Mobile, tablet, desktop optimized
✅ **Modern UI/UX** - Contemporary design patterns
✅ **Fast Loading** - Optimized performance
✅ **Easy Updates** - Simple content modifications
✅ **SEO Optimized** - Search engine friendly
✅ **Vercel Deployment** - Automatic deployment
✅ **Dark/Light Mode** - Theme support

## Technologies Used

| Layer | Technology |
|-------|-----------|
| **Frontend** | React, Next.js, TypeScript |
| **Styling** | Tailwind CSS, CSS Modules |
| **Deployment** | Vercel |
| **CMS** | Markdown/JSON |
| **Analytics** | Vercel Analytics |
| **SEO** | Next.js Head, Schema.org |

## Prerequisites

```bash
Node.js 14.0+
npm or yarn
Git
Code editor (VS Code recommended)
```

## Installation

```bash
# Clone repository
git clone https://github.com/MuhammadSaeedAnwar/Portfolio_Website_New.git
cd Portfolio_Website_New

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env.local
```

## Project Structure

```
Portfolio_Website_New/
├── public/
│   ├── images/
│   ├── favicon.ico
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── Header/
│   │   │   └── Header.tsx
│   │   ├── Hero/
│   │   │   └── Hero.tsx
│   │   ├── Projects/
│   │   │   └── ProjectCard.tsx
│   │   ├── Skills/
│   │   │   └── SkillsSection.tsx
│   │   ├── About/
│   │   │   └── AboutSection.tsx
│   │   ├── Contact/
│   │   │   └── ContactForm.tsx
│   │   └── Footer/
│   │       └── Footer.tsx
│   ├── pages/
│   │   ├── _app.tsx
│   │   ├── _document.tsx
│   │   ├── index.tsx
│   │   ├── projects.tsx
│   │   ├── about.tsx
│   │   └── contact.tsx
│   ├── styles/
│   │   ├── globals.css
│   │   └── Home.module.css
│   ├── data/
│   │   ├── projects.json
│   │   ├── skills.json
│   │   └── experience.json
│   └── utils/
│       ├── helpers.ts
│       └── constants.ts
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

## Getting Started

### Development

```bash
# Start development server
npm run dev

# Open browser
# Navigate to http://localhost:3000
```

### Build for Production

```bash
# Build optimized version
npm run build

# Start production server
npm start

# Analyze bundle
npm run analyze
```

## Customization Guide

### Update Your Information

#### Hero Section
Edit `src/data/hero.json`:
```json
{
    "name": "Your Name",
    "title": "Your Professional Title",
    "bio": "Your professional summary",
    "cta": "Get In Touch"
}
```

#### Projects
Edit `src/data/projects.json`:
```json
[
    {
        "id": 1,
        "title": "Project Title",
        "description": "Project description",
        "image": "/images/project1.jpg",
        "link": "https://project-url.com",
        "tags": ["React", "TypeScript", "Tailwind"]
    }
]
```

#### Skills
Edit `src/data/skills.json`:
```json
{
    "categories": [
        {
            "name": "Frontend",
            "skills": ["React", "TypeScript", "Tailwind CSS"]
        },
        {
            "name": "Backend",
            "skills": ["Node.js", "Python", "PostgreSQL"]
        }
    ]
}
```

### Styling Changes

#### Tailwind Configuration
Edit `tailwind.config.js`:
```js
module.exports = {
    theme: {
        extend: {
            colors: {
                primary: '#007AFF',
                secondary: '#5AC8FA'
            }
        }
    }
}
```

#### Global Styles
Edit `src/styles/globals.css` for global styling

### Add New Sections

```typescript
// components/NewSection/NewSection.tsx
import React from 'react';

export const NewSection: React.FC = () => {
    return (
        <section className="py-20 px-4 bg-gray-50">
            <div className="max-w-4xl mx-auto">
                <h2 className="text-3xl font-bold mb-8">Section Title</h2>
                {/* Content here */}
            </div>
        </section>
    );
};
```

### Update Navigation

Edit `src/components/Header/Header.tsx`:
```typescript
const navItems = [
    { label: 'Home', href: '/' },
    { label: 'Projects', href: '/projects' },
    { label: 'About', href: '/about' },
    { label: 'Contact', href: '/contact' }
];
```

## Pages & Routes

| Page | Route | Purpose |
|------|-------|---------|
| Home | `/` | Landing page, hero section |
| Projects | `/projects` | Detailed project showcase |
| About | `/about` | About you and experience |
| Contact | `/contact` | Contact form and links |

## SEO Optimization

### Meta Tags
```typescript
// pages/index.tsx
import Head from 'next/head';

export default function Home() {
    return (
        <>
            <Head>
                <title>Your Name - Portfolio</title>
                <meta name="description" content="Your portfolio description" />
                <meta name="keywords" content="React, TypeScript, Web Development" />
                <meta property="og:title" content="Your Name" />
                <meta property="og:description" content="Portfolio" />
            </Head>
            {/* Page content */}
        </>
    );
}
```

### Schema.org Markup
```typescript
<script
    type="application/ld+json"
    dangerouslySetInnerHTML={{
        __html: JSON.stringify({
            "@context": "https://schema.org",
            "@type": "Person",
            "name": "Your Name",
            "url": "https://your-portfolio.com",
            "jobTitle": "Your Title"
        })
    }}
/>
```

## Performance Optimization

### Image Optimization
```typescript
import Image from 'next/image';

<Image
    src="/images/project.jpg"
    alt="Project description"
    width={800}
    height={600}
    priority={false}
/>
```

### Code Splitting
```typescript
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('../components/Heavy'), {
    loading: () => <p>Loading...</p>
});
```

### Bundle Analysis
```bash
npm run analyze
# Generates bundle analysis report
```

## Deployment

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

### Environment Variables

Create `.env.local`:
```env
NEXT_PUBLIC_SITE_URL=https://your-domain.com
NEXT_PUBLIC_GA_ID=your-google-analytics-id
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

### Custom Domain

1. Go to Vercel project settings
2. Navigate to Domains
3. Add custom domain
4. Configure DNS records

### SSL Certificate

Automatically provided by Vercel for all deployments

## Analytics

### Enable Vercel Analytics

1. Go to Vercel project
2. Click Analytics tab
3. Enable Web Analytics

### Google Analytics

```typescript
import { useEffect } from 'react';
import { useRouter } from 'next/router';

export function useGA() {
    const router = useRouter();

    useEffect(() => {
        const handleRouteChange = (url: string) => {
            window.gtag?.pageview({ page_path: url });
        };
        router.events?.on('routeChangeComplete', handleRouteChange);
    }, [router.events]);
}
```

## Performance Metrics

Target metrics:
- **Lighthouse Score**: 90+
- **Core Web Vitals**: All green
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1

## Browser Support

- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)
- Mobile browsers

## Testing

```bash
# Run tests
npm run test

# Watch mode
npm run test -- --watch

# Coverage
npm run test -- --coverage
```

## Troubleshooting

### Page Not Loading

1. Check browser console for errors
2. Verify environment variables
3. Clear `.next` directory
4. Reinstall dependencies

### Styling Issues

1. Hard refresh (Ctrl+F5)
2. Check Tailwind classes
3. Verify CSS imports
4. Check browser DevTools

### Deployment Fails

1. Check build logs on Vercel
2. Verify environment variables
3. Check Node.js version
4. Review error messages

## Best Practices

✅ **Update Regularly** - Keep portfolio current
✅ **Mobile First** - Design for mobile
✅ **Fast Loading** - Optimize images
✅ **Accessibility** - WCAG compliant
✅ **SEO Ready** - Proper meta tags
✅ **Backup Content** - Version control

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Guide](https://tailwindcss.com/docs)
- [Vercel Docs](https://vercel.com/docs)
- [Web.dev Best Practices](https://web.dev/)

## FAQ

### Q: Can I use this portfolio?
A: Absolutely! Fork and customize for your own use.

### Q: How do I add a new page?
A: Create a new file in `pages/` folder and it's automatically routed.

### Q: How do I change colors?
A: Edit `tailwind.config.js` or directly in component classes.

### Q: Is this SEO friendly?
A: Yes! It includes meta tags, schema.org markup, and sitemap.

## Contributing

1. Fork repository
2. Create feature branch
3. Make improvements
4. Test thoroughly
5. Submit Pull Request

## License

MIT License - See LICENSE file

## Author

**Muhammad Saeed Anwar**
- GitHub: [@MuhammadSaeedAnwar](https://github.com/MuhammadSaeedAnwar)
- Email: malik.saed555@gmail.com
- Portfolio: [Your Portfolio URL]

---

**Status**: Active  
**Last Updated**: 2026  
**Framework**: Next.js  
**License**: MIT
