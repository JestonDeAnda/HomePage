# Academic Homepage for GitHub Pages

A clean, customizable academic homepage built with Jekyll, optimized for GitHub Pages.

## Features

- 📚 **Publication Management**: Easy-to-update YAML data format for publications
- 🎨 **Clean Design**: Professional academic theme with responsive layout
- 🔗 **Link Support**: Each publication can include paper, code, dataset, poster, and video links
- 📱 **Mobile Friendly**: Responsive design that works on all devices
- ⚡ **Fast Loading**: Optimized assets and minimal dependencies

## Structure

```
├── _config.yml              # Jekyll configuration
├── _data/
│   └── publications.yml     # Publication database (easy to edit!)
├── _layouts/
│   ├── default.html         # Main layout template
│   └── page.html            # Page layout
├── assets/
│   ├── css/                 # Custom stylesheets
│   └── images/              # Site images (headshot, logos, etc.)
├── index.md                 # Homepage
├── publications.md          # Publications page
├── research.md              # Research projects page
└── cv.md                    # CV page
```

## Getting Started

### 1. Customize the Content

Edit the following files to add your personal information:

- `_config.yml`: Update site title, baseurl, author information
- `index.md`: Personal introduction and about section
- `research.md`: Your research projects and interests
- `cv.md`: Your full CV details
- `_data/publications.yml`: All your academic publications

### 2. Add Your Images

Place your profile photo in `assets/images/profile.jpg` and update the reference in `index.md`.

### 3. Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `your-username.github.io`)
2. Push this code to the repository
3. Go to repository settings → Pages
4. Set source to "Deploy from a branch" and select main/gh-pages

## Publication Management

Publications are stored in `_data/publications.yml` in a simple YAML format:

```yaml
- id: unique-paper-id
  title: "Paper Title"
  authors: "Author List"
  venue: "Conference/Journal Name, Year"
  type: conference/journal/preprint
  author_type: "一作/通讯/共同一作"
  links:
    paper: "https://arxiv.org/abs/XXXX.XXXXX"
    code: "https://github.com/your-repo"
    dataset: "https://dataset-link.com"
    poster: "https://your-poster.pdf"
    video: "https://youtube.com/watch"
  image: ""
  description: "Brief paper description"
```

## Customization

### Theme

The site uses the default Minima theme, but you can customize styles in `assets/css/style.css`.

### Navigation

Edit the `header_pages` section in `_config.yml` to add/remove navigation links.

## Local Development

```bash
# Install dependencies
bundle install

# Run local server
bundle exec jekyll serve
```

## License

MIT License - feel free to use this template for your academic homepage.
