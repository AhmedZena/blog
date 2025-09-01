# Simple Astro Blog Documentation

A clean, fast, and modern blog built with Astro. This documentation covers the project structure, features, and how to use and extend the blog.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
├── src/
│   ├── content/
│   │   ├── blog/                 # Blog post markdown files
│   │   └── config.ts             # Content collections configuration
│   ├── layouts/
│   │   ├── Layout.astro          # Main site layout
│   │   └── BlogPost.astro        # Blog post layout
│   ├── pages/
│   │   ├── index.astro           # Homepage
│   │   └── blog/
│   │       ├── index.astro       # Blog listing page
│   │       └── [...slug].astro   # Dynamic blog post pages
│   ├── components/               # Reusable components
│   └── assets/                   # Static assets
├── public/                       # Public static files
├── astro.config.mjs              # Astro configuration
├── package.json                  # Dependencies and scripts
└── tsconfig.json                 # TypeScript configuration
```

## ✨ Features

### Core Features
- **Static Site Generation** - Fast, SEO-friendly HTML pages
- **Content Collections** - Type-safe blog posts with automatic validation
- **Responsive Design** - Looks great on all devices
- **Clean URLs** - SEO-friendly URL structure
- **Fast Performance** - Optimized for speed with Astro

### Blog Features
- **Markdown Support** - Write posts in Markdown
- **Frontmatter Validation** - Type-safe post metadata
- **Author Attribution** - Author information for each post
- **Publication Dates** - Automatic date formatting
- **Tags System** - Categorize posts with tags
- **Recent Posts** - Homepage shows latest posts
- **Post Navigation** - Easy navigation between posts

### Design Features
- **Modern UI** - Clean, professional design
- **Gradient Hero** - Eye-catching homepage header
- **Card Layout** - Attractive post cards
- **Hover Effects** - Smooth transitions and animations
- **Typography** - Readable fonts and proper spacing

## 📝 Writing Blog Posts

### Creating a New Post

1. Create a new `.md` file in `src/content/blog/`
2. Add proper frontmatter at the top
3. Write your content in Markdown

### Frontmatter Schema

Every blog post requires the following frontmatter:

```markdown
---
title: "Your Post Title"                    # Required: Post title
description: "Brief post description"       # Required: Meta description
pubDate: 2024-01-15                        # Required: Publication date
author: "Author Name"                       # Optional: Defaults to "Anonymous"
tags: ["tag1", "tag2", "tag3"]            # Optional: Post tags
---

Your markdown content goes here...
```

### Example Blog Post

```markdown
---
title: "Getting Started with Astro"
description: "Learn the basics of building fast websites with Astro"
pubDate: 2024-01-15
author: "Jane Developer"
tags: ["astro", "web-development", "tutorial"]
---

# Getting Started with Astro

Astro is a modern web framework for building fast, content-focused websites...

## Why Choose Astro?

Here are the main benefits:

- Zero JavaScript by default
- Component islands architecture  
- Great developer experience
```

### Supported Markdown Features

- **Headers** (`# ## ###`)
- **Bold** (`**bold**`) and *italic* (`*italic*`)
- **Links** (`[text](url)`)
- **Lists** (ordered and unordered)
- **Code blocks** with syntax highlighting
- **Blockquotes** (`> quote`)
- **Images** (`![alt](url)`)

## 🎨 Customization

### Styling

The blog uses CSS-in-Astro components for styling. Key style files:

- `src/layouts/Layout.astro` - Global styles and navigation
- `src/layouts/BlogPost.astro` - Individual post styling
- `src/pages/index.astro` - Homepage styling
- `src/pages/blog/index.astro` - Blog listing styling

### Colors

The main color scheme uses:
- Primary: `#667eea` (purple-blue)
- Secondary: `#764ba2` (purple)
- Text: `#333` (dark gray)
- Background: `#fafafa` (light gray)

### Fonts

Uses system font stack for optimal performance:
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

### Navigation

The navigation is defined in `src/layouts/Layout.astro`:
```astro
<nav class="navbar">
  <div class="nav-container">
    <a href="/" class="nav-brand">Simple Blog</a>
    <ul class="nav-links">
      <li><a href="/">Home</a></li>
      <li><a href="/blog">Blog</a></li>
    </ul>
  </div>
</nav>
```

## 🛠 Configuration

### Astro Configuration

Basic configuration in `astro.config.mjs`:

```javascript
import { defineConfig } from 'astro/config';

export default defineConfig({
  // Add integrations here as needed
});
```

### Content Collections

Configured in `src/content/config.ts`:

```typescript
import { defineCollection, z } from 'astro:content';

const blog = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.date(),
    author: z.string().default('Anonymous'),
    tags: z.array(z.string()).optional(),
  }),
});

export const collections = { blog };
```

## 📱 Responsive Design

The blog is fully responsive with breakpoints at:
- **Desktop**: 1200px+ (multi-column layouts)
- **Tablet**: 768px - 1199px (adapted layouts)
- **Mobile**: <768px (single-column layouts)

Key responsive features:
- Flexible grid layouts
- Scalable typography
- Touch-friendly navigation
- Optimized images

## 🔧 Development

### File Structure Best Practices

- Keep blog posts in `src/content/blog/`
- Use kebab-case for file names (`my-post-title.md`)
- Organize assets in `src/assets/`
- Add reusable components to `src/components/`

### Adding New Pages

1. Create `.astro` file in `src/pages/`
2. Use existing layouts for consistency
3. Follow the established naming conventions

### Performance Tips

- Images are automatically optimized by Astro
- CSS is scoped to components
- JavaScript is minimal by default
- Use Astro components over framework components when possible

## 🚀 Deployment

### Build Process

```bash
# Build static files
npm run build

# Files will be generated in dist/
```

### Deployment Options

The blog can be deployed to any static hosting service:

- **Netlify**: Connect your Git repository
- **Vercel**: Deploy with zero configuration  
- **GitHub Pages**: Use GitHub Actions
- **Cloudflare Pages**: Deploy from Git
- **Traditional hosting**: Upload `dist/` folder

### Environment Variables

No environment variables required for basic functionality.

## 🤔 FAQ

### How do I add a new author?
Just use a different name in the `author` field of your post's frontmatter.

### Can I use HTML in posts?
Yes, Markdown supports inline HTML.

### How do I change the site title?
Modify the `nav-brand` text in `src/layouts/Layout.astro`.

### Can I add more pages?
Yes, create new `.astro` files in `src/pages/`.

### How do I customize the homepage?
Edit `src/pages/index.astro` to modify the homepage content and layout.

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

Happy blogging with Astro! 🚀