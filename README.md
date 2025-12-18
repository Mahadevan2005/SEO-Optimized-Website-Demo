# SEO Demo

A minimal single-page static demo showing basic SEO best practices for beginners. This project is a simple HTML example that demonstrates meta tags, Open Graph/Twitter cards, structured data (JSON-LD), canonical tags, and basic on-page content structure designed for search engines.

## Files

- [index.html](index.html) — Main demo page containing the SEO examples and content.

## Quick Start

Open `index.html` directly in your browser, or serve it locally with a tiny static server.

Using Python 3 (recommended):

```bash
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Using Node (http-server):

```bash
npm install -g http-server
http-server -p 8000
# then open http://localhost:8000
```

## Features / What this demo shows

- Proper `title`, `meta description`, and `meta keywords` (for demonstration)
- Open Graph (`og:`) and Twitter Card meta tags for social previews
- Canonical URL and Google site verification meta tag
- Structured data using JSON-LD (Article schema)
- Responsive viewport meta tag and basic accessible HTML structure

## SEO Notes & Best Practices Illustrated

- Use a clear, concise `title` and `meta description` targeting the primary topic.
- Prefer semantic HTML (article, header, nav, footer) for better content understanding.
- Add Open Graph and Twitter meta tags to control link previews on social platforms.
- Include structured data (Schema.org) for enhanced search result features.
- Provide a canonical URL to avoid duplicate-content issues when applicable.
- Use Google Search Console to verify your site and submit sitemaps.

## Deployment

This static page can be deployed to any static hosting platform (Vercel, Netlify, GitHub Pages, etc.). Example (Vercel):

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory and follow prompts.

Or push to GitHub and enable GitHub Pages from the repository settings.

## Contributing

This is a tiny demo — contributions are welcome. Suggested improvements:

- Replace inline styles with a small CSS file and responsive layout
- Add sample images and alt attributes to demonstrate image SEO
- Add a sitemap.xml and robots.txt example

## License

This project is provided as-is for educational purposes. Use freely.
