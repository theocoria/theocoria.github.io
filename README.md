# Personal Resume - Jekyll Site for GitHub Pages

A professional, dark-themed online resume built with Jekyll for GitHub Pages.

## Quick Start

### Option 1: GitHub Pages (Recommended)

1. Fork this repository or create a new repo with these files
2. Go to **Settings** → **Pages**
3. Under "Source", select your main branch
4. Your site will be live at `https://yourusername.github.io/repo-name`

### Option 2: Local Development

\`\`\`bash
# Install dependencies
bundle install

# Run local server
bundle exec jekyll serve

# Visit http://localhost:4000
\`\`\`

## Customization

### Personal Information

Edit `_config.yml` to update your personal details:

\`\`\`yaml
author:
name: Your Name
title: Your Job Title
tagline: Your tagline here
email: your@email.com
location: Your City, Country

social:
github: yourusername
linkedin: yourusername
twitter: yourusername
\`\`\`

### Content

Edit `index.html` to update:
- About section text
- Work experience entries
- Projects
- Skills

### Styling

Customize colors in `assets/css/style.css`:

\`\`\`css
:root {
--color-bg: #0a192f;          /* Background */
--color-bg-secondary: #112240; /* Card backgrounds */
--color-text: #ccd6f6;         /* Main text */
--color-text-muted: #8892b0;   /* Secondary text */
--color-accent: #64ffda;       /* Accent color */
}
\`\`\`

## File Structure

\`\`\`
├── _config.yml          # Jekyll configuration
├── _layouts/
│   └── default.html     # Main layout template
├── assets/
│   └── css/
│       └── style.css    # All styles
├── index.html           # Main resume page
├── Gemfile              # Ruby dependencies
└── README.md            # This file
\`\`\`

## License

MIT License - Feel free to use this template for your own resume!
