# SaloonMeisters Website

A wild west themed website for the SaloonMeisters game - a chaotic 1-4 player cooking adventure game similar to Overcooked and Diner Bros.

Built with [Astro](https://astro.build) and designed to be deployed to GitHub Pages.

## 🤠 Features

- **Responsive Design**: Mobile-first approach with responsive grid layouts
- **Wild West Theme**: Orange and gold color scheme inspired by the frontier
- **Modern Stack**: Built with Astro for fast, static site generation
- **SEO Ready**: Semantic HTML and meta tags for search engines
- **GitHub Pages Ready**: Deploy directly via GitHub Actions

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```
   
   The site will be available at `http://localhost:4321`

3. **Make changes:**
   - Edit `src/pages/index.astro` for page content
   - Edit `src/styles/index.css` for styling
   - The dev server hot-reloads automatically

### Building for Production

```bash
npm run build
npm run preview
```

This creates an optimized build in the `dist/` folder.

## 📁 Project Structure

```
src/
├── pages/
│   └── index.astro          # Home page
├── layouts/
│   └── Layout.astro         # Base layout wrapper
├── styles/
│   └── index.css            # Global styles
└── ...
public/                      # Static assets (images, fonts, etc.)
astro.config.mjs            # Astro configuration
package.json                # Dependencies and scripts
```

## 🎨 Customization

### Colors
The main colors are defined as CSS variables in `src/styles/index.css`:
- `--primary-color`: #d4600f (Orange)
- `--secondary-color`: #8b4513 (Brown)
- `--accent-color`: #ffd700 (Gold)
- `--dark-bg`: #1a1a1a (Dark background)
- `--light-text`: #f5f5f5 (Light text)

### Content
Edit the HTML in `src/pages/index.astro` to:
- Update game description
- Add actual game screenshots (replace placeholder divs)
- Update social media links
- Add press kit links
- Link to game store pages

## 🚢 Deployment

### GitHub Pages

The site is configured to deploy to `saloonmeisters.com` via GitHub Pages.

1. In the repository's **Settings > Pages**, choose **GitHub Actions** as the
   source and save `saloonmeisters.com` as the custom domain. GitHub recommends
   [verifying the domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
   first.
2. After saving the domain on GitHub, configure DNS at Hostpoint:
   - Replace the apex (`@`) A records with `185.199.108.153`,
     `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
   - Remove any old apex AAAA records, or replace them with GitHub Pages' four
     [IPv6 addresses](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).
   - Replace existing `www` A, AAAA, or CNAME records with a CNAME pointing
     `www` to `atcjochems.github.io`.
   - Leave unrelated records, such as mail records, unchanged.
3. Push to `main` to build and deploy. Once DNS propagates and GitHub provisions
   the certificate, enable **Enforce HTTPS** in Pages settings. DNS and HTTPS
   provisioning can take up to 24 hours.

## 🔗 Links to Update

- [ ] "Watch Trailer" button - link to game trailer video
- [ ] "Learn More" button - link to game description/features page
- [ ] "Coming Soon" button - link to game store/wishlist
- [ ] Social media links in footer - Discord, Twitter, YouTube
- [ ] Gallery images - replace placeholder divs with actual game screenshots
- [ ] Press kit links - create press kit pages if needed

## 📝 Next Steps

Once you have game assets:

1. Add game screenshots to the gallery section
2. Replace placeholder divs with actual `<img>` tags
3. Add a game trailer embed (YouTube or similar)
4. Update social media links
5. Create additional pages (Press Kit, etc.) by adding more `.astro` files to `src/pages/`

## 📄 License

Your license here

---

Built with ❤️ for SaloonMeisters
