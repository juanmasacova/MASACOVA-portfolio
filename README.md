# MASACOVA — Design Portfolio

The lab pages that used to live here moved to
[MASACOVA-lecture-portfolio](https://github.com/juanmasacova/MASACOVA-lecture-portfolio) (`docs/labs/`).
Git history still holds every old file.

This repo is now the base for an interactive design portfolio: Bauhaus-inspired, Helvetica, big uppercase titles, sharp images.

## Preview locally

```bash
bundle install
bundle exec jekyll serve --source docs --destination _site
```

Open http://127.0.0.1:4000/MASACOVA-portfolio/

## Publish

Push to `main`. `.github/workflows/deploy.yml` builds with Jekyll and deploys to GitHub Pages.

## Structure

```
docs/
├── _config.yml            site title, baseurl, projects collection
├── _layouts/
│   ├── default.html       page shell (header + main + footer)
│   └── project.html       project page template
├── _includes/             header, footer, project card
├── _projects/             one file per project (front matter drives the grid)
├── assets/
│   ├── css/style.css      the whole design system
│   └── img/projects/      renders and photos, one folder per project
├── models/                GLB exports from SolidWorks (exploded views go here)
├── index.html             home: hero + project grid
└── about/index.html       about + contact placeholder
```

## Add a project

1. Copy `docs/_projects/sample-project.html` to `docs/_projects/<slug>.html`.
2. Fill the front matter: `title`, `number`, `year`, `discipline`, `summary`, `cover`, `specs`.
3. Put images in `docs/assets/img/projects/<slug>/`.
4. Optional: set `model: /models/<slug>.glb` to reserve the 3D viewer slot. The interactive viewer is not wired up yet.

Projects sort by `number`.
