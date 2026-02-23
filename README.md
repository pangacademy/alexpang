# Personal Website - Computer Science Educator

A professional personal website and blog built with Material for MkDocs. Designed for CS educators to share teaching resources, blog posts, and connect with students and colleagues.

## Features

- 📝 Blog with markdown support and code highlighting
- 🎓 Teaching resources and course information
- 💼 Projects showcase
- 🌓 Dark/light mode toggle
- 📱 Fully responsive design
- 🔍 Built-in search functionality
- 🎨 Clean, professional layout

## Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git

### Installation

1. **Clone or download this repository**

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run locally**
   ```bash
   mkdocs serve
   ```
   
   Open your browser to `http://localhost:8000`

### Customization

Before deploying, customize these files:

1. **mkdocs.yml** - Update:
   - `site_name`: Your name
   - `site_description`: Your description
   - `site_url`: Your domain
   - `extra.social`: Your social media links

2. **docs/index.md** - Replace placeholder text with your intro

3. **docs/about.md** - Add your background and experience

4. **docs/contact.md** - Add your contact information

5. **Add your photo**:
   - Create `docs/assets/images/` folder
   - Add `avatar.jpg` (your photo)

## Project Structure

```
.
├── mkdocs.yml              # Main configuration
├── requirements.txt        # Python dependencies
├── README.md              # This file
└── docs/
    ├── index.md           # Home page
    ├── about.md           # About page
    ├── projects.md        # Projects showcase
    ├── contact.md         # Contact information
    ├── blog/
    │   ├── index.md       # Blog home
    │   └── *.md           # Blog posts
    └── teaching/
        ├── index.md       # Teaching overview
        ├── courses.md     # Course details
        └── resources.md   # Student resources
```

## Deployment

### Deploy to Vercel

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Configure build settings:
     - **Build Command:** `mkdocs build`
     - **Output Directory:** `site`
   - Click Deploy

3. **Add custom domain** (Cloudflare)
   - In Vercel: Settings → Domains → Add your domain
   - In Cloudflare: DNS → Add CNAME record pointing to Vercel

### Deploy to GitHub Pages

1. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: GitHub Actions

2. **Create workflow file** `.github/workflows/deploy.yml`:
   ```yaml
   name: Deploy MkDocs
   on:
     push:
       branches: [main]
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - uses: actions/setup-python@v4
           with:
             python-version: 3.x
         - run: pip install -r requirements.txt
         - run: mkdocs gh-deploy --force
   ```

3. **Push and deploy**
   ```bash
   git add .github/workflows/deploy.yml
   git commit -m "Add GitHub Pages workflow"
   git push
   ```

## Writing Content

### Adding a Blog Post

1. Create a new `.md` file in `docs/blog/`:
   ```bash
   docs/blog/my-new-post.md
   ```

2. Add frontmatter and content:
   ```markdown
   # My New Post
   
   *Published: February 2026*
   
   Your content here...
   ```

3. Update `docs/blog/index.md` to list your new post

### Code Highlighting

MkDocs Material supports syntax highlighting for many languages:

\```python
def hello_world():
    print("Hello, World!")
\```

### Adding Images

1. Place images in `docs/assets/images/`
2. Reference in markdown:
   ```markdown
   ![Alt text](assets/images/your-image.jpg)
   ```

## Customization

### Changing Colors

Edit `mkdocs.yml`:
```yaml
theme:
  palette:
    primary: indigo  # Change to: red, pink, purple, blue, etc.
    accent: light blue
```

### Adding Pages

1. Create new `.md` file in `docs/`
2. Add to navigation in `mkdocs.yml`:
   ```yaml
   nav:
     - New Page: new-page.md
   ```

### Adding Features

See [Material for MkDocs documentation](https://squidfunk.github.io/mkdocs-material/) for:
- Navigation tabs
- Search configuration
- Social cards
- Blog plugin
- And much more!

## Maintenance

### Updating Dependencies

```bash
pip install --upgrade mkdocs mkdocs-material
```

### Building for Production

```bash
mkdocs build
```

This creates a `site/` directory with static HTML files.

## Troubleshooting

**Site not rendering?**
- Check that you're in the correct directory
- Verify `mkdocs.yml` syntax
- Ensure all linked files exist

**Build failing?**
- Check Python version (`python --version`)
- Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`

**Styles not loading?**
- Clear browser cache
- Check console for errors
- Verify `mkdocs-material` is installed

## Support

Questions or issues?
- Check [MkDocs documentation](https://www.mkdocs.org)
- Check [Material theme docs](https://squidfunk.github.io/mkdocs-material/)
- [Open an issue](https://github.com/yourusername/your-repo/issues)

## License

This template is free to use and modify for your personal or educational website.

Content © [Your Name] [Year]

## Acknowledgments

Built with:
- [MkDocs](https://www.mkdocs.org)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)

---

**Ready to get started?** Follow the Quick Start guide above and customize the content to make it your own!
